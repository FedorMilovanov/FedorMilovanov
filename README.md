# Фёдор Милованов · Fedor Milovanov

**Продуктовый инженер и технический редактор.** Строю продакшн-системы соло, управляя командой ИИ-агентов:
контракты → гейты → доказательная приёмка → живой продакшн.

**AI-native product builder · visual direction.** I guide AI-assisted development, define visual intent,
review design decisions and verify what actually ships — without claiming to hand-code or hand-design every asset.

---

### Портфолио / Portfolio

[Портфолио на сайте](https://fedormilovanov.github.io/portfolio/) · [Portfolio website](https://fedormilovanov.github.io/portfolio/en/)

[Портфолио на русском](https://github.com/FedorMilovanov/Research/blob/main/PORTFOLIO/PORTFOLIO_RU.md) · [Portfolio in English](https://github.com/FedorMilovanov/Research/blob/main/PORTFOLIO/PORTFOLIO_EN.md) · [Аудит и метод проверки](https://github.com/FedorMilovanov/Research/blob/main/PORTFOLIO/AUDIT_RU.md)

**Визуальное направление / Visual direction.** Подбираю визуальный язык под задачу продукта — от академической библиотеки до культурной платформы и коммерческой витрины. Формулирую требования к композиции, типографике и мобильному интерфейсу; сравниваю варианты, отмечаю несогласованность и принимаю итоговую реализацию. Код, изображения и часть дизайн-вариантов создаются при участии ИИ — моя роль в постановке, отборе и контроле качества.

[**5 визуальных кейсов: десктоп + мобильная версия (RU)**](https://fedormilovanov.github.io/portfolio/#visual) · [**Visual direction: 5 live product case studies (EN)**](https://fedormilovanov.github.io/portfolio/en/#visual)

## Что работает прямо сейчас · Live

| Проект | Что это | Стек |
|---|---|---|
| [gospod-bog.ru](https://gospod-bog.ru) | Богословская библиотека: 111 страниц, десять атласов, офлайн-чтение, озвучка в браузере (интеграция открытого vosk-tts + свой слой ударений) | Astro · vanilla JS · ONNX |
| [thelegendarypoet.ru](https://thelegendarypoet.ru) | Редакционный сайт о русской поэзии и собственный API на Worker + D1 | React 19 · TS · Cloudflare |
| [milovicake.ru](https://milovicake.ru) | Коммерческий сайт кондитера: PWA, 14 гео-лендингов, ноль зависимостей | HTML/CSS/JS · Playwright |
| [french.milovicake.ru](https://french.milovicake.ru) | 157 статей о французской кондитерской школе | Astro SSG |
| [YouTube @fedormilovanov](https://www.youtube.com/@fedormilovanov) | Теологический архив: проповеди и разборы за 11+ лет | видео · сообщество |
| [YouTube @TheLegendaryPoet](https://www.youtube.com/@TheLegendaryPoet) | Русская поэзия в музыкальной обработке: музыка, визуал, клипы — с ИИ на каждом этапе | видео · VK · RuTube |
| [@milovanovaibot](https://t.me/milovanovaibot) | Telegram-тренажёр по Первому посланию Петра и Mini App | Python · MongoDB |

## Недавняя проверяемая поставка · Recent verified delivery

**Milovi Cake — December 2026.** PR [#251](https://github.com/FedorMilovanov/Milovi_Cake/pull/251) merged and published a focused, crawlable navigation improvement for the corporate cake landing page. Final exact-head acceptance recorded **4/4 workflows successful**, **48/48 scoped browser checks**, **992 passed / 67 conditional skips / 0 failures** in the Cake Sanity run, and **48 production smoke checks**. The change added contextual links on existing routes without new doorway pages or fabricated customer claims. [Final acceptance record](https://github.com/FedorMilovanov/Milovi_Cake/pull/251#issuecomment-7805982213).

**AuditRepo — December 2026.** PR [#762](https://github.com/FedorMilovanov/AuditRepo/pull/762) merged an accumulated tooling wave into MAIN: **118 commits, 566 changed files**, merge HEAD `221c7d986dfdd98a5d69fa8e7171b373401908c9`. The commit count was checked across both pages of the GitHub PR commits API; the file count comes from the merged PR metadata.

## Product reliability investigation · Надёжность продукта

**ChatGPT Plus — shared usage, Instant continuity and model routing (December 2026).** I documented a first-person reliability investigation focused on the ability to sustain useful work over time — not merely on making quota deductions more predictable.

- The reported impact crossed workload types: a long Astra session on the GB engineering project appeared to consume most of a five-hour allowance, while lower-complexity MP3 retrieval, textology research and SUNO preparation also appeared to consume substantial usage.
- In a separate Dec 22 episode, approximately 3–4 ordinary SUNO/textology chats had **GPT-6.2 Sol Instant selected, not Default**; Higher Intelligence and Persistent were off. After Continue following the five-hour reset, the UI appeared to show GPT-6.3 Astra High. Astra was visible in at least two chats.
- The aggregate allowance indicator fell by approximately 40 percentage points during those continuations. This is an estimate from the account UI, not per-task billing data.
- The published documentation distinguishes ordinary Instant text from metered higher-reasoning/advanced-model activity and says a Sol chat should remain on Sol unless the model is changed. An AI-assisted Support reply suggested starting a new Instant chat if an existing conversation could not continue after the shared allowance was exhausted; this is Support guidance for a workaround, not confirmation of a universal rule or the cause of the reported lock. Support later acknowledged that its older-Work-chat explanation did not explain the reported Instant-chat case. In a separate thread, Support recorded the user's explicit clarification that GPT-6.2 Sol Instant (not Default) was selected, Higher Intelligence and Persistent were off, and the UI showed GPT-6.3 Astra High after Continue. A further reply said Support had not established which usage window changed or found a confirmed issue explaining both the Astra display and the meter drop; no fix or timeline was confirmed. That reply discussed Pro 100 rather than the requested Pro 200, so the Pro 200 capacity question remains unanswered. The backend model served per turn and exact allowance debit remain unverified.

**Evidence boundary:** the backend model served on each turn and the exact per-turn debit are not independently verified. The case does not claim a confirmed billing defect, a confirmed backend migration, or tested Pro 100/200 capacity.

[Evidence register — AuditRepo #773](https://github.com/FedorMilovanov/AuditRepo/issues/773) · [Public technical report #68583](https://github.com/openai/codex/issues/68583) · [OpenAI shared-usage rules](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-shared-usage-limits) · [OpenAI model selection](https://help.openai.com/en/articles/20001354-choosing-a-model-in-chatgpt)

## Исторический инженерный срез · Historical engineering snapshot (1 Nov 2026)

`5` живых продуктов · `241` файлов CI-workflow · `221 596` запусков CI · `1 390` тестовых и QA-файлов ·
`766 175` строк прикладного кода под управлением ·
музыка, клипы и визуал на канале о поэзии · теологический архив 11+ лет ·

## Чем я занимаюсь · What I do

- **Agent orchestration and verification** — контракты, fail-closed гейты, посткондиции, `never_replay`, single-writer locks.
- **Editorial technology** — доказательные цифровые библиотеки: классы источников, локаторы, права, SEO, доступность.
- **AI media production** — музыка в Suno по своим текстам и промтам, ИИ-визуал и клипы, кросс-платформенная дистрибуция с точной идентичностью объектов.
- **Visual direction / art review** — визуальная идентичность, типографика, композиция, адаптивная подача, критическая приёмка вариантов; работа с ИИ-инструментами без заявлений о навыках Figma или измеренном росте конверсии.
- **Full-cycle product** — исследование → контент → сайт или бот → аналитика → эксплуатация.

## Как я работаю · How I work

1. Контракт до кода. 2. Fail closed. 3. Source ≠ build ≠ production. 4. Посткондиция вместо надежды.
5. Один владелец на поверхность. 6. Решённое уходит в архив. 7. Редакционная граница — за человеком.

---
Метрики кода, продуктов и CI-пайплайнов: срез на 1 ноября 2026 года. Исключение — GitHub Actions: 221 596 доступных через API запусков десяти репозиториев за период 1 января — 3 ноября 2026 года (до 21:05:16 UTC). Ранее удалённые запуски в счётчик не входят; метод и таблица — [проверяемый срез CI](https://github.com/FedorMilovanov/Research/blob/main/PORTFOLIO/CI_RUNS_2026-11-03.csv). Результаты достигнуты при управлении ИИ-агентами; метрики не утверждают ручное авторство каждой строки.
