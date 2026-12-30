# More to check: deployment, exposure, firmware, protocols, sandboxes, and smart contracts

Detailed checks for the `More to check` classes in ATTACK-CLASSES.md. Open when the target ships builds or routes, exposes data or diagnostics, runs on devices, speaks TLS/messaging protocols, sandboxes untrusted code, or includes smart contracts. Each check states the required property; `Signals:` lists grep terms that locate the code.

**More to check: Deployment and exposed services** (subagent_type: `general`)
- **Retired and shadow API routes**: Look at gateway and router tables for old versions, preview or staging hosts, and schema or introspection routes. Each routed version must have a current owner and the same authentication, authorization, and limits as the current version; retired versions must be unrouted at gateway and origin.
  Signals: v1, legacy, deprecated, staging, introspection, swagger
- **Sample and default content in release builds**: Look at release images, packaging, and reset or clone paths. Sample applications, demo tenants, example configurations, and default principals must be absent from release builds, and a reset must not restore a default credential or reopen setup on a reachable listener.
  Signals: sample, demo, default_password, seed, fixture
- **Mode flags as security gates**: Each route, authentication bypass, seed user, debug tool, or weaker setting that a mode flag turns on (`import.meta.env.DEV`, a `NODE_ENV` check, `app.get('env')`, `settings.DEBUG`, a `dev` profile, `cfg!(debug_assertions)`): the name of the flag is not its condition. Trace what sets the flag, when it is evaluated, and its value when unset (Express `env` and a check for not `production` are on when `NODE_ENV` is unset). Check which shipped builds and deployments turn it on, such as staging, preview, test, or self-hosted ones. Report when a lower-trust caller reaches a privileged action, sensitive data, or a weakened control there; dev-only code must be left out of the shipped build and routes, or require authorization.
  Signals: dev, meta, node_env, is_dev

**More to check: Exposure of data** (subagent_type: `general`)
- **Obvious things: source maps and diagnostic build output**: Production build and bundler configuration, static-asset publish steps, and framework diagnostic settings: source maps with embedded original sources, build manifests, profilers, and management endpoints. Production output must exclude them, or serve them only behind reader authorization, and old deployment slots must not keep them reachable.
  Signals: sourcemap, source_map, devtool, actuator, profiler

**More to check: Firmware and devices** (subagent_type: `general`)
- **Debug and manufacturing capability in production builds**: Debug-port, serial-console, and manufacturing-command configuration in production builds: each capability must be disabled or require device-bound authorization per operation, and must be gated on a lifecycle state that no boot mode, strap, or maintenance command can move back.
  Signals: jtag, uart, swd, manufactur, fuse, debug
- **Secret-independent and fault-tolerant security decisions**: Verification and secret-handling routines in boot, authentication, and cryptographic code: branches, table indexes, and loop lengths must not depend on secrets; pass/fail results must default to failure, use non-trivial encoded values, and be checked more than once before a security transition.
  Signals: memcmp, constant_time, glitch, fault, boot
- **Presence and interlock inputs**: Handlers that reset, recover, unlock, override an interlock, or enable an actuator: presence and interlock inputs must come from signals that software and the command channel cannot write, must be fresh for that one action, and must select the denied or safe state when lost or stale.
  Signals: interlock, presence, actuator, button, unlock

**More to check: Protocols and messaging** (subagent_type: `general`)
- **TLS negotiation and endpoint identity**: TLS setup code and configuration for every client and listener: verifier callbacks, hostname checks, minimum version, cipher lists, opportunistic-upgrade handlers, resumption caches. Chain and name validation must be on, a minimum version enforced, the upgrade mandatory with buffered plaintext discarded, and resumed sessions bound to the validated identity.
  Signals: tls, ssl, starttls, hostname, cipher, resumption

**More to check: Sandboxes and untrusted code** (subagent_type: `general`)
- **Restricted interpreter object graph**: Every object, callback, error value, and module loader that a host passes into a restricted script realm: none may lead to host constructors, prototypes, reflection, or native bindings; modules must resolve from an explicit map; and an OS-level boundary must confine the interpreter process itself.
  Signals: vm, sandbox, realm, isolate, quickjs

**More to check: Smart contracts and consensus** (subagent_type: `general`)
- **Signed-digest domain binding and signer counting**: Every digest that a signature verifier rebuilds: it must bind chain, verifying contract, action, signer-scoped nonce, and expiry in an unambiguous encoding; the nonce must be consumed atomically; malleable signature forms must be rejected; threshold checks must count each validated, current signer once.
  Signals: ecrecover, eip712, nonce, permit, signature, threshold
- **Rounding direction and ledger conservation**: Share, fee, reward, and exchange-rate code: it must multiply before dividing, convert decimal scales explicitly, round against the caller on entry and exit, credit the measured balance change and not the requested amount, and price shares from internally tracked totals that direct donations cannot move.
  Signals: shares, decimals, round, total_assets, mul_div
- **Contract caller checks and initializer closure**: Each state-changing contract function, fallback, batch path, and module hook: authorization must check the immediate caller, never the transaction originator, before any mutation; initializers must run atomically with deployment, be disabled on implementation contracts, and sit behind a monotonic version guard.
  Signals: only_owner, onlyowner, initializer, upgradeable, payable
- **Commit before external call; check call result**: Every external call, value transfer, and token hook in contract code: state must be committed before the call, or one lock must cover every entry point and pricing view that shares the state; every call result must be checked, and a failure must revert the dependent accounting.
  Signals: reentran, non_reentrant, safe_transfer, external_call
- **Participant-movable price, power, entropy, and order**: Inputs to a value-bearing decision that a participant can move within one transaction or block: prices need freshness, round-completeness, decimal, and deviation checks; voting power needs an earlier snapshot; entropy must not come from block fields; swaps and claims need a caller-set minimum outcome and deadline.
  Signals: oracle, price, twap, slippage, deadline, votes
- **Upgrade layout, delegated target, and address code identity**: Proxy upgrades, delegated-execution targets, and trusted addresses: a target must come from a fixed authorized set and never from input; a new implementation must keep storage slot order and namespaces; trust in a predicted or deployed address must bind deployer, salt, and code hash, not code size.
  Signals: delegatecall, implementation, create2, extcodesize, storage_slot, proxy
