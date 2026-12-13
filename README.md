# AI Learning Assistant · دستیار یادگیری مبتنی بر هوش مصنوعی

## In English

An open-source framework for building a **personal, evidence-based learning system** with an AI agent. It is not a ready-made course or a "magic prompt". It tells the agent how to find out what the learner actually needs, build a path from fresh research, keep tutoring along it, and turn repeated work into small automations where that helps.

> Core rule: a skill is not proven by reading lessons and ticking them off. It is proven by doing the work, critiquing its quality and applying it somewhere new.

**How it works**

1. A short, staged interview about the learner's goal and level.
2. Calibration from a short unaided attempt at a real task, not self-report alone. "I don't know" counts as a signal, not just a wrong answer.
3. Research into current, credible methods and sources for the field. If the web is not available, the agent says freshness was not checked.
4. Analysis of sources the learner brings (books, courses, syllabi, repositories), claiming only as much reading as it actually had access to.
5. A simple capability map: each ability, why it matters, the evidence, confidence, gap and next proof.
6. A proposal the learner reviews and approves before any workspace is created.
7. Learning cycles that each close with teaching, practice, application, checkable evidence and one next step.

**Three roles:** a *designer* builds the interview, calibration, research and proposal; a *tutor* runs each session; an optional *reviewer* checks what was really proven and what was only produced, and what to keep, simplify or remove.

**Design limits stated up front**

- Assessment is only as valid as the field allows. The agent labels each field `structured`, `partially structured` or `weakly structured`, and in weakly structured fields the output is a disciplined frame for practice and evidence, not a standardised test.
- Not tied to one model or vendor. It runs agent-capable (web, files, tools), chat-assisted (the learner runs commands and pastes results) or on small local models (smaller steps, state kept in files). Equal results across models are not promised.
- Every field, table or file must answer three questions: who writes it, who reads it, and what decision it changes. If none, it is not added; if unused for a few cycles, it is simplified or removed.
- Every automation it builds names its input, output, the human decision boundary, test cases, failure modes and a keep / improve / replace / retire decision. It starts with the cheapest reliable tool.

**Use it:** give the agent [`prompts/start.md`](prompts/start.md) and access to this repository (ChatGPT with the GitHub connection, Claude Code, Codex or Cursor), answer a few short questions, then review the proposal. Quality checks for the system itself are in [`evals/system-quality.md`](evals/system-quality.md). The rest of this README is in Persian.

---

چارچوبی متن‌باز برای ساختن یک **سیستم یادگیری شخصی و شواهدمحور** با کمک مدل‌های زبانی.

این پروژه یک دوره آماده یا «پرامپت جادویی» نیست. به ایجنت کمک می‌کند ابتدا هدف و سطح واقعی کاربر را بفهمد، بعد با تحقیق تازه یک مسیر مناسب بسازد، در طول مسیر نقش tutor را ادامه دهد و هر جا مفید بود، کارهای تکراری را به اتوماسیون تبدیل کند.

> اصل مرکزی: یادگیری با خواندن و تیک‌زدن درس‌ها اثبات نمی‌شود؛ با انجام کار، نقد کیفیت و به‌کاربردن مهارت اثبات می‌شود.

## برای چه کسی است؟

مخاطب اصلی، یادگیرنده‌ای است که مبانی یک حوزه را تا حدی می‌داند و می‌خواهد مستقل‌تر، دقیق‌تر و حرفه‌ای‌تر شود. این فرد ممکن است junior، دانشجو، career-switcher، مدیر یا فرد باتجربه‌ای باشد که وارد یک حوزه تازه شده است.

وقتی شیوه آموزش را عوض کند، سیستم می‌تواند برای هر توانایی یکی از این سه حالت را انتخاب کند:

| حالت | کاربرد |
|---|---|
| `Foundations` | وقتی پیش‌نیاز یا مدل ذهنی پایه ضعیف است |
| `Guided Growth` | وقتی مبانی وجود دارد ولی judgment و انتقال مهارت ناپایدار است |
| `Accelerated Growth` | وقتی فرد در کارهای معمول مستقل است و بیشتر به نقد، به‌روزرسانی و edge case نیاز دارد |

