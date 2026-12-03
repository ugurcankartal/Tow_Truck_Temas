# Nginx — Ubuntu (temasotoyolyardim.com)

Sırayla uygulayın. **Mevcut SSL yollarınız** `ssl-temasotoyolyardim.conf.snippet` içinde olmalı.

## A) Kod + backend + ön yüz (her deploy)

```bash
cd /home/ubuntu/Tow_Truck_Temas
git pull origin main

sudo systemctl restart temasotoyolyardim-gunicorn

sudo -u ubuntu bash -c 'cd /home/ubuntu/Tow_Truck_Temas/frontend && npm run build:prod'
```

Kontrol:

```bash
curl -s https://temasotoyolyardim.com/robots.txt | grep cdn-cgi
```

## B) Nginx (yalnızca config değiştiyse veya ilk kurulum)

**1. SSL snippet (bir kez veya sertifika yolu değiştiyse)**

```bash
sudo cp /home/ubuntu/Tow_Truck_Temas/deploy/nginx/ssl-temasotoyolyardim.conf.snippet \
        /etc/nginx/snippets/temasotoyolyardim-ssl.conf

sudo nano /etc/nginx/snippets/temasotoyolyardim-ssl.conf
# fullchain.pem / privkey.pem yollarını doğrulayın
```

**2. Site config**

```bash
sudo cp /home/ubuntu/Tow_Truck_Temas/deploy/nginx/temasotoyolyardim.conf.example \
        /etc/nginx/sites-available/temasotoyolyardim

sudo ln -sf /etc/nginx/sites-available/temasotoyolyardim /etc/nginx/sites-enabled/

sudo nginx -t
sudo systemctl reload nginx
```

**3. Test**

```bash
curl -sI https://www.temasotoyolyardim.com/ | head -5
# Beklenen: 301 ve Location: https://temasotoyolyardim.com/

curl -sI https://temasotoyolyardim.com/ | head -3
# Beklenen: 200

curl -sI https://temasotoyolyardim.com/en/ | head -5
# EN build yoksa: 301 → https://temasotoyolyardim.com/
# EN build varsa (dist/en/index.html): 200
```

## Cloudflare

Origin’de www 301 olsa bile dışarıdan **200** görürseniz Cloudflare’de kural ekleyin:

- `https://www.temasotoyolyardim.com/*` → `https://temasotoyolyardim.com/${1}` (301)

## git pull hata verirse

```bash
sleep 5 && git pull origin main
# veya SSH:
# git remote set-url origin git@github.com:ugurcankartal/Tow_Truck_Temas.git
```