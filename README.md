# ViralFaceless Template

Template repo untuk setup channel YouTube faceless client.

## Setup untuk Client Baru

### 1. Fork & Clone
```bash
git clone https://github.com/Deady456/viralfaceless
```

### 2. Edit `config.yaml`
- `niche` — topik channel
- `audience` — target audiens
- `language` — id / en
- `channel` — nama channel YouTube
- `default_tags` — tag video
- Sesuaikan `target_seconds`, `voice`, dll jika perlu

### 3. Buat Repo Client
```bash
# Setelah fork ke org/akun client
gh repo create username/nama-repo --private
git remote set-url origin https://github.com/username/nama-repo.git
git push -u origin main
```

### 4. Set GitHub Secrets
Settings → Secrets and variables → Actions → New repository secret:

| Secret | Isi |
|--------|-----|
| `GROQ_API_KEY` | API key Groq |
| `PEXELS_API_KEY` | API key Pexels |
| `ELEVENLABS_API_KEYS` | 20 key ElevenLabs, pisah koma |
| `CLIENT_SECRET_B64` | client_secret.json → base64 |
| `TOKEN_CHANNEL_B64` | token YouTube → base64 |

> Ganti `CHANNEL` di `daily.yml` dengan nama channel jika perlu.

### 5. Authorize YouTube
```bash
python -m src.authorize
# Kirim link ke client untuk login
# Setelah dapat token_channel.json:
powershell -Command "[Convert]::ToBase64String([IO.File]::ReadAllBytes('token_channel.json'))"
# Set sebagai secret TOKEN_CHANNEL_B64
```

### 6. Trigger Manual (Test)
Actions → Daily Video Upload → Run workflow

### 7. Jadwalkan di cron-job.org
- URL: `https://api.github.com/repos/username/nama-repo/actions/workflows/daily.yml/dispatches`
- Method: POST
- Header: `Authorization: Bearer <gh_token>`, `Content-Type: application/json`
- Body: `{"ref":"main"}`
- Schedule: 3x sehari (7, 13, 19 WIT)
