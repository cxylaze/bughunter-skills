<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# Authentication Implementation Examples

PHP examples for password hashing, timing-safe comparison, sessions, and JWT, behind the rules in `authentication-patterns.md`. Open when implementing or reviewing that code. MFA, rate limiting, lockout, and framework examples are in `authentication-mfa-rate-framework-examples.md`.

## Password Hashing

### Secure Algorithms

PHP provides `password_hash()` and `password_verify()` as the standard API for
password hashing. Always use these functions rather than raw hashing algorithms.

```php
<?php

declare(strict_types=1);

// VULNERABLE - DO NOT USE
// MD5 is a fast hash, trivially crackable with rainbow tables and GPUs
$hash = md5($password);

// VULNERABLE - DO NOT USE
// SHA1 is a fast hash, not designed for password storage
$hash = sha1($password);

// VULNERABLE - DO NOT USE
// SHA-256 is still a fast hash, unsuitable for passwords even with salt
$hash = hash('sha256', $salt . $password);

// VULNERABLE - DO NOT USE
// crypt() with weak algorithm or misconfiguration
$hash = crypt($password, '$1$salt$'); // MD5-based crypt
```

```php
<?php

declare(strict_types=1);

// SECURE: PASSWORD_ARGON2ID (preferred, requires PHP 7.3+ with libargon2)
// Argon2id is resistant to both side-channel and GPU-based attacks
$hash = password_hash($password, PASSWORD_ARGON2ID, [
    'memory_cost' => PASSWORD_ARGON2_DEFAULT_MEMORY_COST, // 65536 KiB (64 MiB)
    'time_cost' => PASSWORD_ARGON2_DEFAULT_TIME_COST,     // 4 iterations
    'threads' => PASSWORD_ARGON2_DEFAULT_THREADS,          // 1 thread
]);

// SECURE: PASSWORD_BCRYPT (widely available fallback)
// bcrypt has a 72-byte input limit; longer passwords are silently truncated
$hash = password_hash($password, PASSWORD_BCRYPT, [
    'cost' => 12, // Adjust based on server performance (target ~250ms)
]);

// SECURE: PASSWORD_DEFAULT (currently bcrypt, may change in future PHP versions)
// Use this when you want PHP to select the best available algorithm
$hash = password_hash($password, PASSWORD_DEFAULT);
```

### Password Verification and Rehashing

```php
<?php

declare(strict_types=1);

final class PasswordService
{
    private const string PREFERRED_ALGORITHM = PASSWORD_ARGON2ID;
    private const array PREFERRED_OPTIONS = [
        'memory_cost' => 65536,
        'time_cost' => 4,
        'threads' => 1,
    ];

    /**
     * Verify a password and rehash if the stored hash uses an outdated algorithm.
     *
     * password_needs_rehash() returns true when the algorithm or cost parameters
     * differ from what is currently configured, enabling transparent upgrades.
     */
    public function verify(string $password, string $storedHash): bool
    {
        if (!password_verify($password, $storedHash)) {
            return false;
        }

        // Transparently upgrade hash if algorithm or parameters changed
        if (password_needs_rehash($storedHash, self::PREFERRED_ALGORITHM, self::PREFERRED_OPTIONS)) {
            $newHash = password_hash($password, self::PREFERRED_ALGORITHM, self::PREFERRED_OPTIONS);
            $this->updateStoredHash($newHash);
        }

        return true;
    }

    private function updateStoredHash(string $newHash): void
    {
        // Persist the upgraded hash to the database
    }
}
```

### Timing-Safe Comparison

Never compare hashes or tokens with `==` or `===`. These operators may leak
timing information that allows an attacker to determine the correct value
character by character.

```php
<?php

declare(strict_types=1);

// VULNERABLE - DO NOT USE
// Standard comparison leaks timing information
if ($submittedToken === $storedToken) {
    // Token valid
}

// VULNERABLE - DO NOT USE
// strcmp() also leaks timing information and has type juggling issues
if (strcmp($submittedToken, $storedToken) === 0) {
    // Token valid
}
```

