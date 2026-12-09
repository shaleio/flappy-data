# Security — Flappy Data (`flappy-data`)

This file records the module's security posture as built: what it is allowed to do, who may use it,
where data can go, the choices we made and why, and what to check and configure yourself. It is for
your own due diligence; where the code does not settle a point it says **not determined**. It
describes Flappy Data 1.7.0 (see section 14).

## 1. What it is, and its trust boundaries

Flappy Data is a sample module: a small browser game in one self-contained HTML file, shown in a
`raw_html` tile, to demonstrate that an interactive app can run inside StrataBI with no backend. Its
`module_type` is `multi_page_app` with one page holding two tiles: a Markdown explanation and the
`raw_html` game. It has no Lambda function, no queries, no data and no infrastructure of its own.

Trust boundaries:

- **Who uses it.** People who open **Apps, Flappy Data** in StrataBI (or the sample dashboard
  `extensibility-playground.json`). Core renders the page and the game's frame.
- **What it calls.** Nothing. The game's HTML, CSS, JavaScript and logo (a `data:` URI) are inline;
  the code makes no network request and uses no browser storage, cookies or messaging to the page
  around it.
- **Install time.** The OpenTofu in `stratahq-module/tofu/` writes `module.json` under the module
  prefix in the StrataBI system bucket and one row in the module registry table. Nothing else.

| Part | Where |
|---|---|
| The game | `flappy-data.html`; the same HTML is inline in `stratahq-module/module.json` |
| Installable module | `stratahq-module/` (`stratabi-module.json`, `module.json`, `llm_context.txt`, `tofu/`) |
| Direct registration script | `enterprise/register-enterprise-app.sh` with `enterprise/flappy-data.module.json` |
| Sample dashboard | `extensibility-playground.json` |

## 2. Identities and permissions

