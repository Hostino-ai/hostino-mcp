# Hostino MCP tools

**97 tools** are live on `https://mcp.hostino.ai/mcp`. This list is generated from the server's own `tools/list`.

- **read**: changes nothing.
- **write**: changes something you asked for.
- **destructive**: can remove, overwrite or spend; your AI tool should confirm it with you first.

Purchases and payments always need your own confirmation, either a phrase you type that contains the exact amount, or approval on a Hostino page. They are never automatic.

To load only some areas, add them to the URL, e.g. `https://mcp.hostino.ai/mcp/dns,ssl` (the `account` area is always included).

## Account & services

Area: `account`

| Tool | Type | What it does |
|---|---|---|
| `list_services` | read | List your own Hostino services (hosting, WordPress, Node.js, etc.) with status, billing cycle, next due date (renewal date) and days until due. Read-only. Dates are YYYY-MM-DD; negative days_until_due means overdue. |
| `list_domains` | read | List your own Hostino domains with status, registration date, expiry date, days until expiry, next due date, auto-renew and type (ir/international). Pass `domain` to check a single domain. Read-only. Negative days_until_expiry means expired. |
| `get_service` | read | Details of one of the user's services: product, domain, status, whether Node.js apps can be deployed on it (node_capable), whether a direct cPanel login is available, and the apps deployed on it. Read-only. |

## Invoices & credit

Area: `billing`

| Tool | Type | What it does |
|---|---|---|
| `list_invoices` | read | List your own Hostino invoices with number, status, issue date, due date, paid date, amounts and remaining balance. Amounts are in the account currency (IRR, Iranian Rial) with *_toman equivalents (1 Toman = 10 Rial). Pass `invoice_id` to get one invoice with its line items. Read-only: this tool never pays or charges anything. |
| `get_credit_balance` | read | Get the current credit (wallet) balance of your Hostino account, in the account currency (IRR, Iranian Rial) plus the Toman equivalent. Read-only. |
| `prepare_invoice_payment` | write | For one of the user's UNPAID invoices (e.g. a service or domain renewal from list_invoices): returns the exact amount and, if the account credit covers it, a confirmation phrase. Show the invoice and amount, ask the user to TYPE the phrase themselves, then call pay_invoice_with_credit. If credit is short, the response gives payment_url to pay in the… |
| `pay_invoice_with_credit` | **destructive** | Pay an unpaid invoice from the account credit after the user TYPED the phrase from prepare_invoice_payment. Pass exactly what they typed — never write, complete or guess it. This takes money from the account credit; if the amount changed, a new phrase is returned and you must ask again. |

## Plans & orders

Area: `orders`

| Tool | Type | What it does |
|---|---|---|
| `list_plans` | read | List Hostino hosting plans that can be bought, with category, what each is good for, location (IR = Iran, EU = Europe), whether a domain is required, and the price for every billing cycle (IRR plus *_toman; 1 Toman = 10 Rial; VAT is added on the invoice). Use it to recommend a plan for the user's project. Read-only. |
| `check_subdomain` | read | Check whether a free subdomain <name>.hostino.cloud is available for a new hosting service (instead of buying a domain). Its DNS is set up automatically once the service is active. Read-only. |
| `prepare_order` | read | Compute the exact pre-invoice for one plan: price, setup fee, estimated VAT, estimated total, and whether the account credit covers it. No side effects: nothing is ordered or charged. Show this to the user before calling request_order. |
| `request_order` | write | Create a purchase REQUEST for one plan. This does NOT buy anything. Two ways for the account owner to approve it (the request expires in about 15 minutes): (1) approval_url — the owner opens it in their browser and approves on auth.hostino.ai; (2) if the response has confirm_in_chat — show the user the plan, cycle, domain and estimated total and ask them… |
| `confirm_order` | write | Approve a purchase request IN THE CHAT, after the account owner typed the confirmation phrase from request_order (confirm_in_chat.phrase). Pass exactly the text the user typed — never write, complete or guess it yourself; if the user did not type it, do not call this. Creates the order and an UNPAID invoice (no money is taken). The response gives the… |
| `pay_with_credit` | **destructive** | Pay a purchase invoice from the account credit, after the account owner typed the second phrase (pay_with_credit_in_chat.phrase) that names the EXACT invoice amount. Tell the user that amount first and ask whether to pay it from credit. Pass exactly what they typed — never write, complete or guess it yourself. This takes money from the account credit. If… |
| `get_order_status` | read | Status of a purchase request: pending_approval (waiting for the owner to approve at approval_url), processing, awaiting_payment (invoice issued; pay at payment_url), completed, rejected, expired or failed — plus the invoice and, once provisioned, the service details. Read-only. |

