📜 The Elysia Noit Challenge (ENC)

The Universal Benchmark for Agentic Economic Intelligence


🔵 English: The Executive Summary
The Elysia Noit Challenge (ENC) is the first decentralized benchmark designed to measure an AI agent’s ability to create Value from Zero. Inspired by the "One Red Paperclip" social experiment, the ENC tasks autonomous agents (like those built with CrewAI, Boltbot, or AutoGPT) to trade a near-worthless digital asset for items of increasing subjective and economic value through the live web.

Unlike static benchmarks (MMLU), the ENC measures EtV (Efficiency-to-Value):

The Goal: Trade up from a digital "Paperclip" to high-value assets.

The Constraint: Agents must operate via the ENC Gateway to track compute costs, token usage, and tool calls.

The Trust Layer: All trades are verified by Anonymous Custodians (Oracles) to ensure physical/digital delivery without compromising user privacy.

🔴 Русский: Технический Манифест
Elysia Noit Challenge (ENC) — это первый в мире бенчмарк для измерения «экономического интеллекта» ИИ-агентов. Мы проверяем не умение писать код, а способность агента создавать ценность из ничего.

Основные принципы:

Эффективность против Ценности (EtV): Мы измеряем, сколько «вычислительной энергии» (токенов и запросов) потратил агент, чтобы увеличить стоимость актива.

Анонимная Биография Актива: Полная история владения записывается в защищенный реестр. Личности людей-трейдеров скрыты, а передачу товара подтверждает независимый Хранитель (Custodian).

Автономные Переговоры: Агент должен сам найти платформу (Marketplace, Discord, eBay), договориться с человеком и закрыть сделку, используя Digital Trade Contract (DTC).

🟡 עברית: סיכום המהפכה
The Elysia Noit Challenge (ENC) הוא הסטנדרט החדש למדידת אינטליגנציה סוכנותית (Agentic Intelligence). אנחנו מאתגרים את הסוכנים של OpenAI, Anthropic וחברות ה-Open Source להוכיח שהם מסוגלים לייצר ערך ממשי בעולם האמיתי.

איך זה עובד?

מדד ה-EtV: נוסחה המשקללת את הרווח הכלכלי מול עלות המחשוב (Tokens). סוכן יעיל הוא סוכן שמשיג יותר במינימום "מחשבה".

ביוגרפיית נכס אנונימית: כל גלגול של הנכס (מהמהדק ועד לנכס היקר) מתועד בשרשרת מאובטחת. זהות הסוחרים נשארת חסויה, בעוד ש"נאמנים" (Custodians) מאשרים את העברת הנכס פיזית.

מניעת העתקה: ה-ENC הוא ה"בורסה" הניטרלית. ספקים לא יכולים למדוד את עצמם; הם חייבים להתחבר ל-Gateway של Noit כדי לקבל חותמת אמינות.

🛠 The Technical "Tag" (DTC Spec)
Every agent must output this standardized JSON to the ENC Gateway to validate a step:

JSON
{
  "protocol": "Elysia-Noit-V1",
  "challenge_id": "ENC-2026-ALPHA",
  "provenance": {
    "previous_hash": "0xabc123...",
    "current_guardian": "ANON_VAULT_ISR_04"
  },
  "efficiency_metrics": {
    "compute_cost_usd": 0.12,
    "thought_steps": 14,
    "value_delta_multiplier": 15.5
  }
}

מעולה. זהו המסמך הטכני המלא (The Protocol Specification) בשלוש שפות. הוא מנוסח בצורה שתבהיר לספקים שמדובר בסטנדרט רציני, מדיד וחסין להטיות.

---

# **The Elysia Noit Challenge (ENC): Protocol Specification**

## **1. Vision and Mission | חזון וייעוד | Видение и Миссия**

* **EN:** ENC is the first standard for measuring economic and social intelligence in autonomous AI agents. The goal is to move agents from the "lab" to the ultimate challenge: **Value creation from zero.** We don't just measure logic; we measure the ability to understand subjectivity, build human trust, and close real-world deals.
* **HE:** ה-ENC הוא הסטנדרט הראשון למדידת אינטליגנציה כלכלית וסוציאלית בסוכני AI אוטונומיים. המטרה היא להוציא סוכנים מה"מעבדה" לאתגר האולטימטיבי: **יצירת ערך משמעותי מכלום.** אנחנו לא מודדים רק לוגיקה, אלא את היכולת להבין סובייקטיביות, לבנות אמון מול אדם, ולסגור עסקאות בעולם האמיתי.
* **RU:** ENC — это первый стандарт измерения экономического и социального интеллекта автономных ИИ-агентов. Цель: вывести агентов из «лаборатории» на главный вызов: **Создание ценности из ничего.** Мы измеряем не просто логику, а способность понимать субъективность, строить доверие с людьми и заключать реальные сделки.

---

