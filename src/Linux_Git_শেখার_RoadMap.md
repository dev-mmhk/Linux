# সার্ভার ডিপ্লয়মেন্ট চিটশিট

Linux সার্ভার, PostgreSQL, Nginx, Docker ও CI/CD এক জায়গায়। সার্ভার Ubuntu ধরা হয়েছে, উদাহরণে ব্যাকএন্ড Node.js (অন্য ভাষায় শুধু ইনস্টল ও রান কমান্ড বদলাবে)। `<...>` মানে নিজের মান বসাতে হবে।

## পুরো পথ

| ধাপ | শেখা | প্রজেক্টে কী যোগ হয় |
| --- | --- | --- |
| ১ | Linux + Git | সার্ভার ও রিপো তৈরি |
| ২ | ব্যাকএন্ড + PostgreSQL | API ও ডেটাবেস |
| ৩ | Nginx | ডোমেইন + HTTPS দিয়ে লাইভ |
| ৪ | Docker | পুরো স্ট্যাক কন্টেইনারে |
| ৫ | CI/CD | অটো টেস্ট ও ডিপ্লয় |

**অনুরোধের পথ:** ব্রাউজার → ডোমেইন (DNS) → Nginx (HTTPS) → ব্যাকএন্ড অ্যাপ → PostgreSQL

## ১. সার্ভারে ঢোকা ও ফাইল পাঠানো

| কমান্ড | কাজ |
| --- | --- |
| `ssh <user>@<server-ip>` | সার্ভারে লগইন |
| `ssh -i ~/.ssh/<key> <user>@<server-ip>` | নির্দিষ্ট key দিয়ে লগইন |
| `ssh-copy-id <user>@<server-ip>` | নিজের public key সার্ভারে যোগ করে (এরপর পাসওয়ার্ড লাগে না) |
| `scp <ফাইল> <user>@<server-ip>:<পথ>` | পিসি থেকে সার্ভারে ফাইল কপি |
| `scp <user>@<server-ip>:<পথ> .` | সার্ভার থেকে পিসিতে কপি |
| `rsync -avz <ফোল্ডার>/ <user>@<server-ip>:<পথ>/` | শুধু বদলানো অংশ সিঙ্ক করে |
| `exit` | সার্ভার থেকে বের হয় |

`~/.ssh/config`-এ নাম দিয়ে রাখলে শুধু `ssh myserver` লিখলেই হয়:

```
Host myserver
  HostName <server-ip>
  User <user>
  IdentityFile ~/.ssh/id_ed25519
```

## ২. নতুন সার্ভারের প্রথম সেটআপ

```bash
# root হিসেবে ঢুকে:
apt update && apt upgrade -y
adduser deploy                        # নতুন ইউজার (root দিয়ে রোজ কাজ নয়)
usermod -aG sudo deploy               # sudo অনুমতি

# নিজের পিসি থেকে key পাঠান, তারপর deploy ইউজারে লগইন করে দেখুন চলছে কিনা
ssh-copy-id deploy@<server-ip>

# ফায়ারওয়াল (SSH আগে অনুমতি দিন, নইলে নিজেই বাইরে পড়বেন)
sudo ufw allow OpenSSH
sudo ufw enable
sudo ufw status
```

> ⚠️ `ufw enable`-এর আগে অবশ্যই `ufw allow OpenSSH` দিন। না দিলে সার্ভারে আর ঢুকতে পারবেন না।

**নিরাপত্তা বাড়াতে:** key দিয়ে লগইন ঠিকঠাক চলার পর `/etc/ssh/sshd_config`-এ `PasswordAuthentication no` ও `PermitRootLogin no` দিয়ে `sudo systemctl restart ssh` চালান।

## ৩. Linux সার্ভার কমান্ড

### প্যাকেজ ও সার্ভিস

| কমান্ড | কাজ |
| --- | --- |
| `sudo apt update` | প্যাকেজ তালিকা হালনাগাদ |
| `sudo apt install <নাম>` | সফটওয়্যার ইনস্টল |
| `sudo apt remove <নাম>` | সরায় |
| `sudo systemctl status <সার্ভিস>` | সার্ভিসের অবস্থা |
| `sudo systemctl start` / `stop` / `restart <সার্ভিস>` | চালু / বন্ধ / রিস্টার্ট |
| `sudo systemctl reload <সার্ভিস>` | বন্ধ না করে কনফিগ নতুন করে পড়ায় |
| `sudo systemctl enable <সার্ভিস>` | সার্ভার চালু হলে অটো চালু হবে |
| `sudo systemctl enable --now <সার্ভিস>` | এখনই চালু ও অটো চালুর ব্যবস্থা |
| `journalctl -u <সার্ভিস> -f` | সার্ভিসের লাইভ লগ |
| `journalctl -u <সার্ভিস> -n 100` | শেষ ১০০ লাইন লগ |