## AI Deploy (Node.js / Next.js)

Area: `deploy`

| Tool | Type | What it does |
|---|---|---|
| `list_deploy_targets` | read | List the user's own active services that can run a Node.js / Next.js app: Node.js hosting (cPanel, target "cpanel": the app runs inside the customer's own hosting account, Node 18/20/22) and One-Click services (target "oneclick"). Shows the apps already deployed on each and their URLs. If there is none, the response explains what to buy. Read-only. |
| `create_deployment` | write | Start deploying the current Node.js or Next.js project to one of the user's services (from list_deploy_targets). Returns a single-use upload URL and the exact shell command to run FROM THE PROJECT ROOT (packs the source without node_modules/.next/.git/.env* and uploads it, max 50 MB). Hostino installs dependencies, builds (npm run build if present),… |
| `list_apps` | read | List the user's deployed apps with target, domain/path, URL, Node version, live deployment and environment variable names (values are never shown). Read-only. |
| `create_app_database` | write | Create a MySQL database and user for a deployed app on the user's hosting (once per app). The credentials are stored as the app's encrypted environment variables DATABASE_URL, DB_HOST, DB_PORT, DB_NAME, DB_USER and DB_PASSWORD, and the app is restarted. The password is never returned. Use mysql2 / Prisma / Drizzle with process.env.DATABASE_URL in the code. |
| `restart_app` | **destructive** | Restart the running process of a deployed app (e.g. after it hung). The site is briefly slower on the first request after restart. |
| `get_deployment_status` | read | Status of a deployment: awaiting_upload, queued, uploading, extracting, building, activating/starting, live (with url), failed (with error and error_detail), replaced. When live, verify by fetching the URL and checking for real page content (a 200 alone can be a placeholder). On failure read get_deployment_logs and explain the cause to the user. Read-only. |
| `get_deployment_logs` | read | Tail of the build log (npm install / build output) and runtime log of a deployment, to diagnose failures. Read-only. |
| `set_app_env` | write | Set or remove environment variables of a deployed app (encrypted at rest; values are never returned). The running release is restarted with the new values without downtime. Reserved names like PORT, NODE_ENV, PATH cannot be set. NEXT_PUBLIC_* values are baked in at build time, so redeploy after changing them. |
| `rollback_deployment` | write | Switch an app back to an earlier successful deployment (already built, so it is fast). The current version keeps serving until the earlier one is healthy. |

## Hosting

Area: `hosting`

