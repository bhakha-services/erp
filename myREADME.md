# ERPNext Custom Deployment Guide (Coolify)

This guide covers building the custom ERPNext image with extra apps (`apps.json`), configuring Coolify environment variables, and running post-deploy `bench` commands.

---

## 1. Apps Included (`apps.json`)

Defined in `apps.json`:
- `erpnext` (`version-16`)
- `hrms` (`version-16`)
- `india_compliance` (`version-16`)
- `telephony` (`develop`)
- `helpdesk` (`main`)
- `insights` (`main`)

---

## 2. Build & Push Custom Docker Image (Run on Local PC)

> Do **not** build on the Coolify server to avoid high CPU/RAM usage. Build locally (or in CI) and push to Docker Hub.

1. Log in to Docker Hub:
   ```powershell
   docker login
   ```
2. Build and push using `images/custom/Containerfile` and `apps.json`:
   ```powershell
   docker buildx build `
     --platform linux/amd64 `
     --secret id=apps_json,src=apps.json `
     --build-arg FRAPPE_BRANCH=version-16 `
     -t ibhakha/erpnext-custom:latest `
     -f images/custom/Containerfile `
     --push .
   ```
   *(Replace `ibhakha` with your Docker Hub username if different.)*

---

## 3. Coolify Environment Variables

Set these in Coolify under **Environment Variables** for `docker-compose.yml`:

### Required
| Variable | Example / Value | Notes |
| --- | --- | --- |
| `SITE_NAME` | `erp.bhakha.com` | Your site domain |
| `DB_PASSWORD` | `<strong-password>` | MariaDB root password |
| `ADMIN_PASSWORD` | `<strong-password>` | ERPNext `Administrator` password |
| `CUSTOM_IMAGE` | `ibhakha/erpnext-custom` | Your pushed Docker Hub image |
| `CUSTOM_TAG` | `latest` | Tag pushed in Step 2 |

### Optional
| Variable | Default | Notes |
| --- | --- | --- |
| `INSTALL_APPS` | `erpnext` | For a **fresh** site, set `erpnext,hrms,india_compliance,telephony,helpdesk,insights` |
| `NGINX_LISTEN_PORT` | `8090` | Internal port exposed by `frontend` |
| `GUNICORN_WORKERS` | `2` | Formula: `(2 x CPU cores) + 1` |
| `GUNICORN_THREADS` | `4` | Threads per Gunicorn worker |
| `GUNICORN_TIMEOUT` | `120` | Worker timeout (seconds) |

### Coolify Domain / Port Routing
- Route your domain (e.g. `https://erp.bhakha.com`) to the **`frontend`** service on port **`8090`**.

---

## 4. Commands to Run in `backend` Container

### A. First-time install on an existing site (one-time per app)
If your site already existed before switching to the custom image, open a shell in the **`backend`** container and run:
```bash
bench --site erp.bhakha.com install-app hrms india_compliance telephony helpdesk insights
```

### B. After updating / rebuilding the image later (upgrades)
When you rebuild and push a newer image and redeploy in Coolify, run database migrations in **`backend`**:
```bash
bench --site erp.bhakha.com migrate
bench --site erp.bhakha.com clear-cache
```

### C. Check installed apps
```bash
bench --site erp.bhakha.com list-apps
```

---

## 5. Login Credentials

- **Username / Email:** `Administrator`
- **Password:** value of `ADMIN_PASSWORD`
