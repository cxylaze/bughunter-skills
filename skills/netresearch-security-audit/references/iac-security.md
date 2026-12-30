<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# Infrastructure-as-Code Security

IaC defines cloud and container infrastructure in version-controlled files; misconfigurations deploy automatically and at scale. This reference covers Dockerfiles, Docker Compose, Kubernetes, Terraform, and Ansible. Full vulnerable/secure code examples and verbatim detection patterns are in the detail files at the end; this file keeps the audit rules and the secure settings.

## Dockerfile

- **Non-root.** Containers default to root (UID 0); a compromised app then has full root in the container, easing escape. Create a dedicated user/group (e.g. UID/GID 1001, shell `/bin/false`), `COPY --chown=appuser:appgroup`, and put `USER appuser` before `CMD`/`ENTRYPOINT`. Flag explicit `USER root`, a missing `USER`, and `USER` after the last `CMD`/`ENTRYPOINT`. Missing-`USER` is a whole-file property — check per file (`grep -qE '^\s*USER\b'`; no match = missing), not with a line regex alone.
- **No secrets in layers.** Every `COPY`/`ADD`/`RUN`/`ARG` layer persists in image history; deleting a secret in a later layer does not remove it. Flag copied `.env` files, secret-named `ARG`s (`PASSWORD|SECRET|TOKEN|API_KEY|PRIVATE_KEY|CREDENTIALS` — values show in `docker history`), and `RUN` commands embedding `Authorization: Bearer` or `PASSWORD=`/`TOKEN=` assignments. Use BuildKit secret mounts (`RUN --mount=type=secret,id=...`, built with `docker buildx build --secret id=...,src=...`) so secrets never enter a layer, and a `.dockerignore` excluding `.env`, `.env.*`, `*.pem`, `*.key`, `credentials.json`, `secrets/`.
- **Pin base images.** No tag means mutable `:latest`; a compromised registry or a breaking update lands silently. Pin a version tag (`python:3.12-slim`), best an immutable digest (`python:3.12-slim@sha256:...`). Flag `FROM <name>` with no tag/digest and explicit `:latest`.
- **`COPY`, not `ADD`.** `ADD` fetches remote URLs with no checksum verification and auto-extracts archives (tar path traversal such as `../../etc/passwd`, zip bombs). Use `COPY` for local files; for a remote file, download in `RUN` and verify with `sha256sum -c` before extracting. Flag every `ADD`, especially `ADD https://`.
- **Multi-stage builds.** Build with the full toolchain in a builder stage; copy only production dependencies and compiled output into a minimal final image. Compilers, package managers, source, dev dependencies, and build-time secrets stay out of production.
- Scan images with Trivy, Grype, or Snyk before deployment; include a `HEALTHCHECK` for orchestration readiness.

## Docker Compose

- **Never `privileged: true`** — it disables almost all isolation, grants host devices and kernel-module loading, and makes host escape trivial. Instead `cap_drop: [ALL]`, add back only what is needed (e.g. `NET_BIND_SERVICE` only for ports < 1024), `security_opt: [no-new-privileges:true]`, `read_only: true` with explicit `tmpfs` for writable paths (`/tmp`, `/var/run`). Flag `cap_add` of `SYS_ADMIN`, `SYS_PTRACE`, or `ALL`.
- **No sensitive host mounts.** `/var/run/docker.sock` gives control of the Docker daemon; `/`, `/etc`, `/proc`, `/sys`, `/dev` mounts expose or let the container modify the host. Mount named volumes or single config files read-only (`:ro`) instead.
- **`expose:`, not `ports:`, for internal services.** `ports:` publishes on the host/network; `expose:` is reachable only inside the Docker network. Flag published database/cache ports (5432, 3306, 27017, 6379) and ports bound to all interfaces; bind `127.0.0.1:8080:8080` when behind a reverse proxy. Segment networks: frontend/backend, with the backend `internal: true` (no external access).
- **Resource limits on every service** (`deploy.resources.limits`/`reservations` cpus and memory; `mem_limit`/`cpus` for compose v2), or a compromised container can starve the host and everything on it.
- **No plaintext secrets** in `environment:` or a committed `.env` — visible to anyone with repo access. Use Docker secrets (Swarm mode; `external: true`, managed outside compose, e.g. via `docker secret create`) or external secret management. Flag `PASSWORD=`/`SECRET=`/`API_KEY=`/`TOKEN=`/`PRIVATE_KEY=` in `environment:`.