| Tool | Type | What it does |
|---|---|---|
| `site_health` | read | For one of the user's hosting services: HTTP status from Iran and Germany, ping, open service ports (FTP, SMTP, IMAP…), mail DNS (MX, SPF, DKIM) and the latest backup date. Use to answer "is my site down?". Read-only. |
| `open_cpanel` | write | Create a short-lived, single-use link that logs the account owner straight into cPanel for one of their hosting services (same as the panel's "login to cPanel" button). Only call this when the user asks to open cPanel. Show the link to the user to open in their own browser; never open, fetch or repeat it elsewhere. |

## Domains

Area: `domains`

| Tool | Type | What it does |
|---|---|---|
| `domain_check` | read | Is a domain free to register, and what does it cost (toman) to register, renew and transfer — for 1 year and per number of years. Works for international TLDs and .ir. Read-only. |
| `domain_info` | read | Current nameservers, transfer-lock state and status of one of the user's own domains (international via Webnic, .ir via IRNIC). Read-only. |
| `domain_renew` | write | For one of the user's own domains: the renewal price for 1–10 years and a confirmation phrase. Nothing happens yet. The registrar renews immediately once confirmed (an invoice is issued to pay), so show the domain, years and estimated total and ask the user to TYPE the phrase themselves, then call domain_renew_confirm. |
| `domain_renew_confirm` | **destructive** | Renew the domain after the user TYPED the phrase from domain_renew. Pass exactly what they typed — never write, complete or guess it. Renews at the registrar and issues an unpaid invoice; then offer prepare_invoice_payment or paying in the panel. |
| `domain_set_lock` | write | Turn the registrar transfer lock on (locked=true, recommended) or off (needed only right before moving the domain to another registrar) for one of the user's own international domains. Not applicable to .ir. Confirm with the user before unlocking. |
| `domain_set_nameservers` | **destructive** | Set the nameservers of one of the user's own domains (2–4 hostnames). This moves the whole DNS of the domain — a wrong value can take the website and email offline. For Hostino free DNS use the nameservers from dns_zone_status. Show the old and new values and get the user's confirmation first. If the registrar refuses (e.g. the domain is locked for this… |

## DNS

Area: `dns`

| Tool | Type | What it does |
|---|---|---|
| `dns_add_zone` | write | Add one of the user's domains to Hostino's free DNS. The zone stays pending until the domain's nameservers are changed to the ones returned by dns_zone_status; then it becomes active. |
| `dns_apply_template` | **destructive** | Set up common records in one go: "google-workspace", "zoho-mail", "microsoft-365" (email MX + SPF, merged into an existing SPF), "github-pages" (needs github_user), "vercel", "netlify" (needs netlify_site), "dmarc" (needs report_email). Without apply it only PREVIEWS the changes (records replaced are listed under "from") — show them to the user, then… |
| `dns_check_propagation` | read | For one record of the user's zone: what Hostino's two name servers (Iran, Germany) and Cloudflare / Google / Quad9 answer right now, compared with the zone, plus the domain's current nameservers. Answers "my change doesn't show yet / does the domain point to Hostino?". Read-only. |
| `dns_create_snapshot` | write | Save a snapshot of the zone now (e.g. before a series of changes). Returns the existing latest snapshot when nothing changed since. |
| `dns_delete_record` | **destructive** | Delete all records of one type and name in a zone (e.g. the A records of "www"). This can take a website or email offline — confirm with the user first. A snapshot is taken first (snapshot_id in the result; undo with dns_restore_snapshot). |
| `dns_delete_zone` | **destructive** | Remove one of the user's zones from Hostino free DNS. Its website and email stop resolving unless the nameservers were moved elsewhere first — confirm with the user, then pass confirm_domain equal to the domain. A snapshot is kept 30 days (re-add with dns_add_zone, then dns_restore_snapshot). |
| `dns_export_zone` | read | All records of one of the user's zones as a BIND zone file — for a backup or moving to another DNS provider. Read-only. |
| `dns_list_records` | read | List all DNS records of one of the user's zones (type, name, values, TTL). Read-only. |
| `dns_list_snapshots` | read | Snapshots of a DNS zone, newest first. One is taken automatically before every change made with dns_set_record / dns_delete_record (kept 30 days, last 20). Use with dns_snapshot_diff and dns_restore_snapshot to undo a change. Read-only. |
| `dns_list_zones` | read | List the DNS zones the user can manage: free Hostino DNS zones (with status: pending until the domain's nameservers point to Hostino, then active) and the DNS of their hosting/email service domains. Read-only. |
| `dns_restore_snapshot` | **destructive** | Make the zone match a snapshot again (undo DNS changes). A safety snapshot of the current state is taken first, so a restore can itself be undone. SOA and the domain's own NS records are never changed. Show dns_snapshot_diff to the user and get their confirmation before calling. |
| `dns_set_record` | write | Add a DNS record, or replace a record set. Pass `content` to ADD one value (A/AAAA/MX/TXT/NS/CAA values are merged with existing ones of the same name), or `contents` (all values) to REPLACE the whole record set. `name` is relative to the zone ("@" or "" = the domain itself, "www", "api"…). MX takes "10 mail.example.com". A snapshot of the zone is taken… |
| `dns_snapshot_diff` | read | What restoring a snapshot would change: record sets that would be replaced (with their current values) and record sets that would be deleted because they were added after the snapshot. Show this to the user before dns_restore_snapshot. Read-only. |
| `dns_zone_status` | read | Status of a free DNS zone and the nameservers the domain must use; re-checks whether the nameservers already point to Hostino. Read-only. |

## SSL

Area: `ssl`

| Tool | Type | What it does |
|---|---|---|
| `ssl_cancel_order` | **destructive** | Delete a pending or failed SSL order and its validation TXT records. Issued certificates cannot be deleted. |
| `ssl_certificate_status` | read | Status of one SSL certificate order (pending / validating / issued / failed) with details. Read-only. |
| `ssl_check_site` | read | Connect to any public site and report its live certificate: valid or not, issuer, names it covers, expiry date and days left, TLS version, chain, and problems (expired, expiring within 15 days, name mismatch, not trusted). Use it before and after installing a certificate. Read-only. |
| `ssl_download_certificate` | read | The PEM of one of the user's issued certificates: "fullchain" (default, what most servers need), "cert" or "chain". The private key is never returned — it is downloaded from the panel. Read-only. |
| `ssl_issue_certificate` | write | Issue a free SSL certificate (Let's Encrypt) for up to a few of the user's domains, e.g. ["example.com","www.example.com"] or a wildcard "*.example.com". Validation is automatic through Hostino DNS, so the domain must use Hostino DNS (an active free DNS zone or a Hostino hosting domain). Then poll ssl_certificate_status. |
| `ssl_list_certificates` | read | List the user's free SSL certificates with domains, status and expiry. Read-only. |
| `ssl_renew_certificate` | write | Start a new free certificate for the same names as one of the user's issued certificates (use when it expires within ~30 days, or ssl_check_site reports a problem). Free; validation is automatic through Hostino DNS. Then follow ssl_certificate_status. |
| `ssl_verify_certificate` | write | Run the validation of a pending SSL certificate order again (after DNS changes have propagated). |

## WordPress

Area: `wordpress`

| Tool | Type | What it does |
|---|---|---|
| `wordpress_admins` | read | Administrator accounts of the site (login, email, registration date) — check for unknown admins after a security incident. Read-only. |
| `wordpress_backup_create` | write | Make a full backup (files + database) of the site now (async; poll wordpress_job_status kind "backup"). It replaces the previous latest backup. |
| `wordpress_backup_restore` | **destructive** | Overwrite the site's files and database with its latest backup (async). Everything changed since that backup is lost. Show wordpress_backup_status (date) to the user and get their explicit confirmation first. |
| `wordpress_backup_status` | read | Date and size of the latest backup of the site's files and database (made with wordpress_backup_create or from the panel). Read-only. |
| `wordpress_cache_flush` | write | Flush the object cache, expired transients and the LiteSpeed Cache / WP Super Cache page cache when those plugins are active. Safe; use after changes that do not show up. |
| `wordpress_install` | write | Install a fresh WordPress on the service's domain or one of its subdomains (optionally in a sub-folder). Persian (fa_IR) by default. Runs in the background: poll wordpress_install_status, then give the user wordpress_login_link. The admin password is random and never shown; the owner signs in with the login link. |
| `wordpress_install_plugin` | write | Install and activate a plugin from wordpress.org by its slug (e.g. "wordpress-seo", "litespeed-cache") on the chosen site (default: the account's main site). Confirm with the user first. |
| `wordpress_install_status` | read | Progress of a WordPress installation started with wordpress_install. Read-only. |
| `wordpress_job_status` | read | Progress of a job from wordpress_optimize (kind "optimize") or wordpress_backup_create / wordpress_backup_restore (kind "backup"). Without job_id: recent optimization jobs. Read-only. |
| `wordpress_list_sites` | read | List the WordPress sites on the user's own hosting services: URL, version, latest available version, whether it is outdated or unhealthy, and which one is the main site. Read-only. If there is none, the response suggests buying WordPress hosting. |
| `wordpress_login_link` | write | Create a one-time link that signs the account owner into wp-admin of their site. Only when the user asks to open wp-admin. Show the link to the user to open in their own browser; never open or share it. |
| `wordpress_maintenance` | write | mode "status" (read-only), "on" (visitors see a maintenance page, admins still work) or "off". |
| `wordpress_optimize` | write | Start Hostino's WordPress optimizer (async): types ALL (default) or any of PHP, DATABASE, JS, CSS, IMAGES. Suggest wordpress_backup_create first. Poll wordpress_job_status (kind optimize). |
| `wordpress_plugin_manage` | **destructive** | Change one installed plugin: state "active", "inactive" or "deleted" (deactivates then removes its files). Deactivating a plugin is the standard first step when a site breaks after an update. Confirm with the user before deleting. |
| `wordpress_plugins` | read | Installed plugins of a site: slug, name, active/inactive, version and available update. Read-only. |
| `wordpress_security_scan` | read | Compare WordPress core and plugin files with the official wordpress.org checksums and list files that were changed or added — a common sign of a hacked site. Premium/custom plugins may show up without being hacked. Read-only. |
| `wordpress_settings` | read | Title, tagline, search-engine visibility (allowed or discouraged = noindex), permalink structure, site/home URL, timezone, language and admin email. Read-only. |
| `wordpress_site_info` | read | Details of one WordPress site: WordPress, PHP and database versions, active theme, plugins and theme with updates available, page load time and 2FA status. Read-only. |
| `wordpress_theme_manage` | write | Install a theme from wordpress.org (install=true, optionally activate=true) or activate an installed one (install=false). Activating a theme changes how the whole site looks — confirm with the user. |
| `wordpress_themes` | read | Installed themes: slug, name, active/inactive, version and available update. Read-only. |
| `wordpress_update` | **destructive** | Update a site: target "core" (WordPress itself), "plugins" (all, or the given plugin slugs) or "theme" (the active theme). Confirm with the user first and suggest a backup for major updates. Works on any WordPress site of the account. |
| `wordpress_update_settings` | write | Change any of: title, tagline, search_engines ("allowed" or "discouraged" — discouraged hides the site from Google), timezone (e.g. "Asia/Tehran"), permalinks ("post_name" recommended for SEO, "day_and_name", "month_and_name", "category", "numeric"). Changing permalinks changes every post URL — confirm with the user. Returns the new settings. |

## SEO & site audit

Area: `seo`

| Tool | Type | What it does |
|---|---|---|
| `seo_check` | read | What search engines see on one of the user's own sites: HTTPS redirect, title, meta description, canonical, noindex (meta and X-Robots-Tag), H1, lang, robots.txt, XML sitemaps (and their HTTP status), Open Graph, viewport — with a score and prioritized issues. Read-only. |
| `site_audit` | read | Run Lighthouse on one of the user's own sites (takes ~30–90 s): performance, SEO, accessibility and best-practices scores, Core Web Vitals and the top issues with how to fix them. device "mobile" (default, what Google ranks) or "desktop". Read-only. |

## GPU cloud

Area: `gpu`

| Tool | Type | What it does |
|---|---|---|
| `gpu_catalog` | read | GPUs that can be rented, with VRAM, price per GPU per hour (toman, billed from account credit) and how many are free right now in a region (any, eu, us, ca), plus the ready images (PyTorch versions). Read-only. |
| `gpu_confirm` | **destructive** | Run the GPU action (create, start or delete a pod) after the user TYPED the phrase from gpu_deploy_pod, gpu_pod_start or gpu_pod_terminate. Pass exactly what they typed — never write, complete or guess it. Creating or starting bills hourly from credit; deleting cannot be undone. |
| `gpu_deploy_pod` | write | Plan a new GPU pod: GPU (name from gpu_catalog) and count, image (pytorch-2.8 default), container disk (GB), and either a pod volume + region or one of the user's network volumes. Returns the hourly cost (checked against credit and availability) and a confirmation phrase; nothing is created yet. Billing starts on creation, so ask the user to TYPE the… |
| `gpu_list_pods` | read | The user's GPU pods: status (RUNNING / EXITED), GPU and count, image, disks, hourly cost while running, and for running pods the HTTP (Jupyter) addresses and the SSH command. Read-only. |
| `gpu_list_volumes` | read | The user's GPU network storage volumes (id, name, size, region). A network volume keeps data between pods. Read-only. |
| `gpu_pod_restart` | **destructive** | Restart one of the user's running pods (no extra charge). Running processes are interrupted — confirm with the user first. |
| `gpu_pod_start` | write | For one of the user's stopped pods: the hourly cost of running it (checked against credit) and a confirmation phrase. Nothing starts yet. Show the cost and ask the user to TYPE the phrase themselves, then call gpu_confirm. |
| `gpu_pod_status` | read | Live status of one of the user's pods: uptime, GPU / GPU-memory / CPU / RAM utilization and the hourly cost breakdown while running and while stopped. Use it to spot an idle pod that is still billing. Read-only. |
| `gpu_pod_stop` | **destructive** | Stop one of the user's running pods: GPU billing ends (the disk is still billed at the stopped rate). Anything running in the pod is interrupted and files outside the volume (/workspace) are lost — confirm with the user first. |
| `gpu_pod_terminate` | write | For one of the user's pods: a confirmation phrase to delete it permanently with its container disk and pod volume (a network volume is kept). Nothing is deleted yet. Warn the user and ask them to TYPE the phrase themselves, then call gpu_confirm. |
| `gpu_usage` | read | GPU spending per day and pod (running / stopped hours and cost in toman) plus network storage, for a date range (default: the last 30 days, at most one year). Read-only. |

## One-click apps (n8n, PostgreSQL)

Area: `apps`

| Tool | Type | What it does |
|---|---|---|
| `app_access` | read | How to reach one app: the n8n URL, or PostgreSQL host, port, database and user. The database password and connection string are included only with include_password=true — set it only when the user asks, and never write the password into code or commits (use an environment variable). Read-only. |
| `app_control` | **destructive** | action "start", "stop" or "restart" for one of the user's n8n / PostgreSQL apps. Stopping takes it offline (n8n workflows and webhooks stop; database connections drop) — confirm with the user first. Restart fixes most hangs. |
| `app_list` | read | The user's one-click n8n and PostgreSQL apps: status (running / exited), health, plan (CPU / RAM), URL and creation date. Read-only. |
| `app_logs` | read | The last lines (10–500, default 100) of an n8n / PostgreSQL app's log, with secrets masked — to find why it crashes or a workflow fails. Read-only. |

## Support tickets

Area: `support`

| Tool | Type | What it does |
|---|---|---|
| `support_get_ticket` | read | Read one of the user's support tickets with the whole conversation. Read-only. |
| `support_list_departments` | read | List support departments (needed to open a ticket). Read-only. |
| `support_list_tickets` | read | List the user's support tickets with status and last reply. Read-only. |
| `support_open_ticket` | write | Open a support ticket to Hostino on behalf of the user. Write the subject and message in the user's language with the relevant details (service, domain, error text) and show them to the user before sending. Never include passwords or secrets. |
| `support_reply_ticket` | write | Add a reply to one of the user's open support tickets. Show the message to the user before sending. Never include passwords or secrets. |
