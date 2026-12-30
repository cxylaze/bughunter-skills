<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# API Security — Authorization Code Examples (API1, API3, API5)

Full vulnerable/secure PHP examples for object-, property-, and function-level authorization. Detection patterns and rules are in `api-security.md` (same directory); open this file when implementing or auditing authorization in PHP/Symfony/Laravel.

## API1:2025 - Broken Object-Level Authorization (BOLA)

BOLA occurs when an API endpoint accepts an object identifier from the client and fails
to verify that the authenticated user has permission to access the referenced object.
This is the most prevalent and impactful API vulnerability.

### Detection Patterns

- Endpoints that accept resource IDs (e.g., `/api/v1/orders/{id}`) without ownership checks
- Controllers that call `find($id)` or `findOneBy(['id' => $id])` without scoping to the current user
- Missing authorization middleware or voter/policy checks on resource retrieval
- Sequential/predictable resource IDs that invite enumeration

```php
<?php

declare(strict_types=1);

// VULNERABLE: Direct object reference without authorization
// Any authenticated user can access any order by changing the ID
class OrderController
{
    public function show(int $id): JsonResponse
    {
        $order = $this->orderRepository->find($id);

        if ($order === null) {
            return new JsonResponse(['error' => 'Not found'], 404);
        }

        return new JsonResponse($order->toArray());
    }
}
```

```php
<?php

declare(strict_types=1);

// SECURE: Scoped query - only retrieves orders belonging to the authenticated user
class OrderController
{
    public function show(int $id, Request $request): JsonResponse
    {
        $user = $request->getAttribute('authenticated_user');

        $order = $this->orderRepository->findOneBy([
            'id' => $id,
            'userId' => $user->getId(),
        ]);

        if ($order === null) {
            return new JsonResponse(['error' => 'Not found'], 404);
        }

        return new JsonResponse($order->toArray());
    }
}
```

```php
<?php

declare(strict_types=1);

// SECURE: Authorization voter pattern (Symfony)
class OrderController extends AbstractController
{
    #[Route('/api/orders/{id}', methods: ['GET'])]
    public function show(Order $order): JsonResponse
    {
        $this->denyAccessUnlessGranted('VIEW', $order);

        return $this->json($order, context: ['groups' => 'order:read']);
    }
}

// Corresponding voter
class OrderVoter extends Voter
{
    protected function supports(string $attribute, mixed $subject): bool
    {
        return $subject instanceof Order && in_array($attribute, ['VIEW', 'EDIT', 'DELETE'], true);
    }

    protected function voteOnAttribute(string $attribute, mixed $subject, TokenInterface $token): bool
    {
        $user = $token->getUser();

        return match ($attribute) {
            'VIEW', 'EDIT', 'DELETE' => $subject->getOwner() === $user,
            default => false,
        };
    }
}
```

```php
<?php

declare(strict_types=1);

// SECURE: Laravel policy pattern
class OrderPolicy
{
    public function view(User $user, Order $order): bool
    {
        return $user->id === $order->user_id;
    }

    public function update(User $user, Order $order): bool
    {
        return $user->id === $order->user_id;
    }
}

// Controller using the policy
class OrderController extends Controller
{
    public function show(Order $order): JsonResponse
    {
        $this->authorize('view', $order);

        return response()->json($order);
    }
}
```

### Scoped Queries Pattern

A repository-level approach ensures every query is scoped automatically, removing the
risk of developers forgetting authorization checks on individual endpoints.

```php
<?php

declare(strict_types=1);

// SECURE: Repository that always scopes queries to the current user
final class ScopedOrderRepository
{
    public function __construct(
        private readonly EntityManagerInterface $em,
        private readonly Security $security,
    ) {}

    public function find(int $id): ?Order
    {
        $user = $this->security->getUser()
            ?? throw new AccessDeniedException('Authentication required');

        return $this->em->getRepository(Order::class)->findOneBy([
            'id' => $id,
            'owner' => $user,
        ]);
    }

    /**
     * @return Order[]
     */
    public function findAll(): array
    {
        $user = $this->security->getUser()
            ?? throw new AccessDeniedException('Authentication required');

        return $this->em->getRepository(Order::class)->findBy([
            'owner' => $user,
        ]);
    }
}
```

---

## API3:2025 - Broken Object Property Level Authorization

This category combines two former issues: mass assignment (accepting all fields from
the request body) and excessive data exposure (returning more data than the client
needs). APIs should only accept known, allowed fields on input and return only the
fields the client is authorized to see.

### Mass Assignment

```php
<?php

declare(strict_types=1);

// VULNERABLE: Mass assignment - accepting all request fields directly
class UserController
{
    public function update(Request $request, int $id): JsonResponse
    {
        $user = $this->userRepository->find($id);

        // Attacker can send {"role": "admin", "is_verified": true} in the request body
        foreach ($request->toArray() as $key => $value) {
            $setter = 'set' . ucfirst($key);
            if (method_exists($user, $setter)) {
                $user->$setter($value);
            }
        }

        $this->em->flush();

        return new JsonResponse($user->toArray());
    }
}
```

```php
<?php

declare(strict_types=1);

// VULNERABLE: Laravel mass assignment without $fillable
class User extends Model
{
    // No $fillable or $guarded defined - all columns assignable
}

// Attacker sends POST with {"name": "Alice", "is_admin": true}
$user = User::create($request->all());
```

