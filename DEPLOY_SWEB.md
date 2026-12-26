# nonograph на mishagordeev.com/reports: что проверено и что нужно

Документ форка: здесь только развёртывание. Описание движка — в `README.md`
(английский, из upstream) и `README.ru.md`; как проект числится в базе «Луна» —
`02_Projects/README.md`.

**Короткий ответ (26.12.2026): на виртуальном хостинге sweb nonograph не работает.**
Не из-за настроек, а потому что хостинг запрещает два обязательных для Rocket
условия: процесс не может слушать TCP-порт, до которого дотягивается Apache
(локальные соединения отклоняются), и Apache не даёт проксировать подпуть
через `.htaccess` (`[P]` → 403). Динамика на shared живёт только внутри Apache
(PHP, Python через mod_wsgi). Поэтому `/reports` на `mishagordeev.com` — это
VPS (раздел «Путь A»), а не shared. Ниже доказательства, снятые командами
26.12.2026, и что осталось сделать.

## Что Миша сделал (проверено 26.12.2026)

- **Форк есть:** `github.com/mishagordeev/nonograph` (создан 26.12.2026 07:50 UTC,
  `main` = `555cfb7`, тот же коммит, что `du82/nonograph`). `git push --dry-run
  origin main` из папки `02_Projects/Web/nonograph` проходит, доступ к форку есть.
- **SSH-оболочка включена:** `ssh -i ~/.ssh/sweb_deploy onitselfgm@77.222.40.251`
  отвечает (`uname -a`: Gentoo, `glibc 2.21`), до этого было `This account is
  currently not available`. Ключ `~/.ssh/sweb_deploy` рабочий.
- **Домен:** NS `mishagordeev.com` — `ns1/ns2.spaceweb.ru`, `ns3/ns4.spaceweb.pro`;
  A-запись = `77.222.40.251` (тот же IP, что `vtt.poison.press`). Сайт
  `mishagordeev.com` — заглушка Poison Press: `index.html`, `.htaccess`, `README.md`
  в `~/mishagordeev/public_html`; наружу отвечает nginx 1.31.9 → Apache,
  `http` и `https` `/` → 200.
- **GitHub Actions в форке ни разу не запускались** (`actions/runs` → `total_count: 0`):
  у форков workflow выключены, пока владелец не включит их вкладкой Actions.

## Почему `/reports` на shared не поднять (проверки 26.12.2026)

| что проверял | как | результат |
| --- | --- | --- |
| проксирование подпути Apache | `~/mishagordeev/public_html/reports-probe/.htaccess`: `RewriteRule ^(.*)$ http://127.0.0.1:18337/$1 [P,L]` | **403 Forbidden** (страница sweb); `mod_rewrite` при этом жив: `RewriteRule ^static$ target.txt [L]` → 200 |
| свой TCP-процесс | python-сервер на `127.0.0.1`/`0.0.0.0`, в `/proc/net/tcp` есть `LISTEN` | `curl`, `socket.connect()` из того же процесса → **Connection refused**; сокет виден в LISTEN, но соединение не устанавливается (unix-сокеты, наоборот, работают) |
| то же из PHP (Apache) | `zz-probe.php`: `fsockopen`, `file_get_contents`, `curl` на `127.0.0.1:18340` | **Connection refused** все три способа, `PHP 8.5.14` работает |
| готовый бинарник upstream | скачал `nonograph-v0.5.10-x86_64-unknown-linux-gnu.tar.gz` на хостинг | `GLIBC_2.27' not found`, `GLIBC_2.29' not found` — на хосте **glibc 2.21** |
| сборка/автозапуск на хосте | `which gcc cargo rustc docker`, `crontab -l`, лимиты sweb | gcc/cargo/rustc нет; `crontab` из shell не работает (`/var/spool/cron` недоступен); 128 МБ RAM и 50 % CPU на 10 с на процесс (CPU-сборку убьют) |

Следствие: Cloudflare Tunnel (прежний «Путь B») на shared тоже не спасёт —
туннелю некуда подключаться (`127.0.0.1:8009` отвечает Connection refused), а
именованный туннель на свой домен вообще требует зоны в Cloudflare (сейчас
зона на NS sweb, `luna.mishagordeev.com` тоже указывает на 77.222.40.251).

## Что на shared работает (для полноты картины)

PHP 8.5.14 и Python 3.11 через mod_wsgi — то есть только код внутри Apache.
Пример на этом же аккаунте: `vtt.poison.press` (`~/vtt_poison_press/public_html`,
`api.wsgi`) → 200; бэкенд VTT для этого портирован на Python целиком.
Nonograph — один бинарник Rocket, ему нужен свой порт; порта нет — нет и выкладки.

