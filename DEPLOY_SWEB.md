# nonograph на sweb.ru: что нужно и как выкладывать

Документ форка: здесь только то, что касается развёртывания на хостинге sweb.ru
(SpaceWeb). Описание самого движка — в `README.md` (английский, из upstream)
и `README.ru.md`; как проект числится в базе «Луна» — `02_Projects/README.md`.

## Что это за приложение (проверено по репозиторию 26.12.2026)

- Nonograph v0.5.11 — один Rust-бинарник на Rocket 0.5, слушает порт **8009**
  (`[server]` в `Config.toml`: `address = "127.0.0.1"`, `port = 8009`,
  порт можно переопределить `ROCKET_PORT`).
- Рядом с бинарником обязательны `Config.toml`, `Strings.toml`, `templates/`
  и каталог `content/` (страницы в Markdown; в git лежат только четыре
  заглушки `about.md`, `api.md`, `legal.md`, `markup.md`, остальное пишется
  в рантайме и в `.gitignore`). `Config.toml` читается из текущего каталога,
  других путей в коде нет.
- Штатные способы запуска upstream: Docker (`docker compose up -d` или `make up`),
  либо `./run` на Debian (systemd + Tor hidden service). Tor нужен только для
  `.onion`-зеркала; для обычного сайта он не требуется.
- CI upstream: `tests.yml` (`cargo test`), `release.yml` (бинарники под
  Linux/macOS/Windows по GitHub Release), `docker-publish.yml` (образ в ghcr).
- `[cache] max_cache_size_mb = 128` по умолчанию — на shared-хостинге это
  совпадёт со всем лимитом памяти на процесс, значение надо уменьшить (см. ниже).

## Состояние форка

- В папке клон upstream `main` на `555cfb7` (26.12.2026): 53 файла,
  `git fsck` чист, рабочее дерево чистое.
- `upstream` → `https://github.com/du82/nonograph`, `origin` →
  `https://github.com/mishagordeev/nonograph`. Форка на GitHub на 26.12.2026
  ещё нет (`git ls-remote` отвечает `Repository not found`): сначала кнопка
  **Fork** в `du82/nonograph`, потом `git push -u origin main`.
- Обновления с upstream: `git fetch upstream && git merge upstream/main`.
- Папка исключена в `.gitignore` базы «Луна» — у неё свой `.git`, в
  родительский репозиторий её файлы не попадают (как `vtt/` и `Cozy Shelter/`).

## Что даёт sweb.ru и чего не даёт

Виртуальный (shared) хостинг SpaceWeb: PHP 8.5, MySQL/PostgreSQL, Perl,
Python (mod_wsgi), Ruby, SSH и cron. **Node.js и Docker нет, systemd нет.**
Лимиты (база знаний SpaceWeb, статьи 17 и 18; уже описаны в
`02_Projects/Poison_Press/vtt/HOSTING.md`):

- 128 МБ RAM на пользовательский процесс (256 МБ на «мощных» тарифах);
- CPU больше 10 % за 30 с или 50 % за 10 с — процесс убивают принудительно;
- 120 процессорных минут в сутки на части тарифов;
- упавший процесс никто не поднимет — только `cron @reboot` и ручной запуск.

Проверено 26.12.2026: SSH-оболочка на аккаунте `onitselfgm@77.222.40.251`
выключена — `ssh` отвечает `This account is currently not available`.
Пока её не включат в панели SpaceWeb, ни `scp`, ни запустить процесс
на хостинге нельзя (та же остановка была 01.11.2026).

## Путь A — VPS SpaceWeb (рекомендуемый)

Единственный путь, где nonograph работает штатно: долгоживущий процесс на
своём порту, перезапуск через systemd, обычный HTTPS. Пошаговый цикл VPS
(образ Ubuntu 24.04 LTS, ключи деплоя, nginx + certbot, откат) уже описан
для VTT: `02_Projects/Poison_Press/vtt/HOSTING.md`, раздел «Основной путь».

