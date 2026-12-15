# 🛰️ IoT Anti-DDoS

Smart-home control panel with a built-in **DDoS shield**: per-IP rate limiting, automatic bans and instant Telegram alerts.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django%20REST-092E20?logo=django&logoColor=white)
![Channels](https://img.shields.io/badge/WebSockets-Channels-informational)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?logo=tailwindcss&logoColor=white)

## Features

- **DDoS shield** — middleware counts requests per IP (limit: 30 req/min); offenders are banned for 5 minutes and logged (`DDoSLog`).
- **Telegram notifications** — alerts on attacks and on temperature/error threshold breaches.
- **Device control** — lights, doors, online status for smart-home devices.
- **Live updates** — Django Channels WebSocket consumers.
- **Network discovery** — find devices on the local network.
- **Auth** — email + JWT sign-up / login.
- **Attack emulator** — `backend/emulator.py` generates traffic to demo the shield.

## Structure

```
backend/   Django project: devices (firewall, consumers, bot), widgets (thresholds, temperature)
frontend/  React + Vite + Tailwind dashboard
api/       Serverless emulator entry point (Vercel)
```

## Run locally

```bash
# backend
cd backend
pip install -r requirements.txt   # Django, DRF, Channels, SimpleJWT, ...
cp .env.example .env              # add your Telegram bot token etc.
python manage.py migrate
python manage.py runserver

# frontend
cd frontend
npm install
npm run dev
```
