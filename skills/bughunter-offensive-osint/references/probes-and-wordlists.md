# Probes & Wordlists

> Reference for the `offensive-osint` skill, §16. Copy-pasteable probe paths and wordlists, severity-annotated. Bulky tables and runnable recipes live in the detail files listed at the end; every §16.x heading stays here so lookups land, then follow the pointer.

## 16. Pre-built Wordlists & Probe Paths

### 16.1 Swagger / OpenAPI discovery — 27 paths

Probe each on every alive webapp, GET (HEAD if rate-limited):

```
swagger.json, swagger.yaml, swagger/v1/swagger.json, swagger/v2/swagger.json,
swagger-ui.html, swagger-ui/, swagger-resources, api-docs, api-docs.json,
api/swagger, api/swagger.json, api/swagger-ui.html, api/v1/swagger.json,
api/v2/swagger.json, api/v3/api-docs, v2/api-docs, v3/api-docs, openapi.json,
openapi.yaml, openapi/v1, openapi/v3, docs, redoc, rapidoc, api/docs,
api/documentation, .well-known/openapi
```

Reachable spec without auth → **HIGH** `LEAKY_API_SPEC` (full endpoint enumeration, often undocumented internal APIs). Behind auth but open to any authenticated user → MEDIUM.

### 16.2 GraphQL discovery — 13 paths

```
graphql, graphiql, api/graphql, v1/graphql, v2/graphql, query, api/query,
gql, altair, playground, subscriptions, graphql/console, api/v1/graphql
```

Introspection POST body:

```json
{"operationName":"IntrospectionQuery","query":"query IntrospectionQuery { __schema { types { name kind fields { name type { name kind } } } queryType { name } mutationType { name } subscriptionType { name } } }"}
```

- Introspection returns schema without auth → **HIGH** `OPEN_GRAPHQL_API`.
- Field suggestions ("did you mean") → MEDIUM: partial schema is re-derivable even with introspection off.
- Batched queries (`[...]` body) accepted → MEDIUM: rate-limit / mixed-batch auth bypass surface.
- HTML containing `graphiql`, `playground`, `apollo studio`, `altair` → GraphiQL UI exposed on prod.

### 16.3 High-risk ports — 44 services

Start from Shodan InternetDB (free, 1 req/sec). Emit a finding per open port with the severity and attacker value in the detail table. CRITICAL: 445 SMB, 2375 Docker API unencrypted, 3389 RDP, 6379 Redis, 9200 Elasticsearch, 27017 MongoDB. If InternetDB returns `vulns[]`, escalate one tier and include the CVE list. Full table: `probes-ports-and-fingerprints.md`.

### 16.4 Missing security headers — 6 findings

Audit every alive webapp; each missing header is one finding.

| Header | Default | Sensitive path |
|---|---|---|
| `Strict-Transport-Security` | MEDIUM | **HIGH** (`/login`, `/signin`, `/sso`, `/admin`, `/auth`) |
| `Content-Security-Policy` | MEDIUM | MEDIUM |
| `X-Frame-Options` | LOW | LOW (CSP `frame-ancestors` is the modern replacement) |
| `X-Content-Type-Options` | LOW | LOW |
| `Referrer-Policy` | INFO | INFO |
| `Permissions-Policy` | INFO | INFO |

### 16.5 Always-on HTTP checks — 16 paths

Run on every alive webapp regardless of Nuclei; cheap, high signal.

| Path | Finding | Severity | Match |
|---|---|---|---|
| `/.git/config` | Exposed `.git` | **CRITICAL** | `[core]`, `[remote`, `repositoryformatversion` |
| `/.git/HEAD` | Exposed `.git/HEAD` | HIGH | `^ref:\s` |
| `/.env` | Exposed `.env` | **CRITICAL** | `^\s*[A-Z_][A-Z0-9_]*\s*=` multiline |
| `/server-status` | Apache status | MEDIUM | `Apache Server Status` |
| `/server-info` | Apache mod_info | MEDIUM | `Apache Server Information` |
| `/.DS_Store` | Exposed `.DS_Store` | LOW | bytes `\x00\x00\x00\x01Bud1` |
| `/phpinfo.php`, `/info.php` | phpinfo() leak | HIGH | `phpinfo()`, `PHP Version` |
| `/actuator/env` | Spring Boot env | **CRITICAL** | `"propertySources"`, `systemProperties`, `systemEnvironment` |
| `/actuator/heapdump` | Spring Boot heapdump | **CRITICAL** | HPROF magic / large binary |
| `/_cat/indices` | Elasticsearch open | HIGH | index list returned |
| `/console` (also probe `/script`) | Jenkins script console | HIGH | `Jenkins` / `Script Console` |
| `/manager/html` | Tomcat Manager | HIGH | `Tomcat Web Application Manager` |
| `/wp-admin/install.php` | Orphaned WP install | LOW | `WordPress Installation` |
| `/.well-known/security.txt` | Disclosure policy | INFO | parse contact + policy |