```php
<?php

declare(strict_types=1);

// SECURE: Explicit allowlist of updatable fields
class UserController
{
    private const array ALLOWED_UPDATE_FIELDS = ['name', 'email', 'bio'];

    public function update(Request $request, int $id): JsonResponse
    {
        $user = $this->userRepository->find($id);
        $data = $request->toArray();

        foreach (self::ALLOWED_UPDATE_FIELDS as $field) {
            if (array_key_exists($field, $data)) {
                $setter = 'set' . ucfirst($field);
                $user->$setter($data[$field]);
            }
        }

        $this->em->flush();

        return new JsonResponse($user->toArray());
    }
}
```

```php
<?php

declare(strict_types=1);

// SECURE: Laravel with explicit $fillable
class User extends Model
{
    protected $fillable = ['name', 'email', 'bio'];

    // 'role', 'is_admin', 'email_verified_at' are NOT fillable
}
```

### Excessive Data Exposure

```php
<?php

declare(strict_types=1);

// VULNERABLE: Returning entire model including sensitive fields
class UserController
{
    public function show(int $id): JsonResponse
    {
        $user = $this->userRepository->find($id);

        // Exposes password_hash, internal_notes, ssn, etc.
        return new JsonResponse($user->toArray());
    }
}
```

```php
<?php

declare(strict_types=1);

// SECURE: DTO pattern - only expose intended fields
final readonly class UserPublicDto
{
    public function __construct(
        public int $id,
        public string $name,
        public string $email,
        public string $createdAt,
    ) {}

    public static function fromEntity(User $user): self
    {
        return new self(
            id: $user->getId(),
            name: $user->getName(),
            email: $user->getEmail(),
            createdAt: $user->getCreatedAt()->format('c'),
        );
    }
}

class UserController
{
    public function show(int $id): JsonResponse
    {
        $user = $this->userRepository->find($id);

        return new JsonResponse(UserPublicDto::fromEntity($user));
    }
}
```

```php
<?php

declare(strict_types=1);

// SECURE: Symfony serialization groups
use Symfony\Component\Serializer\Attribute\Groups;

class User
{
    #[Groups(['user:read', 'user:admin'])]
    private int $id;

    #[Groups(['user:read', 'user:admin'])]
    private string $name;

    #[Groups(['user:admin'])]  // Only visible to admin API consumers
    private string $internalNotes;

    #[Groups([])]  // Never serialized
    private string $passwordHash;
}

// In controller: serialize with appropriate group
return $this->json($user, context: ['groups' => 'user:read']);
```

---

## API5:2025 - Broken Function-Level Authorization

This vulnerability occurs when administrative or privileged endpoints are accessible
to regular users. APIs often expose a larger attack surface than web UIs because they
may have admin-only routes that are not hidden behind a UI element.

### Detection Patterns

- Admin endpoints (e.g., `/api/admin/users`) accessible without admin role check
- Different authorization requirements per HTTP method not enforced (GET allowed, but DELETE should be restricted)
- Endpoints relying on client-side role checks or UI hiding instead of server-side enforcement
- Missing role/permission middleware on route groups

```php
<?php

declare(strict_types=1);

// VULNERABLE: No role check on admin endpoint
#[Route('/api/admin/users', methods: ['GET'])]
public function listAllUsers(): JsonResponse
{
    // Any authenticated user can access the admin user list
    $users = $this->userRepository->findAll();

    return $this->json($users);
}

// VULNERABLE: HTTP method not restricted - GET is allowed but DELETE should require admin
#[Route('/api/users/{id}', methods: ['GET', 'PUT', 'DELETE'])]
public function handleUser(int $id, Request $request): JsonResponse
{
    $user = $this->userRepository->find($id);

    return match ($request->getMethod()) {
        'GET' => $this->json($user),
        'PUT' => $this->updateUser($user, $request),
        'DELETE' => $this->deleteUser($user), // No admin check!
        default => new JsonResponse(null, 405),
    };
}
```

```php
<?php

declare(strict_types=1);

// SECURE: Role-based middleware on route groups (Symfony)
use Symfony\Component\Security\Http\Attribute\IsGranted;

#[Route('/api/admin')]
#[IsGranted('ROLE_ADMIN')]
class AdminUserController extends AbstractController
{
    #[Route('/users', methods: ['GET'])]
    public function listAllUsers(): JsonResponse
    {
        return $this->json($this->userRepository->findAll(), context: ['groups' => 'admin:read']);
    }

    #[Route('/users/{id}', methods: ['DELETE'])]
    public function deleteUser(User $user): JsonResponse
    {
        $this->em->remove($user);
        $this->em->flush();

        return new JsonResponse(null, 204);
    }
}

// SECURE: Per-method authorization
#[Route('/api/users/{id}')]
class UserController extends AbstractController
{
    #[Route(methods: ['GET'])]
    public function show(User $user): JsonResponse
    {
        $this->denyAccessUnlessGranted('VIEW', $user);

        return $this->json($user, context: ['groups' => 'user:read']);
    }

    #[Route(methods: ['DELETE'])]
    #[IsGranted('ROLE_ADMIN')]
    public function delete(User $user): JsonResponse
    {
        $this->em->remove($user);
        $this->em->flush();

        return new JsonResponse(null, 204);
    }
}
```

```php
<?php

declare(strict_types=1);

// SECURE: Laravel middleware on route groups
// routes/api.php
Route::middleware(['auth:sanctum', 'role:admin'])->prefix('admin')->group(function () {
    Route::get('/users', [AdminUserController::class, 'index']);
    Route::delete('/users/{user}', [AdminUserController::class, 'destroy']);
});

Route::middleware(['auth:sanctum'])->group(function () {
    Route::get('/users/{user}', [UserController::class, 'show']);
    // DELETE is not available here for regular users
});
```
