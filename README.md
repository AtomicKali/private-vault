# 🔐 Private Digital Vault

A self-hosted file vault with a public download gallery and a protected admin upload dashboard.

---

## Quick Start

```bash
# 1. Install dependencies
npm install

# 2. Set your admin password (or edit .env)
cp .env.example .env

# 3. Run the server
npm start
```

Open `http://localhost:3000` — public gallery  
Open `http://localhost:3000/admin` — admin panel

---

## Environment Variables

Copy `.env.example` to `.env` and configure:

| Variable | Default | Description |
|---|---|---|
| `PORT` | `3000` | Port to run the server on |
| `ADMIN_PASSWORD` | `changeme123` | **Change this!** Admin login password |
| `SESSION_SECRET` | auto-generated | Secret for session encryption — change in prod |

---

## Deployment

### Render.com (Free tier)
1. Push this folder to a GitHub repo
2. Create a new **Web Service** on Render
3. Set build command: `npm install`
4. Set start command: `node server.js`
5. Add environment variables in Render dashboard
6. ⚠️ Render's free tier has ephemeral storage — files reset on redeploy. Use a VPS or upgrade for persistence.

### Railway.app
Same as Render. Set env vars in the Railway dashboard.

### VPS (DigitalOcean, Linode, Hetzner — Recommended)
```bash
# On your server
git clone <your-repo>
cd vault
npm install
# Install PM2 to keep it running
npm install -g pm2
pm2 start server.js --name vault
pm2 save
pm2 startup
```
Then point your domain's DNS A record to the server IP and set up Nginx as a reverse proxy.

### Nginx reverse proxy config
```nginx
server {
    listen 80;
    server_name yourdomain.com;
    
    client_max_body_size 2G;  # Match multer's 2GB limit
    
    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

---

## File Structure

```
vault/
├── server.js          # Express server (auth, upload, download APIs)
├── package.json
├── .env               # Your secrets (never commit this!)
├── .env.example
├── public/
│   └── index.html     # Full frontend (public + admin, single file)
└── uploads/           # Files land here (auto-created)
```

---

## Security Notes

- Change `ADMIN_PASSWORD` to something strong before deploying
- Set a random `SESSION_SECRET` (use `openssl rand -base64 32`)
- Use HTTPS in production (Render/Railway do this automatically; on VPS use Certbot/Let's Encrypt)
- The `/download/:filename` route uses `path.basename()` to prevent path traversal attacks
- Sessions expire after 24 hours