Also parse `/robots.txt` `Disallow:` paths — they seed the next-tier wordlist for that target.

### 16.6 SAML metadata — 5 paths

```
/saml/metadata
/FederationMetadata/2007-06/FederationMetadata.xml
/federationmetadata/2007-06/federationmetadata.xml
/simplesaml/saml2/idp/metadata.php
/auth/saml2/metadata
```

Reachable metadata reveals `EntityID`, signing certs (often pinned → cert-reuse pivot), `SingleSignOnService` URL, `NameIDFormat`. `MISCONFIG` LOW, MEDIUM if it leaks internal hostnames or non-public certs.

### 16.7 SSO subdomain prefixes — 8 prefixes

Probe against the root domain and every sibling brand domain: `auth`, `login`, `sso`, `idp`, `iam`, `identity`, `accounts`, `oauth` (as `{prefix}.{domain}`). Plus `/.well-known/openid-configuration` on every alive subdomain regardless of prefix.

### 16.8 Cloud bucket permutation arsenal

Prefixes: `""`, `backup-`, `assets-`, `static-`, `dev-`, `prod-`.
Suffixes: `""`, `-backup`, `-assets`, `-static`, `-media`, `-data`, `-uploads`, `-dev`, `-prod`, `-staging`, `-logs`, `-private`, `-public`, `-dump`, `-archive`.
Generic stems (47; filter out unless combined with a target-identifying token): `www mail email app apps web webmail ftp cdn static assets media img images videos download downloads upload uploads data files docs support help kb blog news dev test staging stg qa uat sandbox preprod preview vpn mx smtp imap pop dns ns ns1 ns2 mx1 mx2`.

URL templates: S3 `https://{c}.s3.amazonaws.com/`, `https://{c}.s3-{region}.amazonaws.com/` (try us-east-1, us-west-2, eu-west-1, ap-southeast-1 first), `https://s3.{region}.amazonaws.com/{c}/`; GCS `https://{c}.storage.googleapis.com/`, `https://storage.googleapis.com/{c}/`; Azure `https://{c}.blob.core.windows.net/`.

HEAD first: 200/301 exists, 403 exists private, 404 skip. GET root returning an object listing → **CRITICAL** `PUBLIC_CLOUD_BUCKET`; direct object reads without listing → **HIGH** `PUBLIC_CLOUD_BUCKET_OBJECT_READ`.

### 16.9 JS guess-paths for endpoint discovery

In addition to scraped `<script src=...>`:

```
/main.js /app.js /bundle.js /runtime.js /index.js /vendor.js
/_next/static/_buildManifest.js /_next/static/_ssgManifest.js
/static/js/main.js /static/js/bundle.js /assets/index.js
/static/js/main.<hash>.js   (hash discovery via 404 patterns)
```

For every JS found, try `<jsfile>.map` — sourcemap leak is HIGH `INFO_DISCLOSURE`.

### 16.10 Endpoint extraction regex tiers

Run in order on every JS body and `sourcesContent[]` blob.

