<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# Authentication Detection and Testing Patterns

Grep patterns and PHPUnit examples behind `authentication-patterns.md`. Open when running an audit or writing tests.

## Detection Patterns

Use these patterns during security audits to identify authentication weaknesses.

### Insecure Password Hashing

```bash
# Detect md5/sha1 used for password hashing
grep -rn "md5(\$.*pass" --include="*.php" src/ Classes/
grep -rn "sha1(\$.*pass" --include="*.php" src/ Classes/
grep -rn "hash('md5'" --include="*.php" src/ Classes/
grep -rn "hash('sha1'" --include="*.php" src/ Classes/
grep -rn "hash('sha256'.*\$.*pass" --include="*.php" src/ Classes/
grep -rn 'crypt(\$' --include="*.php" src/ Classes/

# Detect missing password_needs_rehash (algorithm upgrade support)
# If password_verify is used but password_needs_rehash is never called, flag it
grep -rn "password_verify" --include="*.php" src/ Classes/
grep -rn "password_needs_rehash" --include="*.php" src/ Classes/
```

### Session Security Issues

```bash
# Detect missing session_regenerate_id after authentication
grep -rn "session_start" --include="*.php" src/ Classes/
grep -rn "session_regenerate_id" --include="*.php" src/ Classes/

# Detect insecure session configuration
grep -rn "session.cookie_httponly.*0\|session.cookie_httponly.*Off" --include="*.ini" .
grep -rn "session.cookie_secure.*0\|session.cookie_secure.*Off" --include="*.ini" .
grep -rn "session.use_only_cookies.*0" --include="*.ini" .
grep -rn "session.use_trans_sid.*1" --include="*.ini" .
```

### Timing-Unsafe Comparisons

```bash
# Detect direct comparison of tokens/hashes (should use hash_equals)
grep -rn "===.*\$.*token\|===.*\$.*hash\|===.*\$.*hmac" --include="*.php" src/ Classes/
grep -rn "strcmp.*token\|strcmp.*hash" --include="*.php" src/ Classes/

# Verify hash_equals is used for sensitive comparisons
grep -rn "hash_equals" --include="*.php" src/ Classes/
```

### JWT Vulnerabilities

```bash
# Detect JWT libraries and verify algorithm pinning
grep -rn "JWT::decode" --include="*.php" src/ Classes/
grep -rn "new Key(" --include="*.php" src/ Classes/
grep -rn "'none'" --include="*.php" src/ Classes/ | grep -i jwt
grep -rn "alg.*HS256.*RS256\|alg.*none" --include="*.php" src/ Classes/
```

### SAML Login CSRF (Unsolicited Responses)

```bash
# ACS validation: a call without a request ID accepts any signed response
grep -rn "processResponse(\|->isValid(" --include="*.php" src/ Classes/
# Is the AuthnRequest ID kept per browser? (login() with $stay = true returns the URL)
grep -rn "getLastRequestID\|->login(" --include="*.php" src/ Classes/
grep -rn "rejectUnsolicitedResponsesWithInResponseTo" --include="*.php" src/ Classes/ config/ Configuration/
```

Finding and expected fix: see "SAML Login CSRF" in `authentication-patterns.md`.

### Missing MFA

```bash
# Check if MFA/2FA is implemented
grep -rn "totp\|two.factor\|2fa\|mfa\|otp" -i --include="*.php" src/ Classes/
grep -rn "OTPHP\|TwoFactor\|GoogleAuthenticator" --include="*.php" src/ Classes/
```

---

## Testing Patterns

### Password Hashing Tests

```php
<?php

declare(strict_types=1);

namespace Tests\Security;

use PHPUnit\Framework\TestCase;

final class PasswordHashingTest extends TestCase
{
    public function testPasswordUsesArgon2idOrBcrypt(): void
    {
        $password = 'test-password-123';
        $hash = password_hash($password, PASSWORD_ARGON2ID);

        // Verify hash uses Argon2id
        self::assertStringStartsWith('$argon2id$', $hash);
        self::assertTrue(password_verify($password, $hash));
    }

    public function testPasswordNeedsRehashDetectsOutdatedAlgorithm(): void
    {
        $password = 'test-password-123';

        // Simulate a hash created with bcrypt (old algorithm)
        $bcryptHash = password_hash($password, PASSWORD_BCRYPT, ['cost' => 10]);

        // password_needs_rehash should return true when checking against Argon2id
        self::assertTrue(
            password_needs_rehash($bcryptHash, PASSWORD_ARGON2ID),
        );
    }

    public function testHashEqualsTimingSafe(): void
    {
        $expected = bin2hex(random_bytes(32));
        $correct = $expected;
        $incorrect = bin2hex(random_bytes(32));

        self::assertTrue(hash_equals($expected, $correct));
        self::assertFalse(hash_equals($expected, $incorrect));
    }
}
```

### Session Security Tests

```php
<?php

declare(strict_types=1);

namespace Tests\Security;

use PHPUnit\Framework\TestCase;

final class SessionSecurityTest extends TestCase
{
    public function testSessionRegeneratesIdAfterLogin(): void
    {
        // Simulate session
        $oldSessionId = session_create_id();

        // After login, session ID should change
        session_regenerate_id(true);
        $newSessionId = session_id();

        self::assertNotSame($oldSessionId, $newSessionId);
    }

    public function testSessionCookieConfiguration(): void
    {
        $params = session_get_cookie_params();

        self::assertTrue($params['httponly'], 'Session cookie must be httponly');
        self::assertTrue($params['secure'], 'Session cookie must be secure');
        self::assertContains(
            $params['samesite'],
            ['Lax', 'Strict'],
            'Session cookie must have SameSite attribute',
        );
    }
}
```

### Rate Limiting Tests

```php
<?php

declare(strict_types=1);

namespace Tests\Security;

use PHPUnit\Framework\TestCase;

final class RateLimitingTest extends TestCase
{
    public function testBlocksAfterMaxAttempts(): void
    {
        $cache = new ArrayCache();
        $logger = new NullLogger();
        $limiter = new AuthenticationRateLimiter($cache, $logger);

        $username = 'testuser';
        $ip = '192.168.1.1';

        // Record 5 failures (the per-user maximum)
        for ($i = 0; $i < 5; $i++) {
            $limiter->recordFailure($username, $ip);
        }

        // The next check should throw
        $this->expectException(TooManyAttemptsException::class);
        $limiter->checkLimits($username, $ip);
    }

    public function testClearsUserCounterOnSuccess(): void
    {
        $cache = new ArrayCache();
        $logger = new NullLogger();
        $limiter = new AuthenticationRateLimiter($cache, $logger);

        $username = 'testuser';
        $ip = '192.168.1.1';

        // Record 3 failures
        for ($i = 0; $i < 3; $i++) {
            $limiter->recordFailure($username, $ip);
        }

        // Successful login clears user counter
        $limiter->clearOnSuccess($username, $ip);

        // Should not throw -- user counter was reset
        $limiter->checkLimits($username, $ip);

        // This assertion passes if no exception was thrown
        self::assertTrue(true);
    }
}
```
