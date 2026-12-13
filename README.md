# vergauwen.me — Personal CV Website

A clean, lightweight, dependency-free static CV website for **Bob Vergauwen**, ready for free hosting on **GitHub Pages** with a custom domain (`vergauwen.me`) and automatic HTTPS.

## Files

- `index.html` — Semantic CV page (responsive + print-to-PDF button + dark/light theme toggle)
- `styles.css` — Clean typography, layout, dark mode, and `@media print` A4 stylesheet
- `favicon.svg` — Minimalist `BV` monogram icon
- `CNAME` — Tells GitHub Pages to serve the site on `vergauwen.me`
- `.nojekyll` — Serves static files directly without Jekyll processing
- `robots.txt` — Standard crawler allowance

## Preview Locally

Open `index.html` directly in your browser, or run a quick local server from this folder:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

---

## Free Hosting on GitHub Pages with `vergauwen.me`

**Cost: €0 / month** — GitHub Pages includes free custom domain support and free automatic HTTPS (Let's Encrypt) for public repositories.

### 1. Create a public GitHub repository

1. Go to [github.com/new](https://github.com/new).
2. Name the repository `vergauwen.me` (or `<your-github-username>.github.io`).
3. Set visibility to **Public** (required for free GitHub Pages).
4. Click **Create repository**.

### 2. Push this folder to GitHub

From inside `05 - Website`:

```bash
git init -b main
git add .
git commit -m "Initial CV website"
git remote add origin https://github.com/<your-github-username>/vergauwen.me.git
git push -u origin main
```

*(Alternatively, you can drag and drop all files from `05 - Website` directly into the repository via the GitHub web interface using **Add file → Upload files**.)*

### 3. Enable GitHub Pages

1. In your repository on GitHub, open **Settings → Pages**.
2. Under **Build and deployment → Source**, choose **Deploy from a branch**.
3. Select branch **`main`** and folder **`/ (root)`**, then click **Save**.
4. Under **Custom domain**, enter `vergauwen.me` (it should also auto-populate from the `CNAME` file) and click **Save**.

### 4. Point `vergauwen.me` DNS records to GitHub Pages

At your domain registrar (where you manage DNS for `vergauwen.me`), remove any old `A`/`AAAA`/`CNAME` records for `@` and `www` (keep your `MX`/`TXT` email records untouched so `bob@vergauwen.me` keeps working!), then add:

**Apex domain (`@` / `vergauwen.me`) — `A` records:**

| Type | Host / Name | Value |
| :--- | :--- | :--- |
| `A` | `@` | `185.199.108.153` |
| `A` | `@` | `185.199.109.153` |
| `A` | `@` | `185.199.110.153` |
| `A` | `@` | `185.199.111.153` |

*(Optional IPv6 `AAAA` records for `@`: `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`.)*

**`www` subdomain redirect — `CNAME` record:**

| Type | Host / Name | Value |
| :--- | :--- | :--- |
| `CNAME` | `www` | `<your-github-username>.github.io` |

### 5. Enable free HTTPS

Wait 5–30 minutes for DNS to propagate, then return to **Settings → Pages** on GitHub. Once the DNS check passes, tick **Enforce HTTPS**. Both `https://vergauwen.me` and `https://www.vergauwen.me` will automatically serve over HTTPS for free.