این حالت برای هر توانایی جدا انتخاب می‌شود، نه برای کل شخص.

## چگونه کار می‌کند؟

1. مصاحبه‌ای کوتاه و مرحله‌ای می‌گیرد.
2. با یک تلاش کوتاه شروع می‌کند، نه فقط خوداظهاری، و بعد آموزش می‌دهد.
3. روش‌ها و منابع معتبر و تازه همان حوزه را بررسی می‌کند.
4. منابع منتخب کاربر، مثل کتاب، دوره، syllabus، لینک یا فایل را تحلیل می‌کند.
5. یک capability map ساده می‌سازد.
6. قبل از ساخت workspace، proposal را برای تأیید کاربر ارائه می‌کند.
7. هر چرخه را با آموزش، تمرین، کاربرد، شواهد قابل بررسی و یک گام بعدی می‌بندد.

## محدودیت مهم درباره domain-neutral بودن

هسته پروژه برای حوزه‌های مختلف قابل استفاده است، اما **اعتبار سنجش در همه حوزه‌ها یکسان نیست**.

بعضی حوزه‌ها استاندارد، syllabus، benchmark یا competency framework روشن دارند. بعضی حوزه‌ها، مانند بخش‌هایی از مارکتینگ یا طراحی، بیشتر وابسته به context و judgment هستند.

بنابراین ایجنت باید مشخص کند حوزه موردنظر چقدر ساختار مرجع دارد:

- `structured` — چارچوب و معیارهای نسبتاً روشن وجود دارد.
- `partially structured` — چند چارچوب معتبر وجود دارد ولی توافق کامل نیست.
- `weakly structured` — taxonomy و معیارها بیشتر وابسته به context هستند.

در حوزه‌های کم‌ساختار، خروجی این پروژه یک **چارچوب منظم برای تحقیق، تمرین و ثبت شواهد** است؛ نه یک آزمون استاندارد یا روان‌سنجی‌شده.

## عمق لازم، نه یادگیری همه‌چیز

در صورت نیاز، برای هر توانایی یکی از این سطوح هدف انتخاب می‌شود:

1. `Awareness` — بداند چیست و چرا مهم است.
2. `Conversation` — بتواند گفت‌وگوی دقیق و سؤال‌محور داشته باشد.
3. `Critique` — بتواند کیفیت و خطاها را نقد کند.
4. `Decision` — بتواند میان گزینه‌ها تصمیم قابل‌دفاع بگیرد.
5. `Execution` — بتواند مستقل اجرا کند.
6. `Teach/Systematize` — بتواند آموزش دهد یا workflow بسازد.

هر موضوع لازم نیست تا سطح اجرا یاد گرفته شود.

## Capability map چگونه ساده می‌ماند؟

پیش‌فرض یک جدول است: توانایی، چرا مهم است، شواهد، میزان اطمینان، شکاف و اثبات بعدی. وقتی شواهد کافی نیست، همین نوشته می‌شود.

این موارد اختیاری‌اند و فقط وقتی می‌آیند که ترتیب یا شیوه آموزش را عوض کنند:

- سطح عمق و حالت یادگیری؛
- رابطه‌های کم‌تعداد: `required-for` (پیش‌نیاز)، `supports` (کمک‌کننده) و `co-learn` (تمرین هم‌زمان)؛
- مسیر کاربرد: بعد از یادگیری چه کار واقعی‌ای ممکن می‌شود.

## کالیبراسیون چگونه انجام می‌شود؟

با یک تلاش کوتاه و بدون کمک روی یک کار واقعی. بعد آموزش شروع می‌شود و برآورد در جلسه‌های بعد اصلاح می‌شود.

ارزیابی عمیق‌تر (۳ تا ۵ probe با اعلام قبلی) فقط وقتی اجرا می‌شود که کاربر بخواهد یا یک الزام بیرونی لازمش داشته باشد.

کاربر می‌تواند صریحاً بگوید «نمی‌دانم» یا «مطمئن نیستم». این پاسخ صرفاً غلط محسوب نمی‌شود؛ خودش یک signal مهم درباره uncertainty و calibration است.