```php
<?php

declare(strict_types=1);

// SECURE: hash_equals() performs constant-time string comparison
if (hash_equals($storedToken, $submittedToken)) {
    // Token valid -- comparison time does not depend on how many bytes match
}

// SECURE: For HMAC verification, use hash_equals with hash_hmac
$expectedSignature = hash_hmac('sha256', $payload, $secretKey);
if (hash_equals($expectedSignature, $submittedSignature)) {
    // Signature valid
}
```

---

## Session Security

### Session Regeneration

Session fixation attacks occur when an attacker sets a user's session ID before
authentication. After the user authenticates, the attacker uses the known session
ID to impersonate them. Always regenerate the session ID after any authentication
state change.

```php
<?php

declare(strict_types=1);

// VULNERABLE - DO NOT USE
// No session regeneration after login -- enables session fixation
function login(string $username, string $password): bool
{
    if ($this->authenticate($username, $password)) {
        $_SESSION['user'] = $username;
        $_SESSION['authenticated'] = true;
        return true;
    }
    return false;
}
```

```php
<?php

declare(strict_types=1);

// SECURE: Regenerate session ID after authentication state changes
final class SessionAuthenticator
{
    public function login(string $username, string $password): bool
    {
        if (!$this->authenticate($username, $password)) {
            return false;
        }

        // Regenerate session ID and delete old session file
        // The `true` parameter is critical: it destroys the old session data
        session_regenerate_id(true);

        $_SESSION['user'] = $username;
        $_SESSION['authenticated'] = true;
        $_SESSION['ip'] = $_SERVER['REMOTE_ADDR'];
        $_SESSION['user_agent'] = $_SERVER['HTTP_USER_AGENT'];
        $_SESSION['last_activity'] = time();

        return true;
    }

    public function logout(): void
    {
        $_SESSION = [];

        if (ini_get('session.use_cookies')) {
            $params = session_get_cookie_params();
            setcookie(
                session_name(),
                '',
                [
                    'expires' => time() - 42000,
                    'path' => $params['path'],
                    'domain' => $params['domain'],
                    'secure' => $params['secure'],
                    'httponly' => $params['httponly'],
                    'samesite' => $params['samesite'],
                ],
            );
        }

        session_destroy();
    }

    public function validateSession(): bool
    {
        if (!isset($_SESSION['authenticated']) || $_SESSION['authenticated'] !== true) {
            return false;
        }

        // Detect session hijacking via IP or user-agent change
        if ($_SESSION['ip'] !== $_SERVER['REMOTE_ADDR']) {
            $this->logout();
            return false;
        }

        // Enforce idle timeout (30 minutes)
        if (time() - $_SESSION['last_activity'] > 1800) {
            $this->logout();
            return false;
        }

        $_SESSION['last_activity'] = time();
        return true;
    }

    private function authenticate(string $username, string $password): bool
    {
        // Implementation depends on user storage backend
        return false;
    }
}
```

### Session Configuration

```ini
; php.ini -- secure session configuration

; Use cookies exclusively for session transport (no URL-based session IDs)
session.use_cookies = 1
session.use_only_cookies = 1
session.use_trans_sid = 0

; Cookie security attributes
session.cookie_httponly = 1    ; Prevent JavaScript access to session cookie
session.cookie_secure = 1      ; Only transmit cookie over HTTPS
session.cookie_samesite = Lax  ; Prevent CSRF via cross-site cookie sending
                                ; Use "Strict" for maximum protection (may break OAuth flows)

; Session ID entropy
session.sid_length = 48         ; Minimum 32 characters recommended
session.sid_bits_per_character = 6

; Session lifetime
session.gc_maxlifetime = 1800   ; 30 minutes server-side
session.cookie_lifetime = 0     ; Session cookie (deleted when browser closes)

; Strict mode prevents accepting uninitialized session IDs
session.use_strict_mode = 1
```

