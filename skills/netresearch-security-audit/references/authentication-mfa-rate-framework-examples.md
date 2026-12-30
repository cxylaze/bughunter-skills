<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# Authentication MFA, Rate-Limiting, and Framework Examples

PHP examples for TOTP/MFA enrollment, rate limiting, account lockout, and TYPO3/Symfony/Laravel, behind the rules in `authentication-patterns.md`. Open when implementing or reviewing that code.

## Multi-Factor Authentication (MFA/TOTP)

### TOTP Implementation

Time-based One-Time Passwords (TOTP, RFC 6238) are the most common second factor.

```php
<?php

declare(strict_types=1);

// SECURE: TOTP implementation using a well-vetted library
// Recommended: spomky-labs/otphp or robthree/twofactorauth

use OTPHP\TOTP;

final class TwoFactorService
{
    /**
     * Generate a new TOTP secret for a user during MFA enrollment.
     */
    public function generateSecret(string $userEmail): TOTP
    {
        $totp = TOTP::generate();
        $totp->setLabel($userEmail);
        $totp->setIssuer('MyApplication');

        // The provisioning URI is used to generate the QR code
        // Example: otpauth://totp/MyApplication:user@example.com?secret=...&issuer=MyApplication
        // Store $totp->getSecret() encrypted in the database -- do NOT log it
        return $totp;
    }

    /**
     * Verify a TOTP code submitted by the user.
     *
     * The window parameter allows a tolerance of +/- 1 time step (30 seconds)
     * to account for clock drift.
     */
    public function verify(string $secret, string $submittedCode): bool
    {
        $totp = TOTP::createFromSecret($secret);

        // Verify with a window of 1 (allows +/- 30 seconds drift)
        return $totp->verify($submittedCode, null, 1);
    }

    /**
     * Generate backup codes for account recovery.
     * Store hashed, never in plaintext.
     */
    public function generateBackupCodes(int $count = 10): array
    {
        $codes = [];
        for ($i = 0; $i < $count; $i++) {
            $codes[] = strtoupper(bin2hex(random_bytes(4))); // 8-character hex codes
        }
        return $codes;
    }
}
```

### MFA Enrollment Flow Security

```php
<?php

declare(strict_types=1);

// SECURE: MFA enrollment with verification before activation
final class MfaEnrollmentController
{
    public function startEnrollment(Request $request): Response
    {
        $user = $this->getAuthenticatedUser($request);

        // Generate secret and store as PENDING (not yet active)
        $totp = $this->twoFactorService->generateSecret($user->getEmail());
        $this->userRepository->storePendingMfaSecret(
            $user->getId(),
            $totp->getSecret(),
        );

        return new Response([
            'qr_uri' => $totp->getProvisioningUri(),
            // Never expose the raw secret in the response if QR code is available
        ]);
    }

    public function confirmEnrollment(Request $request): Response
    {
        $user = $this->getAuthenticatedUser($request);
        $code = $request->get('code');

        $pendingSecret = $this->userRepository->getPendingMfaSecret($user->getId());

        // User must prove they can generate a valid code before MFA is activated
        if (!$this->twoFactorService->verify($pendingSecret, $code)) {
            return new Response(['error' => 'Invalid code'], 400);
        }

        // Activate MFA -- move secret from pending to active
        $this->userRepository->activateMfa($user->getId());

        // Generate and display backup codes (one-time display)
        $backupCodes = $this->twoFactorService->generateBackupCodes();
        $this->userRepository->storeHashedBackupCodes(
            $user->getId(),
            array_map(static fn(string $code): string => password_hash($code, PASSWORD_BCRYPT), $backupCodes),
        );

        return new Response([
            'backup_codes' => $backupCodes, // Display once, never again
        ]);
    }
}
```

---

## Rate Limiting on Authentication Endpoints

