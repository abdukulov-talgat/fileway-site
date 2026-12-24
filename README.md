# Сайт Fileway

Страница приложения Fileway и его политика конфиденциальности: https://fileway.abdukulov.top/

GitHub Pages со своим доменом (`CNAME`). Google Cloud (вход в Google Диск) требует, чтобы страница
приложения и политика были на домене разработчика, подтверждённом записью DNS: адрес на `github.io` не подходит.

- `index.html` — страница приложения (в Google Cloud — «Application home page»).
- `privacy/` — политика на английском, `privacy/ru/` — на русском.

Та же политика лежит в репозитории `policies` (`/policies/fileway/privacy/`): на тот адрес ссылаются
выпущенные версии приложения и Google Play. Правки вносить в оба места.

DNS (Cloudflare, `abdukulov.top`): `CNAME fileway → abdukulov-talgat.github.io`, только DNS, без прокси.