### সিস্টেম দেখা

| কমান্ড | কাজ |
| --- | --- |
| `df -h` | ডিস্কের জায়গা |
| `du -sh <ফোল্ডার>` | ফোল্ডারের আকার |
| `free -h` | RAM |
| `top` বা `htop` | চলমান প্রসেস ও CPU/RAM |
| `ps aux \| grep <নাম>` | প্রসেস খোঁজা |
| `kill <PID>` | প্রসেস বন্ধ |
| `ss -tulpn` | কোন পোর্টে কী শুনছে |
| `curl -I <URL>` | সাইট সাড়া দিচ্ছে কিনা (শুধু হেডার) |
| `tail -f <লগ-ফাইল>` | লগ লাইভ দেখা |

### ফায়ারওয়াল (`ufw`)

| কমান্ড | কাজ |
| --- | --- |
| `sudo ufw status` | নিয়ম দেখায় |
| `sudo ufw allow 80/tcp` | HTTP-র অনুমতি |
| `sudo ufw allow 443/tcp` | HTTPS-এর অনুমতি |
| `sudo ufw allow 'Nginx Full'` | Nginx-এর ৮০ ও ৪৪৩ একসাথে |
| `sudo ufw delete allow <নিয়ম>` | নিয়ম সরায় |

ডেটাবেসের পোর্ট (৫৪৩২) ইন্টারনেটে **খুলবেন না**।

## ৪. PostgreSQL

### ইনস্টল ও ডেটাবেস বানানো

```bash
sudo apt install postgresql
sudo systemctl status postgresql
sudo -u postgres psql                 # postgres ইউজার হিসেবে psql খোলে
```

`psql`-এর ভেতরে:

```sql
CREATE USER appuser WITH PASSWORD '<শক্ত-পাসওয়ার্ড>';
CREATE DATABASE appdb OWNER appuser;
\q
```

### psql-এর ভেতরের কমান্ড

| কমান্ড | কাজ |
| --- | --- |
| `\l` | সব ডেটাবেসের তালিকা |
| `\c <ডেটাবেস>` | ডেটাবেসে সংযোগ |
| `\dt` | টেবিলের তালিকা |
| `\d <টেবিল>` | টেবিলের কাঠামো |
| `\du` | ইউজারদের তালিকা |
| `\x` | লম্বা ফলাফল সুন্দর করে দেখায় (চালু/বন্ধ) |
| `\q` | বের হয় |

### বাইরে থেকে সংযোগ ও ব্যাকআপ

| কমান্ড | কাজ |
| --- | --- |
| `psql -h localhost -U appuser -d appdb` | নির্দিষ্ট ইউজার ও ডেটাবেসে ঢোকা |
| `pg_dump -h localhost -U appuser appdb > backup.sql` | ব্যাকআপ নেওয়া |
| `psql -h localhost -U appuser appdb < backup.sql` | ব্যাকআপ ফেরানো |

### মৌলিক SQL

```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  email TEXT UNIQUE NOT NULL,
  created_at TIMESTAMP DEFAULT now()
);

INSERT INTO users (name, email) VALUES ('রাহাত', 'rahat@example.com');
SELECT * FROM users;
SELECT name FROM users WHERE id = 1;
UPDATE users SET name = 'নতুন নাম' WHERE id = 1;
DELETE FROM users WHERE id = 1;
```

> ⚠️ `UPDATE` ও `DELETE`-এ `WHERE` ভুলে গেলে পুরো টেবিলের সব সারি বদলে বা মুছে যায়। আগে `SELECT` দিয়ে দেখে নিন কোন সারিগুলো ধরা পড়ছে।

অ্যাপের সংযোগ লিংক (connection string):

```
postgresql://appuser:<পাসওয়ার্ড>@localhost:5432/appdb
```

## ৫. ব্যাকএন্ড অ্যাপ সার্ভারে চালানো

### কোড নামানো ও চালু

```bash
cd ~
git clone git@github.com:<আপনি>/<রিপো>.git app
cd app
npm install --omit=dev                # Node.js অ্যাপের ক্ষেত্রে
npm start
```