1. Панель SpaceWeb → **VPS**: Ubuntu 24.04 LTS, 1 vCPU, 1–2 ГБ RAM, 10 ГБ NVMe.
2. На сервере: `git clone https://github.com/mishagordeev/nonograph /root/nonograph`.
3. Вариант с Docker (как у upstream): `cd /root/nonograph && docker compose up -d`
   (Dockerfile собирает бинарник и поднимает Tor; базовый образ debian bookworm-slim).
   Вариант без Docker: `apt install -y pkg-config libssl-dev build-essential`,
   `cargo build --release`, рядом `Config.toml` (оставить `127.0.0.1` и
   проксировать через nginx или поменять на `0.0.0.0`), systemd-юнит,
   `WorkingDirectory=/root/nonograph`, рядом `templates/`, `content/`.
4. Домен: зона `mishagordeev.com` с 23.12.2026 снова на NS sweb
   (`ns1/ns2.spaceweb.ru`), поэтому A-запись поддомена (`nonograph` или `write`)
   заводится в панели SpaceWeb → IP VPS. SSL — Let's Encrypt на сервере (certbot).
5. Проверка: `curl -sI https://<поддомен>/` → 200, затем открыть корень в браузере
   и опубликовать тестовую страницу.

## Путь B — shared-хостинг без VPS (бинарник + туннель Cloudflare)

Бинарник в домашнем каталоге держать разрешено (так в `HOSTING.md` для VTT),
но порт 8009 наружу на shared не открыть: только исходящий туннель Cloudflare.

1. **Собрать бинарник `x86_64-unknown-linux-gnu` не на хостинге** (на shared
   CPU-лимит убьёт сборку). На этой рабочей машине Rust нет (`cargo` не найден)
   и Docker нет, поэтому варианты: job в GitHub Actions форка (по образцу
   `release.yml`: `ubuntu-latest`, `cargo build --release --target
   x86_64-unknown-linux-gnu`), либо сборка в Linux/WSL на другой машине.
2. Включить SSH-оболочку в панели SpaceWeb (сейчас выключена, см. выше).
3. `mkdir -p ~/nonograph/content` и залить `scp` бинарник, `Config.toml`,
   `Strings.toml`, `templates/`, `robots.txt`, `icon.png`, `content/`.
4. В `~/nonograph/Config.toml`: `[cache] max_cache_size_mb` → `32` (лимит
   128 МБ на процесс), `[server] address = "127.0.0.1"`, `port = 8009`,
   `onion_url = ""`.
5. Запуск и проверка:
   ```bash
   cd ~/nonograph && nohup ./nonograph > nonograph.log 2>&1 &
   curl -sI http://127.0.0.1:8009/
   ```
6. Наружу — `cloudflared` (как панель Луны и стол VTT):
   ```bash
   nohup ~/bin/cloudflared tunnel --url http://127.0.0.1:8009 > ~/nonograph/tunnel.log 2>&1 &
   ```
   Даёт случайный адрес `*.trycloudflare.com`. Именованный туннель на свой
   поддомен требует, чтобы зона домена была в Cloudflare, а `mishagordeev.com`
   сейчас на NS sweb — значит либо отдельный домен в Cloudflare, либо путь A.
7. Автозапуск после перезагрузки — `crontab -e`:
   ```cron
   @reboot cd $HOME/nonograph && nohup ./nonograph >> nonograph.log 2>&1 &
   @reboot sleep 15 && nohup $HOME/bin/cloudflared tunnel --url http://127.0.0.1:8009 >> tunnel.log 2>&1 &
   ```
8. Проверить на аккаунте: `free -m`, `ulimit -a` и что процесс не убивается
   лимитами SpaceWeb, когда в него пишут.

## Что нужно от Миши (на 26.12.2026)

- Решить, какой путь берём: VPS SpaceWeb (A) или shared + туннель (B).
- Создать форк на GitHub (кнопка **Fork** в `du82/nonograph`): `origin` уже
  указывает на `github.com/mishagordeev/nonograph`, после форка — `git push -u origin main`.
- Для пути B — включить SSH-доступ в панели SpaceWeb.
- Для пути A — IP VPS и поддомен (например `write.mishagordeev.com`), куда
  вести A-запись в панели SpaceWeb.
- `content/legal.md` — заглушка upstream («You should replace this placeholder
  page…»): перед публичным запуском нужна своя политика.