## Kubernetes

- **Least-privilege RBAC.** A `ClusterRoleBinding` to `cluster-admin`, or wildcard `apiGroups`/`resources`/`verbs: ["*"]`, lets any compromised workload take over the cluster. Use namespace-scoped `Role`/`RoleBinding`, specific verbs (`get`/`list`/`watch`), and `resourceNames` where possible.
- **NetworkPolicy default-deny.** Without it, every pod can reach every pod in every namespace on every port; the absence is the vulnerability. Set default-deny ingress and egress per namespace (`podSelector: {}`, no rules), then allow only specific traffic (source `podSelector` + port).
- **Pod security context.** Flag missing context, `runAsUser: 0`, `privileged: true`, `allowPrivilegeEscalation: true`. Secure: pod-level `runAsNonRoot: true`, `runAsUser`/`runAsGroup`/`fsGroup` 1001, `seccompProfile.type: RuntimeDefault` (or `Localhost`); container-level `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true`, `capabilities.drop: [ALL]`; writable paths via `emptyDir` volumes.
- **No host namespaces.** `hostNetwork` (bind host ports, see host traffic, reach localhost services), `hostPID` (see host processes; ptrace, signals, `/proc`), and `hostIPC` (host shared memory) break isolation. All default to `false`; flag any `true`.
- **Requests and limits** (CPU and memory) on every container — e.g. requests `100m`/`128Mi`, limits `500m`/`256Mi` — or one pod starves the node (noisy neighbor / DoS; memory over limit = OOMKilled).
- **Secrets are base64, not encrypted.** Anyone with etcd or API access reads them; flag plaintext `env` values and committed `kind: Secret` `data:` for review. Use external-secrets-operator (sync from a vault such as AWS Secrets Manager), sealed-secrets (encrypted, safe in Git), or a CSI secret store driver.
- Enforce Pod Security Admission/Standards at the namespace level; set `automountServiceAccountToken: false` unless the workload needs API access.

## Terraform

- **S3: never public.** Flag ACLs `public-read`/`public-read-write` and policies with `Principal = "*"`. Every bucket needs `aws_s3_bucket_public_access_block` with all four settings `true` (block/ignore public ACLs, block public policy, restrict public buckets), server-side encryption (SSE-KMS preferred, `bucket_key_enabled = true`), and versioning enabled. A missing companion resource for a bucket is itself the finding.
- **Security groups: no open ingress.** Flag `0.0.0.0/0` and `::/0`, all-ports `protocol = "-1"`, especially on 22 (SSH), 3389 (RDP), 3306, 5432, 27017, 6379. Restrict to known CIDRs (e.g. bastion subnet `10.0.0.0/24`) or a source security group (e.g. only from the ALB on 443); prefer separate `aws_security_group_rule` resources for modularity and audit trail.
- **Encrypt storage.** RDS: `storage_encrypted = true` with a KMS key, `manage_master_user_password = true` (AWS-managed in Secrets Manager), `deletion_protection = true`, `skip_final_snapshot = false`, `multi_az = true`, `backup_retention_period = 30`, `iam_database_authentication_enabled = true`. EBS: `encrypted = true` with KMS. Absence of the encryption setting defaults to unencrypted — flag it.
- **Logging.** No CloudTrail or VPC Flow Logs means no breach detection or forensics. CloudTrail: `is_multi_region_trail = true`, `enable_log_file_validation = true`, KMS-encrypted, global service events, S3 data events, CloudWatch Logs delivery. Flow logs on every VPC (`traffic_type = "ALL"`, log group retention 365 days, KMS). A VPC without a matching `aws_flow_log` needs an inventory/policy check (Checkov CKV_AWS_11, tfsec, Terrascan AC_AWS_0059), not a name regex; grep for `enable_log_file_validation = false` and `is_multi_region_trail = false`.
- **No hardcoded credentials** in `.tf` files — they land in state, version control, and CI logs, and state holds plaintext values. Flag provider `access_key` (`AKIA...`)/`secret_key`, `password`/`secret`/`api_key`/`token` literals, GitHub tokens (`ghp_...`, `github_pat_...`), and secrets in `user_data`. Authenticate via environment variables, IAM roles/instance profiles, SSO, or `assume_role`; pass secrets as `sensitive = true` variables (via `TF_VAR_...` or a `.tfvars` outside VCS) or read them from Secrets Manager (`aws_secretsmanager_secret_version` + `templatefile`).
- State in an encrypted remote backend (S3 + DynamoDB, SSE-KMS); the state bucket itself versioned, logged, and access-controlled. `deletion_protection` on production databases and critical resources.