### গোপন তথ্য `.env` ফাইলে

```
DATABASE_URL=postgresql://appuser:<পাসওয়ার্ড>@localhost:5432/appdb
PORT=3000
```

`.env` ফাইল **`.gitignore`-এ রাখুন**, কখনো commit করবেন না।

### `systemd` দিয়ে অ্যাপ সবসময় চালু রাখা

`/etc/systemd/system/myapp.service`:

```
[Unit]
Description=My App
After=network.target postgresql.service

[Service]
User=deploy
WorkingDirectory=/home/deploy/app
EnvironmentFile=/home/deploy/app/.env
ExecStart=/usr/bin/npm start
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now myapp
sudo systemctl status myapp
journalctl -u myapp -f
```

## ৬. Nginx ও HTTPS

### Nginx কমান্ড

| কমান্ড | কাজ |
| --- | --- |
| `sudo apt install nginx` | ইনস্টল |
| `sudo nginx -t` | কনফিগে ভুল আছে কিনা পরীক্ষা |
| `sudo systemctl reload nginx` | কনফিগ নতুন করে পড়ায় |
| `sudo systemctl restart nginx` | রিস্টার্ট |
| `sudo tail -f /var/log/nginx/error.log` | error লগ লাইভ |
| `sudo tail -f /var/log/nginx/access.log` | access লগ লাইভ |

### Reverse proxy কনফিগ

`/etc/nginx/sites-available/myapp`:

```
server {
    listen 80;
    server_name example.com www.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/myapp /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

ডিফল্ট সাইট সরাতে: `sudo rm /etc/nginx/sites-enabled/default`

### ডোমেইন ও HTTPS (Let's Encrypt)

| ধাপ | কাজ |
| --- | --- |
| ১ | ডোমেইনের DNS-এ **A record** বানিয়ে সার্ভারের IP দিন (`www`-এর জন্যও একটা) |
| ২ | DNS ছড়াতে কিছুক্ষণ লাগে, `ping example.com` দিয়ে IP মিলছে কিনা দেখুন |
| ৩ | `sudo ufw allow 'Nginx Full'` |
| ৪ | `sudo apt install certbot python3-certbot-nginx` |
| ৫ | `sudo certbot --nginx -d example.com -d www.example.com` |
| ৬ | `sudo certbot renew --dry-run` (অটো-নবায়ন ঠিক আছে কিনা পরীক্ষা) |

সার্টিফিকেট নিজে থেকে নবায়ন হয়, তবে `--dry-run` একবার চালিয়ে নিশ্চিত হয়ে নিন।

## ৭. Docker

### মূল ধারণা

| শব্দ | মানে |
| --- | --- |
| Image | অ্যাপ ও তার সব নির্ভরতার প্যাক করা নকশা (শুধু পড়ার জন্য) |
| Container | image থেকে চালু হওয়া চলমান কপি |
| Dockerfile | image কীভাবে বানাতে হবে তার রেসিপি |
| Volume | কন্টেইনার মুছলেও থেকে যাওয়া ডেটা (ডেটাবেসের জন্য জরুরি) |
| Network | কন্টেইনারগুলো নিজেদের মধ্যে কথা বলার পথ |
| Registry | image জমানোর জায়গা (Docker Hub, GHCR) |

### ইনস্টল (Ubuntu সার্ভারে)

Docker-এর অফিসিয়াল ইনস্টল গাইড অনুযায়ী `docker-ce` ও `docker-compose-plugin` ইনস্টল করুন, তারপর:

```bash
sudo usermod -aG docker $USER         # sudo ছাড়া docker চালাতে (লগআউট-লগইন লাগবে)
docker --version
docker compose version
```

### মূল কমান্ড

| কমান্ড | কাজ |
| --- | --- |
| `docker ps` | চলমান কন্টেইনার |
| `docker ps -a` | বন্ধ হওয়াগুলো সহ সব |
| `docker images` | image-এর তালিকা |
| `docker build -t <নাম>:<ট্যাগ> .` | Dockerfile থেকে image বানায় |
| `docker run -d -p 8080:80 --name <নাম> <image>` | কন্টেইনার চালু (হোস্ট ৮০৮০ → কন্টেইনার ৮০) |
| `docker run --rm -it <image> sh` | অস্থায়ী কন্টেইনারে ঢোকে, শেষে মুছে যায় |
| `docker logs -f <নাম>` | লাইভ লগ |
| `docker exec -it <নাম> sh` | চলমান কন্টেইনারের ভেতরে ঢোকে |
| `docker stop <নাম>` | বন্ধ করে |
| `docker start <নাম>` | আবার চালু করে |
| `docker rm <নাম>` | কন্টেইনার মোছে |
| `docker rmi <image>` | image মোছে |
| `docker volume ls` | volume-এর তালিকা |
| `docker system df` | Docker কতটা জায়গা নিচ্ছে |
| `docker system prune` | অব্যবহৃত জিনিস মোছে ⚠️ |

### Dockerfile-এর উদাহরণ (Node.js)

```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
EXPOSE 3000
CMD ["npm", "start"]
```

`.dockerignore` ফাইলে `node_modules`, `.git`, `.env` রাখুন, যাতে image-এ গোপন তথ্য ঢুকে না যায়।

## ৮. Docker Compose (পুরো স্ট্যাক)

| কমান্ড | কাজ |
| --- | --- |
| `docker compose up -d` | সব সার্ভিস ব্যাকগ্রাউন্ডে চালু |
| `docker compose up -d --build` | image নতুন করে বানিয়ে চালু |
| `docker compose ps` | সার্ভিসের অবস্থা |
| `docker compose logs -f <সার্ভিস>` | লাইভ লগ |
| `docker compose exec <সার্ভিস> sh` | সার্ভিসের ভেতরে ঢোকে |
| `docker compose restart <সার্ভিস>` | রিস্টার্ট |
| `docker compose pull` | নতুন image নামায় |
| `docker compose down` | সব বন্ধ করে ও কন্টেইনার মোছে (ডেটা থাকে) |
| `docker compose down -v` | volume সহ মোছে, **ডেটাবেসের ডেটাও যাবে** ⚠️ |

### `compose.yaml` উদাহরণ (অ্যাপ + PostgreSQL)

```yaml
services:
  app:
    build: .
    env_file: .env
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "127.0.0.1:3000:3000"
    restart: unless-stopped

  db:
    image: postgres:16
    environment:
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: appdb
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U appuser -d appdb"]
      interval: 5s
      retries: 10
    restart: unless-stopped