The module creates no IAM roles, functions or resource policies. Its OpenTofu needs permission to
put one S3 object and one DynamoDB item. The install manifest (`stratahq-module/stratabi-module.json`)
lists services only, `s3` and `dynamodb`, without actions or resources. In this simple form StrataCI applies no session policy: the deploy runs with StrataCI's deploy role's full permissions (StrataCTL's SECURITY.md, section 2), one reason design choice (a) treats that role as administrator-equivalent. The `enterprise/` script runs with the AWS credentials of whoever runs it and
makes the same two writes with the AWS CLI.

## 3. Authentication and authorization

People reach the game only through StrataBI, after core's sign-in. With core RBAC on (Enterprise),
module and page access decide who sees the app. Core also applies its Raw HTML rule: the game is
inline HTML in the module's page, not output of a module's Lambda (which core exempts), so with RBAC
on it renders only for people whose role has the **Raw HTML** permission; others see a "Restricted"
placeholder. The module has no authentication, roles or administrator actions of its own.

## 4. Data: what it handles, where it stays, where it can go

The module reads, stores and returns no data. The game keeps its score in memory for the session
only. At install, `module.json` (which holds the game's HTML) is stored in the system bucket and a
copy is stored in the registry row. Nothing leaves the account or the browser because of this module.

## 5. Secrets

None. The module uses no credentials, keys or tokens and stores none.

## 6. Input handling and validation

The only input is the player's keyboard, pointer and touch events inside the game's frame. The game
takes no dashboard inputs, query parameters, files or messages. The sample dashboard and the module's
page omit the `raw_html` block's `sandbox` key, so core applies its default sandbox (README).

## 7. Frames and content security

The game runs in the frame core creates for a `raw_html` block: an `iframe` whose document is the
inline HTML (`srcdoc`). Core's default sandbox for these frames is `allow-scripts allow-popups`,
without `allow-same-origin`, so the game's script runs in an opaque origin and cannot read the
StrataBI page's cookies, storage or same-origin APIs. An operator setting in core
(`STRATABI_RAW_HTML_TRUSTED`) can lift that sandbox for every `raw_html` frame; this module does not
need it. The frame's content-security policy is set by core, not by this module; see core's security
documentation for the version you run. The game itself contains no `fetch`, `XMLHttpRequest`,
WebSocket, storage, cookie or `postMessage` calls.

## 8. Dependencies and supply chain

- **Run time.** None: plain HTML, CSS and JavaScript in one file, no libraries, no frameworks, no
  external assets.
- **OpenTofu.** Provider constraints are in `stratahq-module/tofu/main.tf` (`hashicorp/aws`,
  `hashicorp/time`); no provider lock file is committed.
- **Build and publishing.** `.github/workflows/publish.yml` runs on a pushed `v*` tag (or a manual
  run): it checks out Shaleio's publishing scripts, takes AWS credentials for a publish role through
  GitHub's OIDC (no stored AWS keys), sets the bundle's version from the tag, and publishes
  `stratahq-module/` to StrataHQ. The workflow references GitHub Actions by major-version tag and
  installs `boto3` without a pin. Bundles are signed, and the StrataCI runner verifies the signature
  offline against Shaleio's signing key before OpenTofu runs. The `enterprise/` script and the sample
  dashboard bypass that pipeline.
- **Scanning.** Shaleio scans each release's dependency sets against public advisory databases
  (OSV.dev) before publishing; this module has none beyond the OpenTofu providers. Customers can
  request scanner reports or an SBOM for a release at the contact address in section 13. We recommend
  your own review of the HTML and your SCA tool on the bundle.

## 9. Logging and audit

The module writes no logs and keeps no audit records. Its install writes are recorded by CloudTrail
(DynamoDB `PutItem` and S3 `PutObject` are data events, recorded only if you enable them) and by
StrataCI's job log when installed through StrataCI.

## 10. Cost and abuse controls

The module runs no compute in AWS. The game pauses when its frame is not visible (a
`visibilitychange` listener and an `IntersectionObserver`), so it does not use the viewer's CPU in a
hidden tab. Nothing else needs bounding.

## 11. Design choices and why

- **Installed through StrataCI or your own CI/CD.** StrataCI is a template, meant to be replaced. Its
  deploy role is broad by design and should be treated as administrator-equivalent in the account.
  Restrict who may start the runner, and use your own pipeline when your controls call for it.
- **A sample, kept inspectable.** The repository is published under the MIT licence as an open
  sample: nothing is obfuscated, so the whole module can be read top to bottom (README).
- **Default sandbox, no added schema fields.** The tile omits `sandbox`, so it passes the dashboard
  schema and gets core's default sandbox; the module does not weaken it (README).
- **UI only.** No Lambda, no container and no new infrastructure: the install writes only
  `module.json` and a registry row (`stratahq-module/README.md`).
- **Does not report status to core.** The module has no functions, so core's module status reporting
  does not apply.

## 12. Customer hardening checklist

- [ ] Keep sample and demo modules, including this one, out of production accounts.
- [ ] If you install it, read `flappy-data.html` (or the HTML in `module.json`) first and confirm it matches what you reviewed.
- [ ] With RBAC on, grant the module and its page only to the roles that should see it.
- [ ] Keep core's Raw HTML permission narrow; do not grant it broadly just to show this sample.
- [ ] Keep `STRATABI_RAW_HTML_TRUSTED` off in core.
- [ ] Prefer the signed `stratahq-module/` bundle over the `enterprise/` script, so the install goes through your approved pipeline.
- [ ] Remove the module (`stratactl uninstall flappy-data`) when the demonstration is over.
- [ ] Restrict who may start the StrataCI runner, or install through your own pipeline.

## 13. Reporting a vulnerability

Email **info@shaleio.com** with details and steps to reproduce. Please do not open a public issue for
a security report. We aim to acknowledge within a few business days. There is no paid bug-bounty
program. Shaleio also provides security assessments of the StrataBI runtime and of modules on
request, and a customer summary of our security findings register, scanner reports or an SBOM for a
specific release, at the same address.

## 14. Version and date

This file describes Flappy Data 1.7.0 (from `stratahq-module/stratabi-module.json` and
`stratahq-module/module.json`), the `main` branch at commit `4d047b6`, as of 2026-12-09. Check the
version you install against this one; a later version updates this file. The publish workflow sets
the bundle's version from the release tag. The `enterprise/` manifest and script register version
1.0.0. The manifests do not state a required StrataBI core version.