ایجنت به‌جای یک نمره کلی، الگوی خطا را تشخیص می‌دهد:

- ضعف در مبانی؛
- مبانی خوب ولی شکست در کاربرد؛
- کاربرد خوب ولی شکست در موقعیت تازه؛
- پاسخ قاطع به مسئله‌ای که اطلاعات کافی ندارد؛
- یا وابستگی زیاد به hint و AI.

## منابع منتخب کاربر

کاربر می‌تواند کتاب، دوره، مقاله، syllabus، repository، ویدئو، لینک یا فایل بدهد.

ایجنت باید:

- منبع و نسخه دقیق را شناسایی کند؛
- فقط به اندازه دسترسی واقعی ادعای مطالعه کند؛
- مخاطب، پیش‌نیاز، ساختار، تمرین‌ها، نقاط قوت و شکاف‌ها را استخراج کند؛
- بخش‌های سریع‌التغییر را با منابع تازه بررسی کند؛
- و نشان دهد منبع دقیقاً کدام بخش roadmap را تغییر داده است.

منبع می‌تواند `spine`، `required`، `reference`، `practice`، `enrichment`، `deferred` یا `excluded` باشد.

انتخاب کاربر مهم است، ولی منبع بدون نقد و بررسی خودکار به کل curriculum تبدیل نمی‌شود.

## تحقیق تازه

مدل می‌تواند از دانش داخلی خود برای استدلال استفاده کند، اما نباید ادعاهای جاری، ابزارهای فعلی یا best practiceهای تازه را فقط از حافظه قطعی اعلام کند.

برای موضوعات متغیر، ایجنت باید منابع معتبر و تازه را بررسی کند. اگر وب در دسترس نیست، باید صریحاً بنویسد که freshness تأیید نشده است.

## اتوماسیون اختیاری

اتوماسیون فقط وقتی پیشنهاد می‌شود که کاری تکرار می‌شود، یادگیرنده می‌تواند خروجی را قضاوت کند و automate کردن آن مهارتِ در حال یادگیری را حذف نمی‌کند. چرخه بدون آن هم بسته می‌شود. نمونه‌ها:

- checklist یا template هوشمند؛
- prompt ساختاریافته با rubric و test case؛
- workflow فایل‌محور؛
- spreadsheet؛
- script یا CLI؛
- workflow نیمه‌خودکار؛
- یا agent دارای ابزار.

هر automation ساخته‌شده باید ورودی، خروجی، مرز تصمیم انسانی، test case، failure mode و تصمیم `Keep / Improve / Replace / Retire` داشته باشد.

قاعده هزینه:

> از ساده‌ترین و ارزان‌ترین ابزار قابل‌اعتماد شروع کن. اشتراک گران یا cloud پیش‌نیاز نیست.

## یک سیستم، سه نقش

### Designer

مصاحبه، کالیبراسیون، تحقیق، capability map و proposal را می‌سازد.

### Tutor

در هر جلسه آموزش، تمرین، بازخورد و انتقال مهارت را هدایت می‌کند.

### Reviewer

به‌صورت اختیاری بررسی می‌کند چه چیزی واقعاً اثبات شده، چه چیزی فقط تولید محتوا بوده و کدام بخش سیستم باید نگه داشته، ساده یا حذف شود.

## سازگاری با مدل‌های مختلف

پروژه به یک مدل یا vendor خاص وابسته نیست.

- در محیط `Agent-capable`، ایجنت می‌تواند وب، فایل و ابزار را استفاده کند.
- در `Chat-assisted`، کاربر فایل و commandها را اجرا و نتیجه را برمی‌گرداند.
- برای `Small/Local Model`، کارها خردتر، promptها کوتاه‌تر و state در فایل نگهداری می‌شود.

پروژه وعده برابری همه مدل‌ها را نمی‌دهد؛ هدف، خروجی قابل‌ارزیابی متناسب با امکانات موجود است.

## جلوگیری از پیچیدگی بی‌مصرف

هر field، table یا فایل جدید باید سه سؤال ساده را پاسخ دهد:

