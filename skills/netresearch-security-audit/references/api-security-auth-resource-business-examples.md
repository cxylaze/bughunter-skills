<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# API Security — Authentication, Resource, and Business-Flow Examples (API2, API4, API6)

Full vulnerable/secure PHP examples for authentication, resource limits, and sensitive business flows. Detection patterns and rules are in `api-security.md` (same directory); open this file when implementing JWT/API-key handling, pagination/rate limiting, or coupon/business-flow abuse controls.

## API2:2025 - Broken Authentication

API authentication differs from traditional web authentication. APIs typically rely on
tokens (JWT, API keys, OAuth2 bearer tokens) rather than session cookies. Weaknesses
include missing token expiration, weak token generation, insecure token storage, and
lack of proper token validation.

### Detection Patterns

- API keys transmitted in URL query parameters (logged in server/proxy logs)
- Missing or excessively long JWT `exp` claims
- JWTs signed with weak secrets or using the `none` algorithm
- API keys that never expire and cannot be rotated
- Missing brute-force protection on authentication endpoints
- Tokens not validated on every request

```php
<?php

declare(strict_types=1);

// VULNERABLE: API key in URL query parameter - appears in access logs, browser history, referer headers
// GET /api/data?api_key=sk_live_abc123
$apiKey = $_GET['api_key'] ?? '';
```

```php
<?php

declare(strict_types=1);

// SECURE: API key in Authorization header
// Authorization: Bearer sk_live_abc123
$authHeader = $_SERVER['HTTP_AUTHORIZATION'] ?? '';
$apiKey = '';
if (str_starts_with($authHeader, 'Bearer ')) {
    $apiKey = substr($authHeader, 7);
}
```

```php
<?php

declare(strict_types=1);

// VULNERABLE: JWT with no expiration, weak secret, and (on older firebase/php-jwt <6.0)
// no algorithm enforcement. On modern firebase/php-jwt (>=6.0) the Key object
// pins the algorithm, so the primary issues here are the missing `exp` claim
// and the guessable secret.
use Firebase\JWT\JWT;

$payload = [
    'sub' => $user->getId(),
    'name' => $user->getName(),
    // No 'exp' claim — token never expires.
];
$token = JWT::encode($payload, 'secret123', 'HS256'); // Short, guessable secret

// Decoding. On firebase/php-jwt >=6.0 the Key object pins the algorithm
// (so "alg:none" forgery is not possible). On older libraries or when the
// second argument is just a string, the algorithm is not enforced and an
// attacker can forge tokens by setting `"alg": "none"` in the header.
```

```php
<?php

declare(strict_types=1);

// SECURE: JWT with proper expiration, strong secret, algorithm enforcement
use Firebase\JWT\JWT;
use Firebase\JWT\Key;

final class TokenService
{
    private const int ACCESS_TOKEN_TTL = 900;    // 15 minutes
    private const int REFRESH_TOKEN_TTL = 604800; // 7 days

    public function __construct(
        private readonly string $secretKey, // At least 256 bits from secure random source
    ) {}

    public function createAccessToken(User $user): string
    {
        $now = time();

        return JWT::encode([
            'iss' => 'https://api.example.com',
            'sub' => $user->getId(),
            'iat' => $now,
            'nbf' => $now,
            'exp' => $now + self::ACCESS_TOKEN_TTL,
            'jti' => bin2hex(random_bytes(16)), // Unique token ID for revocation
        ], $this->secretKey, 'HS256');
    }

    public function validateToken(string $token): object
    {
        // Explicitly specify allowed algorithms to prevent "none" algorithm attack
        return JWT::decode($token, new Key($this->secretKey, 'HS256'));
    }
}
```

```php
<?php

declare(strict_types=1);

// VULNERABLE: Weak API key generation
$apiKey = md5(uniqid()); // Predictable source; the 128-bit md5 output is not 128 bits of entropy
$apiKey = base64_encode($userId . ':' . time()); // Trivially guessable

// SECURE: Cryptographically strong API key generation
$apiKey = bin2hex(random_bytes(32)); // 256 bits of cryptographic randomness
$hashedKey = hash('sha256', $apiKey); // Store only the hash in the database
```

---

## API4:2025 - Unrestricted Resource Consumption

APIs that do not limit request rates, payload sizes, pagination, or query complexity
are vulnerable to denial-of-service attacks and resource exhaustion. Attackers can
send large payloads, request massive result sets, or flood endpoints with requests.

### Detection Patterns

- No rate limiting middleware on any endpoint
- Pagination without maximum page size enforcement
- No request body size limits
- No query complexity or depth limits (especially GraphQL)
- Expensive operations (search, export, report generation) without throttling

```php
<?php

declare(strict_types=1);

// VULNERABLE: No rate limiting, no pagination limit
class ProductController
{
    public function list(Request $request): JsonResponse
    {
        $page = (int) ($request->query->get('page', 1));
        $limit = (int) ($request->query->get('limit', 10));

        // Attacker sends ?limit=1000000 to dump entire database
        $products = $this->repository->findBy([], null, $limit, ($page - 1) * $limit);

        return new JsonResponse($products);
    }
}
```

```php
<?php

declare(strict_types=1);

// SECURE: Enforced pagination limits
class ProductController
{
    private const int MAX_PAGE_SIZE = 100;
    private const int DEFAULT_PAGE_SIZE = 20;

    public function list(Request $request): JsonResponse
    {
        $page = max(1, (int) ($request->query->get('page', 1)));
        $limit = min(
            self::MAX_PAGE_SIZE,
            max(1, (int) ($request->query->get('limit', self::DEFAULT_PAGE_SIZE)))
        );

        $products = $this->repository->findBy([], null, $limit, ($page - 1) * $limit);
        $total = $this->repository->count([]);

        return new JsonResponse([
            'data' => $products,
            'meta' => [
                'page' => $page,
                'limit' => $limit,
                'total' => $total,
                'pages' => (int) ceil($total / $limit),
            ],
        ]);
    }
}
```