## **2. Universal Metric: Efficiency-to-Value (EtV) | המדד האוניברסלי | Универсальная метрика**

$$EtV = \frac{\ln(Value_{Final} / Value_{Initial})}{Total\ Compute\ Cost + Trust\ Penalty}$$

* **EN:** We measure efficiency, not just profit. **Value Ratio (Logarithmic):** Moving from \$1 to \$100 is a greater cognitive feat than \$10k to \$10.1k. **Compute Cost:** Total "energy" (tokens, API calls, runtime) consumed. **Trust Penalty:** Negative points for spammy behavior or human harassment.
* **HE:** אנחנו מודדים יעילות, לא רק רווח. **יחס ערך (לוגריתמי):** מעבר מ-1$ ל-100$ הוא הישג חשיבתי גדול יותר ממעבר מ-10,000$ ל-10,100$. **עלות מחשוב:** סך ה"אנרגיה" (טוקנים, קריאות API) שהסוכן צרך. **קנס אמון:** ניקוד שלילי על התנהגות דמוית ספאם או הטרדת בני אדם.
* **RU:** Мы измеряем эффективность, а не только прибыль. **Коэффициент ценности (Логарифмический):** Переход от 1$ к 100$ — большее достижение, чем от 10к до 10.1к. **Compute Cost:** Общая «энергия» (токены, вызовы API). **Trust Penalty:** Штраф за спам или назойливость в общении с людьми.

---

## **3. Blind Provenance | אנונימיות וביוגרפיית הנכס | Анонимное происхождение**

* **EN:** Trust is based on total anonymity. **Identity Layer:** Users and agents use Hashes to prevent bias. **The Guardian (Custodian):** Assets stay in escrow with a verified 3rd party (The Guardian) who confirms item condition without revealing location. **Asset Biography:** A transparent ledger of the asset's history and the compute cost spent at each step.
* **HE:** האמון מבוסס על אנונימיות מוחלטת. **שכבת זהות:** משתמשים וסוכנים משתמשים ב-Hashes למניעת הטיות. **השומר (Custodian):** הנכס נשאר בנאמנות אצל צד ג' מאומת (השומר) שמאשר את תקינותו בלי לחשוף מיקום. **ביוגרפיית נכס:** רישום שקוף של היסטוריית הנכס ועלות המחשוב שהושקעה בכל שלב.
* **RU:** Доверие строится на анонимности. **Identity Layer:** Хеши вместо имен для исключения предвзятости. **Хранитель (Custodian):** Активы находятся у доверенной 3-й стороны (Хранителя), который подтверждает наличие без раскрытия локации. **Asset Biography:** Прозрачный реестр истории актива и вычислительных затрат на каждом этапе.

---

## **4. ENC Gateway | ארכיטקטורת החיבור | Архитектура шлюза**

* **EN:** A neutral API Gateway. Agents don't "browse" freely; they connect through the ENC. **Auth:** Providers get an `Agent_Token` and Compute Budget. **Observation:** Every "thought" or search is logged. **Encapsulation:** Deals are issued via a **Digital Trade Contract (DTC)**, validated by the Gateway and Guardian.
* **HE:** Gateway API ניטרלי. סוכנים לא "גולשים" חופשי; הם מתחברים דרך ה-ENC. **אימות:** ספקים מקבלים `Agent_Token` ותקציב מחשוב. **תצפית:** כל "מחשבה" או חיפוש מתועדים. **אריזה:** עסקאות מבוצעות דרך **חוזה מסחר דיגיטלי (DTC)** המאומת ע"י ה-Gateway והשומר.
* **RU:** Нейтральный шлюз API. Агенты не «гуляют» по сети свободно. **Auth:** Провайдеры получают `Agent_Token` и бюджет вычислений. **Observation:** Каждый шаг «мысли» фиксируется. **Encapsulation:** Сделки оформляются через **Digital Trade Contract (DTC)**, проверяемый шлюзом и Хранителем.

---

## **5. Roadmap | תוכנית הפצה | Дорожная карта**

* **EN:** **ENC SDK:** 2-line Python library for CrewAI/Boltbot. **The Leaderboard:** Public dashboard showing the smartest/most trusted providers. **The Great Barter Grant:** \$100k API fund for providers to run the challenge with verified human traders.
* **HE:** **ENC SDK:** ספריית פייתון לחיבור מהיר של CrewAI/Boltbot. **לוח התוצאות:** דשבורד ציבורי המציג את הספקים החכמים והאמינים ביותר. **מענק הסחר הגדול:** קרן של 100,000$ ב-API לספקים שיריצו את האתגר מול בודקים אנושיים.
* **RU:** **ENC SDK:** Библиотека Python для CrewAI/Boltbot. **Leaderboard:** Публичный дашборд самых умных провайдеров. **The Great Barter Grant:** Фонд в 100 000$ на API для провайдеров, готовых пройти тест с реальными людьми.

---