## Ansible

`environment:` is not a safe place for a secret. The action plugin prepends the variables to the module command, so the target runs `/bin/sh -c 'VAR=value python3 .../AnsiballZ_command.py'` and the value sits in `/proc/<pid>/cmdline`, readable by every local user unless `/proc` is mounted with `hidepid`. `no_log: true` hides it from Ansible output, not from the process table. Measured with ansible-core 2.22.0 and `connection: local`: a sentinel passed via `environment:` appeared verbatim in `ps`; via `stdin:` it did not, because module arguments travel inside the module payload.

- Pass secrets to `shell`/`command` tasks on standard input (`stdin:`, plus `stdin_add_newline: false` when the bytes must be exact) to a command that reads them there, with `no_log: true`.
- Same one level down: a secret in `argv:`/`command:` of `community.docker.docker_container_exec` (e.g. `mysql -p<password>`) stays readable through the Docker Engine API, which returns an exec's arguments in `ProcessConfig` (`GET /exec/<id>/json`, measured on Engine 29.9); stdin is not stored there. Use the module's `stdin:` and set `no_log: true` (the module does not mark `stdin` sensitive). `stdin:` needs `detach: false` and does not work over a TLS-secured TCP connection to the daemon — there, run the command on the Docker host or mount the secret as a file into the container.
- Detection is a lead, not a verdict: list files with `environment:` (`rg -l '^\s*environment:'`) and read each block in full; read `argv:`/`command:` of every `docker_container_exec` task (`rg -n -A12 'docker_container_exec'`).

## General IaC Practices

- Scan all IaC in CI/CD (Checkov, tfsec, Trivy, KICS); enforce guardrails with policy-as-code (OPA/Rego, Sentinel) before deployment.
- IaC changes go through pull-request review with security-focused reviewers; apply through CI/CD pipelines, not developer machines.
- Run drift detection regularly to catch manual changes that bypass IaC.
- Secrets scanning (Gitleaks, TruffleHog) on every commit.

## Detail Files

- `iac-docker-compose-examples.md` — full Dockerfile and Docker Compose vulnerable/secure examples and detection patterns (root user, layer secrets, base-image pinning, ADD vs COPY, multi-stage, privileged, host mounts, port exposure, limits, plaintext env secrets). Open with `muse.read` when writing a fix or needing a pattern verbatim.
- `iac-kubernetes-examples.md` — full Kubernetes examples and detection patterns (RBAC, NetworkPolicy, pod security, host namespaces, resource limits, plaintext Secrets). Open with `muse.read` when writing a manifest fix or needing a pattern verbatim.
- `iac-terraform-ansible-examples.md` — full Terraform and Ansible examples and detection patterns (public S3, open security groups, unencrypted storage, logging, hardcoded credentials; Ansible `environment:`/`stdin:` and `docker_container_exec` measurements). Open with `muse.read` when writing a fix or needing a pattern verbatim.