```php
<?php

declare(strict_types=1);

// SECURE: Rate limiting to prevent brute-force and credential stuffing attacks
final class AuthenticationRateLimiter
{
    private const int MAX_ATTEMPTS_PER_IP = 20;
    private const int MAX_ATTEMPTS_PER_USER = 5;
    private const int DECAY_MINUTES = 15;
    private const int LOCKOUT_MINUTES = 30;

    public function __construct(
        private readonly CacheInterface $cache,
        private readonly LoggerInterface $logger,
    ) {}

    /**
     * Check rate limits BEFORE attempting authentication.
     * Rate limit by both IP address and username to prevent:
     * - Single IP brute-forcing multiple accounts (IP limit)
     * - Distributed brute-force against single account (username limit)
     */
    public function checkLimits(string $username, string $ipAddress): void
    {
        $ipKey = 'auth_rate_ip:' . $ipAddress;
        $userKey = 'auth_rate_user:' . strtolower($username);

        $ipAttempts = (int) $this->cache->get($ipKey, 0);
        $userAttempts = (int) $this->cache->get($userKey, 0);

        if ($ipAttempts >= self::MAX_ATTEMPTS_PER_IP) {
            $this->logger->warning('IP rate limit exceeded', [
                'ip' => $ipAddress,
                'attempts' => $ipAttempts,
            ]);
            throw new TooManyAttemptsException(
                'Too many login attempts. Please try again later.',
                self::DECAY_MINUTES * 60,
            );
        }

        if ($userAttempts >= self::MAX_ATTEMPTS_PER_USER) {
            $this->logger->warning('Account rate limit exceeded', [
                'username' => $username,
                'ip' => $ipAddress,
                'attempts' => $userAttempts,
            ]);
            throw new TooManyAttemptsException(
                'Account temporarily locked. Please try again later.',
                self::LOCKOUT_MINUTES * 60,
            );
        }
    }

    public function recordFailure(string $username, string $ipAddress): void
    {
        $ipKey = 'auth_rate_ip:' . $ipAddress;
        $userKey = 'auth_rate_user:' . strtolower($username);

        $this->incrementWithExpiry($ipKey, self::DECAY_MINUTES * 60);
        $this->incrementWithExpiry($userKey, self::LOCKOUT_MINUTES * 60);
    }

    public function clearOnSuccess(string $username, string $ipAddress): void
    {
        $userKey = 'auth_rate_user:' . strtolower($username);
        $this->cache->delete($userKey);
        // Note: Do NOT clear IP counter on success -- prevents IP-based brute force
    }

    private function incrementWithExpiry(string $key, int $ttlSeconds): void
    {
        $current = (int) $this->cache->get($key, 0);
        $this->cache->set($key, $current + 1, $ttlSeconds);
    }
}
```

### Account Lockout Patterns

```php
<?php

declare(strict_types=1);

// SECURE: Progressive lockout with exponential backoff
final class AccountLockoutService
{
    /**
     * Lockout durations in seconds, indexed by failure count threshold.
     * After 3 failures: 1 minute, after 5: 5 minutes, after 10: 30 minutes, after 20: 24 hours.
     */
    private const array LOCKOUT_SCHEDULE = [
        3 => 60,
        5 => 300,
        10 => 1800,
        20 => 86400,
    ];

    public function __construct(
        private readonly Connection $db,
        private readonly LoggerInterface $logger,
    ) {}

    public function recordFailedAttempt(string $userId): void
    {
        $this->db->executeStatement(
            'UPDATE users SET failed_login_attempts = failed_login_attempts + 1, '
            . 'last_failed_login = NOW() WHERE id = ?',
            [$userId],
        );

        $attempts = $this->getFailedAttempts($userId);
        $lockoutDuration = $this->calculateLockoutDuration($attempts);

        if ($lockoutDuration > 0) {
            $lockedUntil = new \DateTimeImmutable("+{$lockoutDuration} seconds");
            $this->db->executeStatement(
                'UPDATE users SET locked_until = ? WHERE id = ?',
                [$lockedUntil->format('Y-m-d H:i:s'), $userId],
            );

            $this->logger->warning('Account locked due to failed attempts', [
                'user_id' => $userId,
                'attempts' => $attempts,
                'locked_until' => $lockedUntil->format('c'),
            ]);
        }
    }

    public function isLocked(string $userId): bool
    {
        $lockedUntil = $this->db->fetchOne(
            'SELECT locked_until FROM users WHERE id = ?',
            [$userId],
        );

        if ($lockedUntil === null || $lockedUntil === false) {
            return false;
        }

        return new \DateTimeImmutable($lockedUntil) > new \DateTimeImmutable();
    }

    public function resetOnSuccess(string $userId): void
    {
        $this->db->executeStatement(
            'UPDATE users SET failed_login_attempts = 0, locked_until = NULL WHERE id = ?',
            [$userId],
        );
    }

    private function calculateLockoutDuration(int $attempts): int
    {
        $duration = 0;
        foreach (self::LOCKOUT_SCHEDULE as $threshold => $seconds) {
            if ($attempts >= $threshold) {
                $duration = $seconds;
            }
        }
        return $duration;
    }

    private function getFailedAttempts(string $userId): int
    {
        return (int) $this->db->fetchOne(
            'SELECT failed_login_attempts FROM users WHERE id = ?',
            [$userId],
        );
    }
}
```