## Путь A — VPS SpaceWeb (единственный рабочий)

1. Панель SpaceWeb → **VPS**: Ubuntu 24.04 LTS, 1 vCPU, 1–2 ГБ RAM, 10 ГБ NVMe.
2. На сервере: `apt-get update && apt-get install -y git docker.io docker-compose-v2`
   (или без Docker: `apt-get install -y cargo pkg-config libssl-dev build-essential`),
   `git clone https://github.com/mishagordeev/nonograph /root/nonograph`.
3. Запуск без Docker (Rocket слушает `127.0.0.1:8009`, наружу — nginx):
   - в `/root/nonograph/Config.toml`: `onion_url = ""`, `[cache] max_cache_size_mb = 32`;
   - `cargo build --release` → бинарник `target/release/nonograph`, рядом обязательны
     `Config.toml`, `Strings.toml`, `templates/`, `content/` (читаются из текущего каталога);
   - юнит `nonograph.service`: `WorkingDirectory=/root/nonograph`,
     `ExecStart=/root/nonograph/nonograph`, `Restart=always`, `User=nonograph`;
   - либо Docker-путь upstream: `cd /root/nonograph && docker compose up -d`
     (Dockerfile поднимает ещё и Tor — для `.onion`-зеркала, для обычного сайта не нужен).
4. Домен: в панели SpaceWeb A-запись `mishagordeev.com` и `www` → IP VPS
   (если переносим основной сайт целиком) — тогда nginx на VPS отдаёт статику
   заглушки из `~/mishagordeev/public_html` и `/reports` → `http://127.0.0.1:8009`.
   SSL — Let's Encrypt (`certbot --nginx`).
5. **`/reports` — это подпуть, а nonograph о нём не знает.** В шаблонах и коде
   абсолютные пути от корня: `home.html` (`action="/api/page/create"`, `/markup`,
   `/legal`, `/`), `post.html` (`/`, `/legal`, `/api`, `/nojs/{{post_id}}`),
   `404.html`, `src/api.rs` (редиректы `/?error=…`, `/{post_id}`, форма в `/api`),
   `src/main.rs` (`href="/nojs/{id}"`, `url` = `/{id}`). Поэтому:
   - **просто и без правок кода** — отдельный поддомен (`write.mishagordeev.com`),
     nonograph монтируется в корень: `location / { proxy_pass http://127.0.0.1:8009; }`;
   - **ровно `/reports`** — в форке добавляется `[server] base_path = "/reports"`:
     `rocket.mount(base, routes![…])` и `catchers![…]` с тем же префиксом, префикс
     в перечисленных ссылках/редиректах (`home.html`, `post.html`, `404.html`,
     `api.rs`, `main.rs`), в nginx — `location /reports/ { proxy_pass http://127.0.0.1:8009/; }`.
     Это правка Rust, проверить её можно только `cargo test` (на VPS или в
     GitHub Actions форка — для этого в форке нужно включить Actions).
6. Проверка: `curl -sI https://<адрес>/` → 200 (или `/reports/` → 200), затем открыть
   в браузере, опубликовать тестовую страницу и посмотреть, что ссылка вида
   `/<id>` (или `/reports/<id>`) открывается.

## Что нужно от Миши (на 26.12.2026)

- Заказать VPS SpaceWeb (Ubuntu 24.04 LTS, 1 vCPU, 1–2 ГБ RAM) и дать IP — без него
  `/reports` негде запустить: на shared запрещены и порт, и прокси Apache.
- Решить, что вешаем на VPS: весь `mishagordeev.com` (тогда `/reports` — подпуть,
  нужна правка `base_path` в форке) или поддомен `write.mishagordeev.com`
  (без правок кода, работает сразу).
- В форке `mishagordeev/nonograph` → вкладка **Actions** → включить workflow,
  чтобы сборка и `cargo test` шли в CI (сейчас у форка 0 запусков).
- `content/legal.md` — заглушка upstream («You should replace this placeholder
  page…»): перед публичным запуском нужна своя политика.

## Путь C — если VPS не будет

Перенести серверную часть на Python WSGI (так уже сделано для VTT: `python/` +
`api.wsgi` в `~/vtt_poison_press/public_html`, и он живой). Для nonograph это
переписывание: парсер Markdown/Telegraph-совместимой разметки (~178 КБ Rust),
архиватор, каптча, кэш страниц, CSRF. Это работа не на один прогон и не
«настройка хостинга»; держу как крайний вариант, а не как план.