volumes:
  pgdata:
```

অ্যাপের `.env`-এ ডেটাবেসের হোস্ট হবে সার্ভিসের নাম, `localhost` নয়:

```
DATABASE_URL=postgresql://appuser:<পাসওয়ার্ড>@db:5432/appdb
```

পোর্ট `127.0.0.1:3000:3000` দিলে অ্যাপ শুধু সার্ভারের ভেতর থেকে পাওয়া যায়, বাইরে খোলে না। বাইরের অনুরোধ আসবে Nginx দিয়ে।

## ৯. CI/CD (GitHub Actions)

| শব্দ | মানে |
| --- | --- |
| CI | কোড push করলেই অটো build ও টেস্ট |
| CD | টেস্ট পাশ করলে অটো সার্ভারে ডিপ্লয় |
| Workflow | `.github/workflows/` ফোল্ডারের YAML ফাইল |
| Job / Step | workflow-এর কাজ ও তার ধাপ |
| Secret | গোপন মান (SSH key, সার্ভারের IP), GitHub-এর Settings-এ রাখা হয় |

### CI: টেস্ট চালানো

`.github/workflows/ci.yml`:

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npm test
```

### CD: টেস্ট পাশ করলে সার্ভারে ডিপ্লয়

`.github/workflows/deploy.yml`:

```yaml
name: Deploy
on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npm test

  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to server
        env:
          SSH_KEY: ${{ secrets.SSH_KEY }}
          HOST: ${{ secrets.SERVER_HOST }}
          USER: ${{ secrets.SERVER_USER }}
        run: |
          install -m 600 -D /dev/null ~/.ssh/id_ed25519
          echo "$SSH_KEY" > ~/.ssh/id_ed25519
          ssh-keyscan -H "$HOST" >> ~/.ssh/known_hosts
          ssh "$USER@$HOST" "cd ~/app && git pull && docker compose up -d --build"
```

### Secrets সেটআপ

| ধাপ | কাজ |
| --- | --- |
| ১ | শুধু ডিপ্লয়ের জন্য **আলাদা একটা SSH key** বানান: `ssh-keygen -t ed25519 -f deploy_key -C "github-deploy"` |
| ২ | `deploy_key.pub`-এর লেখা সার্ভারের `~/.ssh/authorized_keys`-এ যোগ করুন |
| ৩ | GitHub রিপো → **Settings → Secrets and variables → Actions** |
| ৪ | `SSH_KEY` (private key-র পুরো লেখা), `SERVER_HOST` (সার্ভারের IP), `SERVER_USER` যোগ করুন |
| ৫ | সার্ভারের `~/app` ফোল্ডারে আগে একবার `git clone` করে রাখুন (SSH দিয়ে) |