```php
<?php

declare(strict_types=1);

// SECURE: Set session configuration programmatically before session_start()
function configureSecureSession(): void
{
    ini_set('session.use_strict_mode', '1');
    ini_set('session.cookie_httponly', '1');
    ini_set('session.cookie_secure', '1');
    ini_set('session.cookie_samesite', 'Lax');
    ini_set('session.use_only_cookies', '1');
    ini_set('session.use_trans_sid', '0');

    session_start();
}
```

---

## JWT Best Practices

JSON Web Tokens are commonly misused. The following patterns address the most
critical JWT vulnerabilities.

### Algorithm Validation

```php
<?php

declare(strict_types=1);

// VULNERABLE - DO NOT USE
// Accepting "alg": "none" allows bypassing signature verification entirely
$payload = json_decode(base64_decode(explode('.', $token)[1]), true);

// VULNERABLE - DO NOT USE
// Not validating the algorithm allows algorithm confusion attacks
// An attacker can switch from RS256 to HS256, using the public key as HMAC secret
$decoded = JWT::decode($token, $key, ['HS256', 'RS256', 'none']);

// VULNERABLE - DO NOT USE
// Using the "alg" header from the token itself to determine verification method
$header = json_decode(base64_decode(explode('.', $token)[0]), true);
$algorithm = $header['alg']; // Attacker-controlled!
```

```php
<?php

declare(strict_types=1);

use Firebase\JWT\JWT;
use Firebase\JWT\Key;

// SECURE: Always specify the expected algorithm explicitly
// The Key object binds algorithm to key material, preventing confusion attacks
$decoded = JWT::decode($token, new Key($publicKey, 'RS256'));

// SECURE: Validate all critical claims
final class JwtValidator
{
    public function __construct(
        private readonly string $publicKey,
        private readonly string $expectedIssuer,
        private readonly string $expectedAudience,
    ) {}

    public function validate(string $token): object
    {
        // Explicitly set the allowed algorithm -- never trust the token header
        $decoded = JWT::decode($token, new Key($this->publicKey, 'RS256'));

        // Validate issuer claim
        if (!isset($decoded->iss) || $decoded->iss !== $this->expectedIssuer) {
            throw new \UnexpectedValueException('Invalid issuer');
        }

        // Validate audience claim
        if (!isset($decoded->aud) || $decoded->aud !== $this->expectedAudience) {
            throw new \UnexpectedValueException('Invalid audience');
        }

        // Validate expiration (firebase/php-jwt checks exp automatically, but verify)
        if (!isset($decoded->exp) || $decoded->exp < time()) {
            throw new \UnexpectedValueException('Token expired');
        }

        // Validate not-before claim
        if (isset($decoded->nbf) && $decoded->nbf > time()) {
            throw new \UnexpectedValueException('Token not yet valid');
        }

        return $decoded;
    }
}
```

### JWT Token Creation

```php
<?php

declare(strict_types=1);

// SECURE: Creating a JWT with all recommended claims
final class JwtIssuer
{
    public function __construct(
        private readonly string $privateKey,
        private readonly string $issuer,
        private readonly int $ttlSeconds = 3600,
    ) {}

    public function issue(string $subject, string $audience, array $customClaims = []): string
    {
        $now = time();

        $payload = array_merge($customClaims, [
            'iss' => $this->issuer,           // Issuer
            'sub' => $subject,                 // Subject (user identifier)
            'aud' => $audience,                // Audience
            'iat' => $now,                     // Issued at
            'nbf' => $now,                     // Not before
            'exp' => $now + $this->ttlSeconds, // Expiration
            'jti' => bin2hex(random_bytes(16)), // Unique token ID (for revocation)
        ]);

        return JWT::encode($payload, $this->privateKey, 'RS256');
    }
}
```

---
