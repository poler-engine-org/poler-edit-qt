# POLER Edit — Суверенний Текстовий Редактор & Trit-Silicon AI-IDE

Офіційний репозиторій дистрибуції та документації комерційного програмного забезпечення **POLER Suite / POLER Edit v1.0.0** (`poler-edit` + `poler-edit-core` + `poler-engine`).

**POLER Edit** — високопродуктивний текстовий редактор та AI-IDE нового покоління з Kate-подібним інтерфейсом (Qt6 Widgets) поверх автономного суверенного ядра **`poler-edit-core`** на Rust (Zero-Copy Piece-Table поверх `mmap`, науковий обчислювальний модуль та апаратний шар Trit-Silicon).

- **Швидкість:** відкриває файли 1–10 ГБ (20+ млн рядків) за ~0.05 с.
- **Мінімальне споживання RAM:** фіксовано 20–40 МБ оперативної пам'яті незалежно від обсягу файлу.
- **Суверенний «Калькулятор Всього»:** вбудований науковий рушій обчислень (астродинаміка Schlyter/NOAA, константи СІ-2019, СЛАУ, матричні експоненти Паде, поліноми Дюрана–Кернера, LogProb, квантово-хімічні формули та стехіометрія) з підтримкою CLI (`--calc`, `=`) та JSON-RPC.
- **Trit-Silicon Hardware Substrate:** трійкові операції `𝕋={-1, 0, +1}` без FPU, проективна щільність `[N:D]` в $\mathbb{R}P^1$, упакування 5 тритів/байт (`pack5`).
- **AI-Native MCP Server:** вбудований протокол Model Context Protocol (`poler-edit-core --mcp`) із 16 інструментами (включаючи `poler_calc`) для Claude Code, Cursor, Antigravity та автономних агентів.
- **Live AI-Bridge:** локальний двонаправлений міст між GUI та зовнішніми процесами; автоматична трансляція правок без перевідкриття файлів.
- **Троїчний баланс дужок $\mathbb{T}=0$:** миттєва верифікація збалансованості дужок та автоматичний захисний відкат некоректних змін коду.
- **Універсальний Outline & CSR Граф:** динамічний витяг функцій, структур, класів та заголовків H1..H6; граф викликів на базі CSR із витратою всього 0.2 Б/зв'язок.
- **Search Engine v2:** фоновий SIMD-пошук as-you-type з каузальним розрахунком значущості $\varepsilon$ та резонансу $R(t)$.
- **POLER-DB (`t5a`), плаваючі вікна нод та `FREEZE`/`HYDRATE`:** zero-copy `mmap`-індексація `.t5db`/`.assoc.t5a`, плаваючі закріплювані вікна нод поверх усього GUI (`Ctrl+Shift+D`), фовеальний фокус скролінгу, міграція шардів `Кеш ↔ Диск (.tar.poler)` та вбудований термінал `F4` із командами БД (`db cache`, `db find`, `db freeze`, `db hydrate`).
- **100% приватність:** редактор працює повністю автономно й офлайн, без трекерів і передачі даних на зовнішні сервери.

---

## 🚀 Завантаження та Встановлення (Реліз v1.0.0)

