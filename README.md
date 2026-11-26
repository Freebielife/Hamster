# Hamster Kombat Observatory

## О проекте / токене

Hamster Kombat — игровой проект в Telegram. HMSTR — его токен в сети TON. Официальный канал публикует новости игр HamsterVerse и использования HMSTR в экосистеме. Самоописание в метаданных токена: «Unleash your inner CEO».

Краткое описание по указанным первичным источникам.

Источники (проверены 2026-11-26):

- <https://tonapi.io/v2/jettons/EQAJ8uWd7EBqsmpSWaRdf_I-8R8-XHwh3gsNKhy-UrdrPcUo>
- <https://t.me/s/hamster_kombat>

Generated from https://github.com/Freebielife/TON-Observatory-Template.

Run python3 -m scripts.refresh_observatory; python3 build.py; python3 verify.py.
Publish index.html in TON Sites only after independent on-chain verification.
Снимок содержит реальные данные TON API и рыночных источников. История сделок догружается постепенно; полнота отражена в data/snapshot.json.
Only native TON swap pairs supported. Locks, staking and custom project NFT badges are configured through project.json and verified against TonAPI.
Workflow update.yml обновляет данные при изменениях исходников и ручном запуске. Подключение к общему Cloudflare-планировщику не подтверждено.

Foundation version: 1.3.0. Holders show 10, expandable to top 20.
`project.json` is the per-project specification. Contract/pool/precision changes require regenerating from the factory; do not reuse another token's snapshot.
Run `python3 build.py` for an atomic bundle and `build/report.json` size report.
No external fonts, scripts or images are needed to render the saved page. Fresh data checks and manual wallet lookups require network access.
Cloudflare dispatch registration and GitHub repository access remain separate deployment steps. No credentials go into HTML.

Баннер и флаг: предоставленный пользователем image(20261126-172018).png; оба встроены в HTML.
Исходная версия шаблона: 65780137fa12eda7500f48d29c5b261411305274.
Публикация в TON Storage выполняется отдельно через @ResiStorageBot.