Tier 1, generic quoted paths (high recall, allowlist downstream):
```regex
['"`](/[A-Za-z0-9_\-./{}\[\]?=&%:]+)['"`]
```
Tier 2, API-ish bias on tier 1:
```regex
['"`](/(?:api|graphql|gql|v\d+|swagger|openapi|rest|services|internal|admin|auth|oauth|user|users|account|accounts|search|export|upload|file|files|download|webhook|hooks|callback|admin)/[A-Za-z0-9_\-./{}\[\]?=&%:]+)['"`]
```
Tier 3, fully-qualified URLs:
```regex
\bhttps?://[A-Za-z0-9.\-]+\.[A-Za-z]{2,}(?::\d+)?[/A-Za-z0-9_\-./{}\[\]?=&%:#]*
```

Dedup on `(method, normalized-path-template)`, template replacing `/123/` with `/{id}/`.

### 16.11 Internal-host leakage regexes

Run on JS bodies, sourcesContent, APK strings, manifests. Each match → MEDIUM `INFO_DISCLOSURE`; many matches sharing one internal subdomain seed a future internal phase.

```regex
\b(?:10\.(?:\d{1,3}\.){2}\d{1,3}|172\.(?:1[6-9]|2\d|3[01])\.(?:\d{1,3})\.(?:\d{1,3})|192\.168\.(?:\d{1,3})\.(?:\d{1,3})|127\.(?:\d{1,3}\.){2}\d{1,3})\b
\b[A-Za-z0-9][A-Za-z0-9\-]{0,62}\.(?:internal|corp|lan|intranet|local|prod|staging|dev|qa|test)\b
\b[A-Za-z0-9\-]+\.[A-Za-z0-9\-]+\.svc(?:\.cluster\.local)?\b
```

(RFC1918, internal DNS suffixes, Kubernetes service DNS, in that order.)

### 16.12 Subdomain-takeover provider fingerprints — 27 providers

Watch CNAME targets against their "available for claim" signature, e.g. `*.github.io` → `There isn't a GitHub Pages site here.`, `*.herokuapp.com` → `No such app`, `*.s3*.amazonaws.com` → `NoSuchBucket`, `shops.myshopify.com` → `Sorry, this shop is currently unavailable.` Full 27-provider table in `probes-ports-and-fingerprints.md`; for exact signatures and edge cases run SubdomainX or Subzy/Subjack against a freshly fetched fingerprint database.

### 16.13 Copy-paste probes (curl one-liners)

Runnable curl for §16.5–§16.8 and §16.2, httpx bulk triage, and evidence saving with sha256, in `probes-curl-recipes.md`. Defaults there: `-sk -m 10`, body to `/tmp/r`, `-w '%{http_code}\n'`, `-A "Mozilla/5.0"` (change per persona). Read-only secret validators are in `secret-validators.md` (§23), not duplicated here.

### 16.14 Email security analysis (SPF/DMARC/DKIM/BIMI/MTA-STS/DNSSEC)

Spoof feasibility plus SaaS-tenant inference from email DNS. Severity triggers: SPF ending `?all`/no `all` or ≥10 mechanisms (lookup limit, eval fails) → spoofs may pass; `-all` strict, `~all` spam-folder. DMARC `p=none` → MEDIUM, `p=quarantine pct<100` → LOW, `p=reject` with strict alignment → no finding. DKIM RSA-1024 → MEDIUM. Missing MTA-STS/DNSSEC/BIMI → LOW. SPF `include:`, MX patterns, and DMARC `rua=`/`ruf=` each name the SaaS tenant or reporting vendor — capture both, they are leak surfaces. Full parsing checklists, DKIM selector list, MX→IdP and DMARC-vendor tables, and the PowerShell parallel (PS 5.1 `Resolve-DnsName` rejects `-Type CAA`; use PS 7+ or `nslookup -type=CAA`) in `probes-email-dns-origin.md`.

### 16.15 Origin discovery / CDN bypass

Behind Cloudflare/Akamai/Fastly/CloudFront, an IP outside CDN ranges serving the same site is the origin. Methods, in order: DNS history (SecurityTrails, Validin, RiskIQ) filtered against current CDN ranges; certificate SAN pivot (Censys, crt.sh); favicon mmh3 hash and JARM hash searched on Shodan; auxiliary subdomains that skip the CDN (`mail`, `direct`, `origin`, `dev`, `legacy`, …); email-bounce `Received:` headers; CDN 5xx error pages. Validate a candidate with a Host-header probe and diff against the live site; small/no diff confirms origin (detectability low). CDN ranges/ASNs and all recipes in `probes-email-dns-origin.md`.

### 16.16 Vendor product fingerprints

Edge appliances fingerprinted by path, most with KEV-listed CVEs: Citrix NetScaler (`/vpn/index.html`), F5 BIG-IP (`/tmui/login.jsp`), Cisco ASA (`/+CSCOE+/`), Pulse/Ivanti (`/dana-na/`), FortiGate (`/remote/login`), Palo Alto GlobalProtect (`/global-protect/`), VMware Horizon/vCenter/ESXi, Exchange OWA (`/owa/`, `/ecp/`), WatchGuard, SonicWall, Sophos, Check Point, Zoho ManageEngine, Confluence, Jira, GitLab, Telerik, ConnectWise ScreenConnect, SolarWinds Orion, Kaseya VSA, IIS, Cisco Smart Install (port 4786). Version usually shows in HTML/banner. Full paths, CVEs, and the Nuclei auto-fingerprint commands in `probes-ports-and-fingerprints.md`.

### 16.17 Cloud-native service fingerprints

Platform from URL pattern: Lambda Function URL `*.lambda-url.<region>.on.aws`, App Runner, API Gateway `*.execute-api.*.amazonaws.com`, CloudFront, ALB/ELB, Amplify, Cloud Run `*.run.app`, Cloud Functions, App Engine, Azure Functions/App Service, Container Apps, Static Web Apps, Vercel, Netlify, Cloudflare Workers/Pages, Heroku, Render, Fly.io, Railway, DigitalOcean App Platform. For each: confirm public vs auth-required, check CORS, and for Lambda URLs/Cloud Run/Cloud Functions check IAM enforcement (anonymous invocation = HIGH). Static+functions hybrids expose `/api/*`; enumerate via JS extraction (§16.10). Full table in `probes-ports-and-fingerprints.md`.

### 16.18 Container & Kubernetes exposure

CRITICAL if exposed: Docker API 2375, kubelet 10250, etcd 2379. HIGH: Docker TLS 2376, K8s API 6443/8443 with anonymous non-403, Dashboard, Helm Tiller 44134 (cluster-admin). Also probe kube-proxy 10256, controller-manager 10257, scheduler 10259, cAdvisor 4194. Check public registries (Docker Hub, Quay, GHCR, ECR Public, ACR, GCR) for target images; per image: pull, `docker save`, extract layers, scan with the secret catalog (§17), inspect `docker history` for build-arg/COPY secrets. Full probe table in `probes-ports-and-fingerprints.md`.

### 16.19 CI/CD platform exposure

Jenkins `/script` is Groovy RCE if unauthenticated; also GitLab, TeamCity (CVE-2024-27198 KEV), Bamboo, Drone, Travis, Argo CD (check anonymous auth), Tekton, Spinnaker, Buildkite, plus workflow/config files in public repos. In GitHub Actions workflows flag: secrets echoed to logs, secrets in env passed to scripts that may echo them, and `pull_request_target` checking out fork code with secrets in env. Full probes and anti-patterns in `probes-ports-and-fingerprints.md`.

### 16.20 Documentation / wiki leak paths

Public-share features leak whole workspaces: Notion, Confluence Cloud anonymous spaces and Service Desk, Trello, Asana, ReadTheDocs, GitBook, `docs.<target>`, Slab, Coda, Miro, Lucidchart, Figma, GitHub Wiki, Linear, self-hosted Confluence/Wiki anonymous read, Monday, Wrike. Discover with `site:<platform> "{target}"` dorks. Full patterns and dork list in `probes-ports-and-fingerprints.md`.

### 16.21 WHOIS / RDAP / historical

Extract registrant, registrar (account pivot), created/updated/expiry pattern (bulk registration = same registrant), nameservers (reuse pivot), status flags, abuse contact for disclosure (§30). RDAP via `https://rdap.org/domain/{D}`. Pre-GDPR historical WHOIS often has unredacted contacts (DomainTools, WhoisXML, SecurityTrails, viewdns.info, whoisology); reverse-WHOIS by registrant email finds subsidiary/brand/employee-project domains. Recipes in `probes-email-dns-origin.md`.

### 16.22 DNS record catalog (TXT tokens, MX→IdP)

Dump A, AAAA, MX, TXT, NS, SOA, CAA, SRV, CNAME, PTR for every target domain. Each TXT verification token names a SaaS tenancy — a separate attack surface with its own credentials, MFA, and data (39 tokens catalogued, from `google-site-verification=` and `MS=ms<digits>` to `zscaler-verification-…` and `cloudflare-verify=`). `autodiscover.<domain>` resolving into Microsoft ranges (`40.96.0.0/13`, `52.96.0.0/14`, `13.107.0.0/16`) definitively proves M365 Exchange Online even when MX is wrapped by Mimecast/Proofpoint/Barracuda; cross-reference `getuserrealm.srf` (§22.1) for the tenant GUID. Missing CAA → LOW. SOA serial `YYYYMMDDNN` dates the last zone edit. Full catalog in `probes-email-dns-origin.md`.

### 16.23 Wayback CDX deep usage

Query `https://web.archive.org/cdx/search/cdx?url={D}/*&output=json&fl=timestamp,original&limit=10000`, filtered by date range, `mimetype`, `statuscode:200`, `urlkey`, and `collapse=urlkey|digest`. Fetch archived JS and run the secret catalog (§17) — old bundles often keep hard-coded keys later removed. Legacy pivot: brochure-ware sites with zero archived JS were server-rendered, so sweep `*.asp`, `*.php`, `*.aspx`, `*.jsp`, `*.cgi`, `*.cfm`, then config extensions `json xml yml yaml ini conf`, then a broad `/*` sweep. Legacy URLs reveal forgotten admin panels, user-enum endpoints, old auth flows, SQLi-prone parameters; cross-reference current DNS, since paths sometimes survive on a renamed host after the original NXDOMAINs. All recipes in `probes-email-dns-origin.md`.

### 16.24 Common-prefix subdomain sweep (active, low-detectability)

Passive CT enumeration (crt.sh / VirusTotal / Subfinder) misses 20–40% of high-value subdomains: wildcard certs hide FQDNs, some hosts never had public certs, recent hosts lag CT mirrors. Always pair passive with this active prefix probe — one A query per host, no port scan or HTTP, so detectability is low. Prefixes, roughly by hit-rate:

```
www mail webmail smtp imap pop owa autodiscover ftp sftp vpn sslvpn gateway
gp globalprotect citrix fortinet anyconnect api app apps mobile m portal
login sso idp iam identity accounts oauth auth adfs admin manage console
dashboard cp cpanel intranet internal hr payroll finance sap erp crm
helpdesk servicedesk support help kb status monitoring grafana kibana
prometheus docs wiki confluence jira bitbucket gitlab jenkins sonar nexus
git svn repo code dev test staging stg qa uat sandbox preprod preview demo
careers jobs vacancies recruit eapps shop store ecommerce checkout payments
pay billing old legacy archive backup beta v1 v2 classic cdn static assets
media img files downloads public ns ns1 ns2 dns mx mx1 mx2 zoom teams slack
lync sip voice meet eproc tender tenders suppliers vendor vendors
procurement purchase
```

Per hit: IP block → ASN lookup (§28.1) for owned vs hosted; `vpn/gateway/gp/globalprotect/citrix` → vendor fingerprint (§16.16) under separate scope; `api/app` → §16.1–16.10 probes; `staging/dev/uat` → §16.5 checks (weaker auth, debug endpoints); `intranet/eapps/eproc` → public-intranet finding, often MEDIUM (§40). Smoke-test validation: this sweep found `vpn. api. intranet. staging. support. eapps. eproc. autodiscover.` that crt.sh missed or 502'd on — passive and active are complementary, not alternatives. PowerShell/bash/puredns recipes in `probes-curl-recipes.md`.

## Detail Files

- `references/probes-ports-and-fingerprints.md` — full §16.3 port table (44 services), §16.12 takeover fingerprints (27 providers), §16.16 vendor and §16.17 cloud-native fingerprints, §16.18 container/Kubernetes and registry probes, §16.19 CI/CD exposure, §16.20 doc/wiki leak patterns and dorks. Open with `muse.read` when triaging ports, a dangling CNAME, an appliance or platform URL, or container/CI-CD/doc exposure.
- `references/probes-curl-recipes.md` — runnable §16.13 curl one-liners (always-on checks, SSO, SAML, buckets, GraphQL introspection), httpx bulk triage, evidence saving, and §16.24 sweep recipes. Open with `muse.read` when an exact command is needed.
- `references/probes-email-dns-origin.md` — full §16.14 email-security audit with PowerShell parallel, §16.15 origin/CDN-bypass recipes, §16.21 WHOIS/RDAP, §16.22 TXT-token catalog and autodiscover confirmation, §16.23 Wayback CDX. Open with `muse.read` for email/DNS audits, origin hunting, tenant inference, or archive work.
- `references/secret-validators.md` — §23 read-only validators for leaked keys. Open with `muse.read` before validating any found secret.
