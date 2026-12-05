# Permissions (scopes)

When you connect, the Hostino consent page lists what the app asks for. Read permissions change nothing; each write permission is approved on its own.

| Scope | Lets the app |
|---|---|
| `services:read` | See your services, their status and due dates |
| `domains:read` | See your domains and expiry dates, and check if a domain is free and what it costs |
| `domains:write` | Change nameservers and the transfer lock of your own domains, and prepare renewal invoices |
| `invoices:read` | See your invoices, amounts and payment status |
| `billing:read` | See your account credit balance |
| `orders:read` | See plans, prices, quotes and order status |
| `orders:write` | Create purchase requests (nothing is bought until you approve) |
| `billing:pay` | Pay an order from credit, after your approval |
| `orders:confirm` | Confirm a purchase or payment in the chat by typing a phrase that contains the exact amount |
| `deploy:read` | See your Node.js apps, deployment status and logs |
| `deploy:write` | Deploy, roll back, restart, set environment variables and create a database on your own Node.js hosting |
| `hosting:login` | Create a short-lived, single-use direct login link to cPanel or wp-admin (shown with a warning) |
| `wordpress:read` | See your WordPress sites, versions, plugins and pending updates |
| `wordpress:write` | Update WordPress, plugins and themes, take and restore backups, flush cache and similar |
| `dns:read` | See your DNS zones and records |
| `dns:write` | Add, change and delete DNS records (a snapshot is taken before every change) |
| `ssl:read` | See your SSL certificates and check any site's certificate |
| `ssl:write` | Issue, renew and cancel SSL certificates |
| `tickets:read` | See your support tickets and replies |
| `tickets:write` | Open and reply to support tickets |
| `gpu:read` | See GPU availability, prices, your pods and usage |
| `gpu:write` | Create, start, stop and remove GPU pods (cost is confirmed first) |
| `apps:read` | See your one-click apps (n8n, PostgreSQL), their status and logs |
| `apps:write` | Start, stop and restart your one-click apps |

## Limits that always apply

- **Your account only:** every request works only on the account you signed in with.
- **Purchases and payments need you:** either an approval link on `auth.hostino.ai`, or a phrase you type that contains the exact amount. There are caps on the amount per order and on orders per day.
- **Unverified apps:** an app that is not verified shows a warning with its real redirect address, and never gets `billing:pay`, `orders:confirm` or `hosting:login`.
- **API tokens (PATs):** they can never have `billing:pay`, `orders:confirm` or `hosting:login`.
- **Revoking:** happens immediately, including for sessions that are already open.