1. چه کسی آن را می‌نویسد؟
2. چه کسی آن را می‌خواند؟
3. چه تصمیمی را تغییر می‌دهد؟

اگر پاسخ روشنی وجود ندارد، آن جزء نباید اضافه شود. اگر در چند چرخه استفاده نشد، باید ساده یا حذف شود.

## ساختار repository

```text
README.md
AGENTS.md
CLAUDE.md

prompts/
  start.md

roles/
  designer.md
  tutor.md
  reviewer.md

protocols/
  interview.md
  calibration.md
  research.md
  user-provided-sources.md
  learning-cycle.md
  automation.md
  model-adaptation.md
  evidence-privacy.md

schemas/
  learner-profile.md
  capability-map.md
  curriculum-proposal.md
  cycle-plan.md
  evidence-record.md
  source-record.md
  automation-record.md
  progress-review.md

templates/workspace/
evals/system-quality.md
docs/architecture.md
docs/contributing.md
```

## کجا می‌شود از این ریپو استفاده کرد؟

لازم نیست حتماً از Codex، Claude Code یا Cursor استفاده کنید. خود ChatGPT یا هر مدل چتی دیگری هم می‌تواند این دستورالعمل‌ها را اجرا کند، به شرطی که فایل‌های ریپو را ببیند.

### استفاده در ChatGPT

برای تجربه کامل‌تر:

1. از بخش `Plugins` یا `Apps`، اتصال GitHub را فعال کنید.
2. دسترسی این repository را به GitHub app بدهید.
3. در یک چت یا Project جدید از ایجنت بخواهید ابتدا `AGENTS.md`، سپس `roles/designer.md` و پروتکل‌های مرتبط را بخواند.
4. بعد بگویید طبق [`prompts/start.md`](prompts/start.md) فرایند یادگیری را شروع کند.

نمونه دستور:

> به repository `mhghotbi/ai-learning-assistant` در GitHub وصل شو. ابتدا `AGENTS.md` و فایل‌های مرتبط را بخوان و بعد طبق `prompts/start.md` فقط مرحله اول مصاحبه را آغاز کن.

اتصال GitHub باعث می‌شود ChatGPT بتواند README، دستورالعمل‌ها و فایل‌های repository را مستقیم بخواند. فقط فرستادن لینک ریپو همیشه به این معنی نیست که همه فایل‌ها خودکار خوانده می‌شوند؛ بهتر است صریحاً بگویید فایل‌های اصلی را بخواند.

اگر اتصال GitHub در دسترس نیست، می‌توانید repository را download کنید و فایل‌های اصلی را دستی به مدل بدهید.

### استفاده در Codex، Claude Code یا Cursor

این محیط‌ها زمانی مفیدترند که ایجنت علاوه بر آموزش، لازم باشد فایل‌های workspace را مرتب ویرایش کند، script اجرا کند، Git commit بزند یا automation واقعی بسازد. برای خود فرایند یادگیری اجباری نیستند.

## شروع استفاده

1. repository را clone یا download کنید.
2. محتوای [`prompts/start.md`](prompts/start.md) را به ایجنت بدهید.
3. اگر ایجنت فایل می‌خواند، مسیر repository را هم در اختیارش بگذارید.
4. به چند سؤال کوتاه پاسخ دهید.
5. proposal را بررسی و اصلاح کنید.
6. فقط پس از تأیید، workspace و چرخه اول ساخته می‌شود.

Git اجباری نیست؛ workspace می‌تواند repository، پوشه محلی یا فضای فایل‌محور دیگری باشد.

## معیار موفقیت

سیستم زمانی مفید است که کاربر به‌مرور:

- مسئله‌های بهتری انتخاب کند؛
- کیفیت خروجی را مستقل‌تر بسنجد؛
- شواهد را از inference جدا کند؛
- مهارت را به موقعیت تازه منتقل کند؛
- و هر جا ارزش داشت، کارهای تکراری را به اتوماسیون کم‌هزینه و قابل‌تست تبدیل کند.

اگر فقط تعداد فایل‌ها و یادداشت‌ها بیشتر شد، ولی رفتار، تصمیم و artifact بهتر نشد، سیستم شکست خورده است.