### Rate Limiting Middleware

```php
<?php

declare(strict_types=1);

// SECURE: Fixed-window rate limiter middleware
final class RateLimitMiddleware
{
    public function __construct(
        private readonly CacheInterface $cache,
        private readonly int $maxRequests = 60,
        private readonly int $windowSeconds = 60,
    ) {}

    public function process(Request $request, RequestHandlerInterface $handler): Response
    {
        $identifier = $this->getClientIdentifier($request);
        $key = 'rate_limit:' . $identifier;

        $current = (int) $this->cache->get($key, fn () => 0);

        if ($current >= $this->maxRequests) {
            return new JsonResponse(
                ['error' => 'Rate limit exceeded', 'retry_after' => $this->windowSeconds],
                429,
                ['Retry-After' => (string) $this->windowSeconds]
            );
        }

        $this->cache->set($key, $current + 1, $this->windowSeconds);

        $response = $handler->handle($request);

        return $response->withHeader('X-RateLimit-Limit', (string) $this->maxRequests)
            ->withHeader('X-RateLimit-Remaining', (string) ($this->maxRequests - $current - 1));
    }

    private function getClientIdentifier(Request $request): string
    {
        // Prefer authenticated user ID; fall back to IP
        $user = $request->getAttribute('authenticated_user');
        if ($user !== null) {
            return 'user:' . $user->getId();
        }

        return 'ip:' . $request->getClientIp();
    }
}
```

```php
<?php

declare(strict_types=1);

// SECURE: Symfony rate limiter configuration
// config/packages/rate_limiter.yaml equivalent in PHP
use Symfony\Component\RateLimiter\RateLimiterFactory;

// Fixed window: 100 requests per minute
$apiLimiter = new RateLimiterFactory([
    'id' => 'api',
    'policy' => 'fixed_window',
    'limit' => 100,
    'interval' => '1 minute',
], $cacheStorage);

// Sliding window: 1000 requests per hour (smoother distribution)
$searchLimiter = new RateLimiterFactory([
    'id' => 'api_search',
    'policy' => 'sliding_window',
    'limit' => 1000,
    'interval' => '1 hour',
], $cacheStorage);
```

---

## API6:2025 - Unrestricted Access to Sensitive Business Flows

Some business flows (account registration, purchasing, coupon redemption, password
reset) are sensitive to automated abuse even when each individual request is
technically authorized. Protection requires understanding the business context and
implementing anti-automation measures.

### Detection Patterns

- High-value endpoints without CAPTCHA or proof-of-work
- Coupon/discount endpoints without per-user limits
- Registration/signup without email verification throttling
- Checkout/purchase flows without device fingerprinting or velocity checks
- Ticket/reservation systems vulnerable to scalping bots

```php
<?php

declare(strict_types=1);

// VULNERABLE: Coupon redemption with no per-user or per-coupon limits
class CouponController
{
    public function redeem(Request $request): JsonResponse
    {
        $code = $request->toArray()['code'];
        $coupon = $this->couponRepository->findOneBy(['code' => $code, 'active' => true]);

        if ($coupon === null) {
            return new JsonResponse(['error' => 'Invalid coupon'], 400);
        }

        // No check if user already used this coupon
        // No check on total redemption count
        $this->applyDiscount($coupon, $request->getAttribute('authenticated_user'));

        return new JsonResponse(['message' => 'Coupon applied']);
    }
}
```

```php
<?php

declare(strict_types=1);

// SECURE: Business logic protections against automation abuse
class CouponController
{
    public function __construct(
        private readonly CouponRepository $couponRepository,
        private readonly RedemptionRepository $redemptionRepository,
        private readonly CaptchaVerifier $captchaVerifier,
        private readonly RateLimiterFactory $rateLimiter,
    ) {}

    public function redeem(Request $request): JsonResponse
    {
        $user = $request->getAttribute('authenticated_user');
        $data = $request->toArray();

        // Anti-automation: verify CAPTCHA on sensitive operations
        if (!$this->captchaVerifier->verify($data['captcha_token'] ?? '')) {
            return new JsonResponse(['error' => 'CAPTCHA verification failed'], 400);
        }

        // Rate limit: max 5 coupon attempts per user per hour
        $limiter = $this->rateLimiter->create('coupon_redeem:' . $user->getId());
        if (!$limiter->consume()->isAccepted()) {
            return new JsonResponse(['error' => 'Too many attempts'], 429);
        }

        $coupon = $this->couponRepository->findOneBy([
            'code' => $data['code'],
            'active' => true,
        ]);

        if ($coupon === null) {
            return new JsonResponse(['error' => 'Invalid coupon'], 400);
        }

        // Per-user redemption check
        $existingRedemption = $this->redemptionRepository->findOneBy([
            'coupon' => $coupon,
            'user' => $user,
        ]);

        if ($existingRedemption !== null) {
            return new JsonResponse(['error' => 'Coupon already used'], 400);
        }

        // Global redemption limit check
        $totalRedemptions = $this->redemptionRepository->count(['coupon' => $coupon]);
        if ($totalRedemptions >= $coupon->getMaxRedemptions()) {
            return new JsonResponse(['error' => 'Coupon limit reached'], 400);
        }

        $this->applyDiscount($coupon, $user);

        return new JsonResponse(['message' => 'Coupon applied']);
    }
}
```