Офіційні готові до роботи бінарні збірки публікуються у розділі [**Releases**](https://github.com/poler-engine-org/poler-edit-qt/releases/tag/v1.0.0):

### 🐧 Linux (x86_64)
- **Debian / Ubuntu / Mint (`.deb` пакет, рекомендовано):** [`poler-suite_1.0.0_amd64.deb`](https://github.com/poler-engine-org/poler-edit-qt/releases/download/v1.0.0/poler-suite_1.0.0_amd64.deb)
  ```bash
  sudo apt install ./poler-suite_1.0.0_amd64.deb
  ```
- **Портативний архів (`.tar.zst`):** [`POLER-v1.0.0-linux-x86_64.tar.zst`](https://github.com/poler-engine-org/poler-edit-qt/releases/download/v1.0.0/POLER-v1.0.0-linux-x86_64.tar.zst)
  ```bash
  tar --zstd -xf POLER-v1.0.0-linux-x86_64.tar.zst
  cd POLER-v1.0.0-linux-x86_64
  ./bin/poler-edit [файл_будь_якого_розміру]
  ```
- **Перевірка цілісності:** [`SHA256SUMS`](https://github.com/poler-engine-org/poler-edit-qt/releases/download/v1.0.0/SHA256SUMS) · [Детальна інструкція користувача](docs/MANUAL.md)

### 🪟 Windows (x86_64, попередній реліз v0.4.1)
- **Автоустановник (GUI Setup в 1 клік, рекомендовано):** [`POLER-Edit-Setup-x64.exe`](https://github.com/poler-engine-org/poler-edit-qt/releases/download/v0.4.1/POLER-Edit-Setup-x64.exe)
- **Портативний архів (без встановлення):** [`poler-edit-windows-x86_64.zip`](https://github.com/poler-engine-org/poler-edit-qt/releases/download/v0.4.1/poler-edit-windows-x86_64.zip)
- *Усі системні бібліотеки Qt6 та MSVC CRT (`vcruntime140*.dll`, `msvcp140*.dll`) вже вбудовані в пакет — редактор запускається одразу без чорного вікна консолі та без потреби окремо встановлювати `vc_redist.x64.exe`.*

---

## 🤖 Використання з ІІ-Агентами (MCP Сервер)

Для підключення POLER Edit до Claude Desktop, Cursor або Antigravity додайте конфігурацію MCP:

```json
{
  "mcpServers": {
    "poler-edit": {
      "command": "poler-edit-core",
      "args": ["--mcp"]
    }
  }
}
```

Або запустіть у терміналі редактора (клавіша `F4`):
```bash
poler-edit-core --silicon-info
poler-edit-core --calc "0.5 A * 220 ohm"
poler-edit-core = "solve x^2 - 4 = 0"
poler-edit-core --exec '{"id":1,"cmd":"calc","expr":"moon_illum(2024,4,8,18.35)"}'
poler-edit-core --exec '{"id":2,"cmd":"outline","path":"src/main.rs"}'
```

---

## 💳 Ліцензування та Придбання

- **15-Day Free Trial:** Кожен завантажений дистрибутив містить повнофункціональний безкоштовний ознайомлювальний період 15 днів без обмежень розміру файлів.
- **POLER Edit Pro:** Після завершення пробного періоду потрібна активація криптографічним ключем Ed25519 (формат `PE1-...`).
- **Офіційна вітрина та оплата:** Придбати ліцензію онлайн через захищений шлюз LiqPay (ПриватБанк) можна на офіційному сайті:  
  👉 **[https://poler-engine-org.github.io/poler-edit-qt/](https://poler-engine-org.github.io/poler-edit-qt/)**
- **Публічна оферта та повернення коштів:** [Публічний договір-оферта](https://poler-engine-org.github.io/poler-edit-qt/oferta.html)

---

## ⌨️ Керування

| Дія | Клавіші |
|---|---|
| Живий пошук (as-you-type) | `Ctrl+F` |
| Наступний / попередній збіг | `F3` / `Shift+F3` (`Enter` / `Shift+Enter`) |
| Відкрити / Зберегти | `Ctrl+O` / `Ctrl+S` |
| Скасувати / Повернути | `Ctrl+Z` / `Ctrl+Y` |
| vi-командний рядок | `:` або `Ctrl+:` (`:w`, `:q`, `:wq`, `:q!`, `:123`) |
| Масштаб шрифту | `Ctrl` + колесо миші, `Ctrl+=` / `Ctrl+-` |
| Активація ліцензійного ключа | Довідка → Активувати POLER Edit Pro |

---

## 🏛️ Юридична інформація та реквізити

- **Розробник та правовласник:** ФОП Коток Віталій Володимирович (POLER Systems)
- **ЄДРПОУ / РНОКПП:** 3581104355
- **Основний КВЕД:** 62.01 Комп'ютерне програмування
- **Юридична адреса:** Україна, 84100, Донецька обл., м. Святогірськ, вул. Привокзальна, буд. 4, кв. 11
- **Адреса для кореспонденції:** Україна, 67555, Одеська обл., Одеський р-н, с. Сичавка, вул. Сергія Сузанського, буд. 69
- **Електронна пошта:** vitalik19992403@gmail.com
- **Телефон підтримки:** +380992383879
- **Поточний рахунок ФОП:** UA743052990000026009023911879 в АТ КБ «ПРИВАТБАНК»