Secret-এর মান লগে ছাপা হয় না, তবে workflow-এ কখনো `echo` করে প্রকাশ করবেন না।

### Actions-এর ফলাফল দেখা

রিপোজিটরির **Actions** ট্যাবে প্রতিটি run-এ সবুজ (সফল) বা লাল (ব্যর্থ) চিহ্ন দেখায়। লালে ক্লিক করে কোন ধাপে কেন ব্যর্থ হলো লগ পড়ুন।

## ১০. প্রতিদিনের ডিপ্লয় প্রবাহ

| ধাপ | কাজ |
| --- | --- |
| ১ | `git switch -c feature-নাম` ও কাজ |
| ২ | লোকালে টেস্ট চালিয়ে দেখা |
| ৩ | `git push -u origin feature-নাম` ও Pull Request |
| ৪ | CI টেস্ট সবুজ হলে merge |
| ৫ | `main`-এ merge হতেই GitHub Actions সার্ভারে ডিপ্লয় করে |
| ৬ | `curl -I https://example.com` ও `docker compose logs -f app` দিয়ে যাচাই |

## ১১. সমস্যা ও সমাধান

| সমস্যা | কোথায় দেখবেন |
| --- | --- |
| সাইট খুলছে না | `curl -I http://127.0.0.1:3000` সার্ভারের ভেতর থেকে, তারপর `sudo nginx -t`, `sudo ufw status` |
| `502 Bad Gateway` | Nginx অ্যাপে পৌঁছাতে পারছে না। অ্যাপ চলছে কিনা (`systemctl status myapp` বা `docker compose ps`) ও `proxy_pass`-এর পোর্ট মিলছে কিনা দেখুন |
| `nginx -t` ব্যর্থ | মেসেজে লাইন নম্বর থাকে, সেমিকোলন বা `}` বাদ পড়েছে কিনা দেখুন |
| HTTPS কাজ করছে না | DNS-এ IP ঠিক আছে কিনা, পোর্ট ৮০ ও ৪৪৩ খোলা কিনা, `sudo certbot certificates` |
| অ্যাপ ডেটাবেসে ঢুকতে পারছে না | connection string, পাসওয়ার্ড, Docker-এ হোস্ট `db` নাকি `localhost` |
| `password authentication failed` | ইউজারের পাসওয়ার্ড ও `.env`-এর মান মিলিয়ে নিন |
| কন্টেইনার বারবার বন্ধ হচ্ছে | `docker compose logs <সার্ভিস>` |
| `port is already allocated` | ওই পোর্টে অন্য কিছু চলছে, `ss -tulpn` দিয়ে খুঁজুন |
| `permission denied` (docker) | `sudo usermod -aG docker $USER`, তারপর লগআউট-লগইন |
| ডিস্ক ভরে গেছে | `df -h`, `docker system df`, পুরোনো image মুছুন |
| Actions-এ ডিপ্লয় ব্যর্থ | লগে SSH error দেখুন, secret-এর নাম ও key-র লেখা ঠিক আছে কিনা |
| `Permission denied (publickey)` | সার্ভারের `authorized_keys`-এ সঠিক public key আছে কিনা |

## ১২. নিরাপত্তা তালিকা

1. root দিয়ে রোজ কাজ নয়, আলাদা ইউজার ও `sudo`
2. পাসওয়ার্ডের বদলে SSH key দিয়ে লগইন
3. ফায়ারওয়াল চালু রাখুন, শুধু ২২, ৮০, ৪৪৩ খোলা
4. ডেটাবেসের পোর্ট ৫৪৩২ ইন্টারনেটে খুলবেন না
5. `.env`, পাসওয়ার্ড, private key কখনো commit করবেন না
6. নিয়মিত `sudo apt update && sudo apt upgrade`
7. ডেটাবেসের ব্যাকআপ নিন ও একবার ফেরানোর চেষ্টা করে দেখুন
8. ডিপ্লয়ের জন্য আলাদা SSH key ব্যবহার করুন, নিজের মূল key নয়
9. `docker compose down -v`, `DROP`, `DELETE`, `rm -r` চালানোর আগে থামুন
