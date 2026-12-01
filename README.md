```text
 __  __ _   _ ___       __  __ _   _ _   _____ ___ ____  _     ___ _____ ____
 \ \/ /| | | |_ _|     |  \/  | | | | | |_   _|_ _|  _ \| |   |_ _| ____|  _ \
  \  / | | | || | _____| |\/| | | | | |   | |  | || |_) | |    | ||  _| | |_) |
  /  \ | |_| || ||_____| |  | | |_| | |___| |  | ||  __/| |___ | || |___|  _ <
 /_/\_\ \___/|___|     |_|  |_|\___/|_____|_| |___|_|   |_____|___|_____|_| \_\
```

# 3X-UI Traffic Multiplier (xui-mult)

[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](LICENSE)
[![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-3776AB.svg)](https://www.python.org/)
[![3X-UI v3.8.5](https://img.shields.io/badge/3X--UI-v3.8.5-2ea44f.svg)](https://github.com/MHSanaei/3x-ui/releases/tag/v3.8.5)
![Version v3.0.0](https://img.shields.io/badge/version-v3.0.0-informational.svg)
[![SQLite + PostgreSQL](https://img.shields.io/badge/database-SQLite+%2B+PostgreSQL-336791.svg)](#postgresql)

**English** · [فارسی](#فارسی)

## Overview

`xui-mult` is a lightweight daemon and CLI that applies one **panel-wide** traffic multiplier to 3X-UI.
Set `1.2` once and every client attached to any inbound, including clients added later, pays 1.2× their
traffic. There is no per-user or per-inbound setup.

**Why panel-wide, not per-inbound?** 3X-UI keeps a single traffic counter per client email across all
inbounds (Xray only reports `user>>>EMAIL` totals). When the same clients sit on several tunnel inbounds —
the usual setup — a “multiplier on inbound #2” silently billed **all** of that client’s traffic. v3 makes
that honest: one multiplier for the panel.

It works with both panel databases, **SQLite and PostgreSQL**, and a tick stays in the millisecond range
with thousands of clients.

## Quick installation

Run as root on the panel server.

**Step 1: Back up your current database (recommended)**

```bash
cp /etc/x-ui/x-ui.db /root/x-ui.db.bak                       # SQLite panel
pg_dump "$XUI_DB_DSN" > /root/x-ui.pg.bak                     # PostgreSQL panel (DSN: see below)
```

**Step 2: Run the installer**

```bash
bash <(curl -Ls https://raw.githubusercontent.com/mahdizo3181/-3x-ui-multiplier/main/dist/install.sh)
```

The installer detects whether the panel uses SQLite or PostgreSQL. For PostgreSQL it also installs the
Python driver (`python3-psycopg2`) and checks the connection before starting anything. The menu opens when
it finishes. Running the installer again upgrades in place and keeps your settings.

Upgrading from v2: an old `inbounds` map in `/etc/xui-mult/config.json` is migrated automatically — the
**highest** configured inbound multiplier becomes the panel multiplier.

## Usage

Run `xui-mult` to open the dashboard:

```text
╭─ xui-mult v3.0.0 ────────────────────────────────────────────────────────╮
│ Panel-wide traffic multiplier for 3X-UI                                  │
├──────────────────────────────────────────────────────────────────────────┤
│ Service      ● running              Last tick    3s ago                  │
│ Multiplier   1.20x                  Extra billed +2.46 GB since start    │
│ Database     PostgreSQL · 12 ms/tick · 917 clients                       │
├──────────────────────────────────────────────────────────────────────────┤
│  1  Set / edit panel multiplier                                          │
│  2  Show multiplier & clients                                            │
│  3  Remove multiplier (back to 1.00x)                                    │
│  4  Service status & logs                                                │
│  5  Uninstall xui-mult                                                   │
│  0  Exit                                                                 │
╰──────────────────────────────────────────────────────────────────────────╯
```

| Command | What it does |
|---|---|
| `xui-mult set <multiplier>` | Set or change the panel multiplier (above 1.0, up to 10.0) |
| `xui-mult list` | Panel multiplier, active/total clients, inbound count, extra billed |
| `xui-mult remove` | Turn the multiplier off (back to 1.0×; usage already billed stays) |
| `xui-mult status` | Health check; exit code 1 on problems |
| `xui-mult db` | Which database is used (and a connection test); `db set <file or DSN>` pins one, `db auto` follows the panel |
| `xui-mult logs [-f] [-n N]` | Service logs, including every tick's billing |
| `xui-mult uninstall [--purge]` | Stop the service, drop the ledger, remove the install (`--purge` also deletes `/etc/xui-mult`) |

```bash
xui-mult set 1.2         # whole panel pays 1.2x from now on
xui-mult list            # multiplier, clients, extra billed
xui-mult remove          # back to 1.0x
xui-mult status          # health check
xui-mult logs -f         # live billing
xui-mult uninstall       # remove the service (keeps settings unless --purge)
```

## PostgreSQL

Nothing to configure. 3X-UI stores its database settings in its service's env file (`/etc/default/x-ui` on
Debian/Ubuntu, `/etc/sysconfig/x-ui` on RHEL, `/etc/conf.d/x-ui` on Arch):

```ini
XUI_DB_TYPE=postgres
XUI_DB_DSN=postgres://xui:password@127.0.0.1:5432/xui?sslmode=disable
```

xui-mult reads the same file **on every tick**, so it connects with the panel's own credentials and follows
the panel if you migrate it from SQLite to PostgreSQL (`x-ui migrate-db`), with no restart. The DSN may be
a `postgres://` URL or `host=… user=… dbname=…` pairs. Its password is never printed or logged.

To use something else (a different host, a read-through account), pin it:

```bash
xui-mult db set 'postgres://user:pass@db.internal:5432/xui?sslmode=require'   # tested before it is saved
xui-mult db auto                                                              # follow the panel again
```

A pinned DSN is stored in `/etc/xui-mult/config.json` (mode 600, root only). `XUI_MULT_DB=<file or DSN>` in
the service's environment overrides both.

**Driver.** SQLite needs only the Python standard library. PostgreSQL needs `psycopg2` (or `psycopg` 3),
which the installer adds with `apt`, `dnf`, `yum` or `pacman` (`python3-psycopg2` / `python-psycopg2`).

**Safe next to the panel.** Billing rows are locked with `SELECT … FOR UPDATE SKIP LOCKED`. The panel's own
`up = up + ?` simply waits the few milliseconds we hold a row, while we never wait on a row the panel holds,
so there is no lock cycle and no deadlock. A PostgreSQL advisory lock makes the daemon and a CLI command take
turns; `lock_timeout` is 5 s and `idle_in_transaction_session_timeout` 60 s, so a stalled xui-mult can never
hold the panel's rows. The connection is re-opened by itself after a PostgreSQL restart.

## How it works

```mermaid
flowchart LR
    P["Panel multiplier<br/>e.g. 1.2"] --> X["xui-mult<br/>every 7 s"]
    C["clients with any<br/>inbound attachment"] --> X
    T[("client_traffics<br/>up / down")] -- "new traffic Δ" --> X
    X -- "+ ⌊Δ × (k − 1)⌋<br/>same row, atomic" --> T
    T -- "quota · expiry" --> UI["3X-UI's own<br/>enforcement"]
```

- **Membership:** every 7 s the daemon reads every client that has at least one `client_inbounds` row, so new
  clients are picked up automatically.
- **Billing:** `extra = ⌊Δ × (k − 1)⌋`, where `Δ` is the traffic since the last tick. It is added to the
  client's own traffic row, and 3X-UI's normal quota and expiry checks do the rest. No panel API calls,
  no token.
- **Atomic:** each tick that has something to bill is one transaction. It uses the panel's own
  `up = MIN(up + ?, max)` update and advances a high-water-mark ledger (`xui_mult_ledger`) in the same
  commit. It can't race the panel, bills nothing twice, and a crash rolls the whole tick back.
- **Counters that go down:** a reset, a renewal, the API's `updateTraffic`, a restored backup: the new value is
  followed and nothing is billed for it.
- **Counters that jump up:** a counter that grows faster than `max_mbps` (default 1000 Mbit/s per client and
  direction) was rewritten, not used: followed, not billed, and logged as a warning.
- **One counter per client:** 3X-UI cannot split usage by inbound. The panel multiplier therefore applies to
  each client's total traffic. `xui-mult list` states this explicitly.

## Requirements

- Linux with systemd, root access.
- 3X-UI **v3.8.5** on **SQLite or PostgreSQL**.
- Python 3.9+ (the installer installs it if missing); for PostgreSQL also `python3-psycopg2` (the installer
  installs it).

## Testing

```bash
bash preflight.sh                  # unit, edge-case + scale tests on SQLite and PostgreSQL, build, installer == tested source
bash preflight.sh --bench          # tick time / statements / memory against client count
bash preflight.sh --real-panel     # end to end against a real v3.8.5 panel, on SQLite and on PostgreSQL
bash preflight.sh --db <file|DSN>  # compatibility of your own database (SQLite: on a copy; PostgreSQL: read-only)
```

## Uninstall

```bash
bash <(curl -Ls https://raw.githubusercontent.com/mahdizo3181/-3x-ui-multiplier/main/dist/install.sh) uninstall
```

This removes the service and the ledger table (from SQLite or PostgreSQL, whichever the panel uses).
Clients and the usage already billed are not touched, and settings stay in `/etc/xui-mult`.

---

## فارسی

<div dir="rtl" align="right">

<h3 align="right">معرفی</h3>

<p dir="rtl" align="right"><b>xui-mult</b> یک سرویس و ابزار خط فرمان سبک برای پنل 3X-UI است که <b>یک ضریب سراسری</b> روی کل پنل می‌گذارد. با ضریب ۱٫۲، همه‌ی کلاینت‌هایی که به هر اینباندی وصل‌اند، حتی کلاینت‌هایی که بعداً اضافه می‌شوند، ۱٫۲ برابر مصرفشان حساب می‌شوند. نیازی به تنظیم جداگانه برای هر کاربر یا هر اینباند نیست.</p>

<p dir="rtl" align="right"><b>چرا سراسری، نه per-inbound؟</b> 3X-UI برای هر ایمیل کلاینت فقط یک شمارنده‌ی ترافیک دارد (Xray فقط مجموع <code dir="ltr">user&gt;&gt;&gt;EMAIL</code> را می‌دهد). وقتی همان کلاینت‌ها روی چند اینباند تانل هستند — ست‌آپ معمول — «ضریب روی اینباند #۲» عملاً کل ترافیک همان کاربر را ضریب می‌زد. نسخه‌ی ۳ این را صادقانه کرده: یک ضریب برای کل پنل.</p>

<h3 align="right">نصب</h3>

<p dir="rtl" align="right">هر دو گام را روی سرور پنل و با کاربر root اجرا کنید.</p>

<p dir="rtl" align="right"><b>گام ۱: پشتیبان‌گیری از دیتابیس فعلی (پیشنهادی)</b></p>

</div>

```bash
cp /etc/x-ui/x-ui.db /root/x-ui.db.bak
```

<div dir="rtl" align="right">

<p dir="rtl" align="right"><b>گام ۲: اجرای نصب‌کننده</b></p>

</div>

```bash
bash <(curl -Ls https://raw.githubusercontent.com/mahdizo3181/-3x-ui-multiplier/main/dist/install.sh)
```

<div dir="rtl" align="right">

<p dir="rtl" align="right">پس از نصب، منوی برنامه خودکار باز می‌شود. پیش‌نیازها: لینوکس با systemd، پایتون ۳٫۹ یا بالاتر، و 3X-UI نسخه‌ی v3.8.5 روی SQLite <b>یا PostgreSQL</b>.</p>

<p dir="rtl" align="right">اگر از v2 ارتقا می‌دهید، نقشه‌ی قدیمی <code dir="ltr">inbounds</code> در کانفیگ به‌صورت خودکار مهاجرت می‌شود و بالاترین ضریب قبلی به ضریب سراسری پنل تبدیل می‌شود.</p>

<h3 align="right">پشتیبانی از PostgreSQL</h3>

<p dir="rtl" align="right">نیازی به تنظیم نیست. نصب‌کننده نوع دیتابیس پنل را از فایل تنظیمات سرویس خودش (<code dir="ltr">/etc/default/x-ui</code> یا <code dir="ltr">/etc/sysconfig/x-ui</code> یا <code dir="ltr">/etc/conf.d/x-ui</code>، مقدارهای <code dir="ltr">XUI_DB_TYPE</code> و <code dir="ltr">XUI_DB_DSN</code>) تشخیص می‌دهد، درایور پایتون (<code dir="ltr">python3-psycopg2</code>) را نصب می‌کند و پیش از راه‌اندازی اتصال را آزمایش می‌کند. رمز دیتابیس هرگز چاپ یا لاگ نمی‌شود. برای اتصال دلخواه: <code dir="ltr">xui-mult db set 'postgres://…'</code> و برای برگشت: <code dir="ltr">xui-mult db auto</code>.</p>

<h3 align="right">دستورات کاربردی</h3>

</div>

```bash
xui-mult                  # منوی عددی
xui-mult set 1.2          # ضریب ۱٫۲ برای کل پنل
xui-mult list             # ضریب، تعداد کلاینت‌ها و اضافه‌ی صورتحساب‌شده
xui-mult remove           # برگرداندن پنل به ضریب ۱
xui-mult status           # بررسی سلامت سرویس
xui-mult db               # دیتابیس در حال استفاده (SQLite یا PostgreSQL) و آزمایش اتصال
xui-mult logs -f          # لاگ زنده‌ی محاسبه‌ها
xui-mult uninstall        # حذف سرویس (تنظیمات می‌ماند مگر با --purge)
```

<div dir="rtl" align="right">

<h3 align="right">حذف</h3>

</div>

```bash
bash <(curl -Ls https://raw.githubusercontent.com/mahdizo3181/-3x-ui-multiplier/main/dist/install.sh) uninstall
```

<div dir="rtl" align="right">

<p dir="rtl" align="right">سرویس و جدول دفتر حساب حذف می‌شوند. کلاینت‌ها و مصرفِ ثبت‌شده دست نمی‌خورند.</p>

</div>