---

## Framework-Specific Solutions

### TYPO3

```php
<?php

declare(strict_types=1);

// TYPO3 Authentication Service
// TYPO3 uses a chain of authentication services evaluated in order of priority.

use TYPO3\CMS\Core\Authentication\AuthenticationService;

final class CustomAuthenticationService extends AuthenticationService
{
    /**
     * Authenticate a frontend or backend user.
     *
     * Return values:
     *   >= 200: User authenticated (stop further services)
     *   >= 100: User not authenticated, try next service
     *     > 0:  User authenticated (continue checking other services)
     *    <= 0:  Authentication failed (stop)
     */
    public function authUser(array $user): int
    {
        // SECURE: Use TYPO3's built-in password hashing (Argon2id by default since v9)
        $passwordHashFactory = \TYPO3\CMS\Core\Utility\GeneralUtility::makeInstance(
            \TYPO3\CMS\Core\Crypto\PasswordHashing\PasswordHashFactory::class,
        );
        $hashInstance = $passwordHashFactory->getDefaultHashInstance('FE');

        if (!$hashInstance->checkPassword($this->login['uident_text'], $user['password'])) {
            return -1; // Authentication failed
        }

        // Check if password needs rehashing (algorithm upgrade)
        if (!$hashInstance->isValidSaltedPW($user['password'])) {
            $newHash = $hashInstance->getHashedPassword($this->login['uident_text']);
            // Update stored hash -- TYPO3 handles this automatically in core
        }

        return 200; // Authenticated
    }
}

// Accessing the current backend user
// $GLOBALS['BE_USER'] is the BackendUserAuthentication instance
// Always check authentication state before accessing protected resources
if ($GLOBALS['BE_USER']->isAdmin()) {
    // Admin-only operations
}

// Check specific permissions
if ($GLOBALS['BE_USER']->check('tables_modify', 'tx_myext_domain_model_record')) {
    // User has permission to modify this table
}

// TYPO3 session handling
// TYPO3 manages sessions internally. Use the session API:
$sessionManager = \TYPO3\CMS\Core\Utility\GeneralUtility::makeInstance(
    \TYPO3\CMS\Core\Session\SessionManager::class,
);

// Frontend user sessions
$frontendSession = $GLOBALS['TSFE']->fe_user;
$frontendSession->setAndSaveSessionData('mykey', 'myvalue');
$value = $frontendSession->getSessionData('mykey');

// TYPO3 rate limiting (since v11)
// Configure in $GLOBALS['TYPO3_CONF_VARS']['BE']['loginRateLimit'] and
// $GLOBALS['TYPO3_CONF_VARS']['FE']['loginRateLimit']
// Default: 5 attempts per 15 minutes
```

### Symfony

```php
<?php

declare(strict_types=1);

// Symfony Security Component

// security.yaml configuration
// The Symfony security component provides firewalls, authenticators, and voters.

/*
# config/packages/security.yaml
security:
    password_hashers:
        App\Entity\User:
            algorithm: auto  # Uses Argon2id if available, bcrypt as fallback

    firewalls:
        main:
            lazy: true
            provider: app_user_provider
            custom_authenticator: App\Security\LoginFormAuthenticator
            login_throttling:
                max_attempts: 5
                interval: '15 minutes'
            logout:
                path: app_logout
            remember_me:
                secret: '%kernel.secret%'
                secure: true
                httponly: true
                samesite: lax

    access_control:
        - { path: ^/admin, roles: ROLE_ADMIN }
        - { path: ^/profile, roles: ROLE_USER }
*/

// Custom Authenticator (Symfony 6+)
use Symfony\Component\Security\Http\Authenticator\AbstractLoginFormAuthenticator;
use Symfony\Component\Security\Http\Authenticator\Passport\Badge\CsrfTokenBadge;
use Symfony\Component\Security\Http\Authenticator\Passport\Badge\RememberMeBadge;
use Symfony\Component\Security\Http\Authenticator\Passport\Badge\UserBadge;
use Symfony\Component\Security\Http\Authenticator\Passport\Credentials\PasswordCredentials;
use Symfony\Component\Security\Http\Authenticator\Passport\Passport;

final class LoginFormAuthenticator extends AbstractLoginFormAuthenticator
{
    public function authenticate(Request $request): Passport
    {
        $email = $request->getPayload()->getString('email');
        $password = $request->getPayload()->getString('password');
        $csrfToken = $request->getPayload()->getString('_csrf_token');

        return new Passport(
            new UserBadge($email),
            new PasswordCredentials($password),
            [
                new CsrfTokenBadge('authenticate', $csrfToken),
                new RememberMeBadge(),
            ],
        );
    }

    protected function getLoginUrl(Request $request): string
    {
        return $this->urlGenerator->generate('app_login');
    }
}

// Voter for fine-grained authorization
use Symfony\Component\Security\Core\Authorization\Voter\Voter;

final class DocumentVoter extends Voter
{
    protected function supports(string $attribute, mixed $subject): bool
    {
        return in_array($attribute, ['VIEW', 'EDIT', 'DELETE'], true)
            && $subject instanceof Document;
    }

    protected function voteOnAttribute(string $attribute, mixed $subject, TokenInterface $token): bool
    {
        $user = $token->getUser();
        if (!$user instanceof User) {
            return false;
        }

        /** @var Document $document */
        $document = $subject;

        return match ($attribute) {
            'VIEW' => $this->canView($document, $user),
            'EDIT' => $this->canEdit($document, $user),
            'DELETE' => $this->canDelete($document, $user),
            default => false,
        };
    }

    private function canView(Document $document, User $user): bool
    {
        return $document->isPublic() || $document->getOwner() === $user;
    }

    private function canEdit(Document $document, User $user): bool
    {
        return $document->getOwner() === $user;
    }

    private function canDelete(Document $document, User $user): bool
    {
        return $document->getOwner() === $user || in_array('ROLE_ADMIN', $user->getRoles(), true);
    }
}
```

### Laravel

```php
<?php

declare(strict_types=1);

// Laravel Authentication

// config/hashing.php
/*
return [
    'driver' => 'argon2id',  // Use Argon2id
    'argon' => [
        'memory' => 65536,
        'threads' => 1,
        'time' => 4,
    ],
];
*/

// Rate limiting in RouteServiceProvider or bootstrap/app.php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Support\Facades\RateLimiter;

// Define rate limiter
RateLimiter::for('login', function (Request $request) {
    return Limit::perMinute(5)->by($request->ip() . '|' . $request->input('email'));
});

// Apply to route
// Route::post('/login', [AuthController::class, 'login'])->middleware('throttle:login');

// Gate and Policy authorization
use Illuminate\Support\Facades\Gate;

// Define gate
Gate::define('update-document', function (User $user, Document $document): bool {
    return $user->id === $document->user_id;
});

// Policy method
final class DocumentPolicy
{
    public function update(User $user, Document $document): bool
    {
        return $user->id === $document->user_id;
    }

    public function delete(User $user, Document $document): bool
    {
        return $user->id === $document->user_id || $user->isAdmin();
    }
}

// Usage in controller
// $this->authorize('update', $document);
```
