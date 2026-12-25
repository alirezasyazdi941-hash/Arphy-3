# Alireza Yazdi LM

**دستیار فارسی‌ای که نشان می‌دهد چرا جواب داد.** · *A Persian assistant that shows why it answered.*

نویسنده · Author: Alireza Pourhossein Yazdi · نسخه · Version: **v28.1** · [راهنمای مشارکت · Contributing](CONTRIBUTING.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="map-cinema.svg">
  <img alt="نقشه‌ی مغز: نیم‌کره‌ی چپ در سمت چپ، راست در سمت راست، قلب در پایین" src="map-minimal.svg">
</picture>

نسخه‌ی تعاملی: دکمه‌ی 🧠 در برنامه (`anatomy.html`). · *Interactive version: the 🧠 button.*

**فهرست · Contents:** [دفاعیه](#دفاعیه--why-this-design) · [شروع سریع](#شروع-سریع--quick-start) · [وضعیت](#وضعیت-واقعی--honest-status) · [اندام‌ها](#اندامها--organs) · [توانایی‌ها](#تواناییها--capabilities) · [ایمنی و حریم](#ایمنی-و-حریم-خصوصی--safety-and-privacy) · [آزمون](#آزمون-و-ارزیابی--tests-and-evaluation) · [تاریخچه](#تاریخچهی-نسخهها--version-history)

## دفاعیه · Why this design
- **دانشگاه باید بتواند جواب را بازرسی کند.** جواب فایل‌محور منبع و صفحه دارد و مسیر پاسخ دیده می‌شود.
- **متن فایل تو پیش خودت می‌ماند.** خواندن و خلاصه روی همین دستگاه است.
- **«نمی‌دانم» یک قابلیت است.** نبود منبع با حدس پر نمی‌شود.
- **هر ماژول جای مشخص دارد** و آزمون خودکار بی‌جاماندن اسکریپت را رد می‌کند.

*In short: inspectable answers, local reading, honest abstention, and a tested module map.*

## شروع سریع · Quick start
برنامه ایستا و بدون build است: همه‌ی فایل‌ها را در ریشه‌ی مخزن بگذارید و GitHub Pages را روشن کنید. پس از اولین بارگذاری آفلاین هم کار می‌کند (PWA).
*Static, no build step. Upload the files to the repository root and enable GitHub Pages; installable and works offline after the first load.*

```bash
npm install && npm start                      # اجرای محلی · local server (optional)
for f in test*.js; do node "$f"; done         # همه‌ی آزمون‌ها · all tests
```

| بنویس · Type | کار · Result |
|---|---|
| `خلاصه کن` | خلاصه‌ی فایل پیوست |
| `منطق: …` | تبدیل به منطق و اثبات |
| `تجزیه: …` · `دستور: …` · `توکن: …` | تحلیل زبان |
| `وب: …` · `بخوان: نشانی` | جست‌وجو و خواندن صفحه |
| `سؤال بساز` | مرور فعال از آخرین فایل |
| `مشاوره: … یا …` | چارچوب تصمیم |
| `تلفیق: …` | هم‌راستایی کتاب، منبع، حافظه و منطق |
| `گزارش حافظه` | حجم هر لایه و منبع |
| `نقشه مغز` | اندام‌ها و کار هر کدام |

## وضعیت واقعی · Honest status
`node status.js` فایل [`architecture.html`](architecture.html) را از روی کد و نتیجه‌ی آزمون‌ها می‌سازد. از ۱۵۶ ماژولِ معماری هدف:
*The target architecture has 156 modules; status is generated, not hand-written.*

| وضعیت · Status | تعداد · Count | معنا · Meaning |
|---|---|---|
| 🟢 پیاده‌شده · Implemented | ۴۳ | فایل هست و یک آزمون موفق آن را بارگذاری می‌کند |
| 🟡 ناقص · Partial | ۶۸ | دامنه‌ی محدود یا بدون آزمون |
| ⚪ پیشنهادی · Proposed | ۴۵ | ساخته نشده |

«پیاده‌شده» به معنای کامل‌بودن قابلیت نیست. تطبیق نام ماژول با فایل داخل `status.js` دستی است. · *"Implemented" does not mean complete; the name-to-file mapping is a manual judgement.*

**این پروژه ادعا نمی‌کند · Not claimed:** هوش در سطح انسان، گذراندن آزمون تورینگ، یا برابری با مدل‌های بزرگ در دانش عمومی و روانی متن. · *No human-level, Turing-test or large-model parity claims.*

## علم و استعاره · Science versus metaphor
تصور «آدمِ چپ‌مغز یا راست‌مغز» پشتوانه ندارد (Nielsen et al., 2013, *PLOS ONE*). برخی کارکردها **تمایل** نیم‌کره‌ای دارند: نحو و واژه در بیشتر افراد چپ‌غالب‌اند، آهنگ گفتار و بافت اجتماعی سهم راست پررنگی دارند، و ریاضی و حافظه دوطرفه‌اند. «پا = کدنویسی» و «قلب = وب» صریحاً استعاره‌اند. این پروژه مغز را شبیه‌سازی نمی‌کند.
*Lateralisation is stated only as a tendency; this software does not simulate a brain.*

## اندام‌ها · Organs
| اندام | تمایل | کار | ماژول‌ها |
|---|---|---|---|
| قشر کمربندی قدامی | دوطرفه | پایش خطا و اعلام تردید | `monitor` |
| قشر پیش‌پیشانی | دوطرفه | برنامه‌ریزی و تصمیم | `router` `planner` `task-planner` `agent-executor` `advisor` |
| نواحی زبانی (بروکا و ورنیکه) | غالباً چپ | دستور زبان، واژه و ترجمه | `norm` `fa-lex` `fa-token` `tokenizer` `grammar` `translator` `doc-translate` `expert-lang` `scales` |
| گیجگاهی–پیشانی راست | غالباً راست | لحن، کنایه، داستان و رابطه | `tone` `natural` `skills` `modes` `chat-intents` |
| شبکه‌ی پیشانی–آهیانه | غالباً چپ | منطق و اثبات | `reason` `fa-logic` `fa-parse` `logic-lex` `logic-form` `logic-parse` `logic-solve` `logic-engine` `logic-cond` `neurosym` `evidence` `exam` `exam-solvers` `lab` `quality` |
| شیار درون‌آهیانه‌ای | دوطرفه | عدد و ریاضی | `mathx` `wordmath` |
| قشر حرکتی و مخچه (پاها) | دوطرفه | کدنویسی: تبدیل قصد به اجرا | `coder` `coder-lib` `coder-site` `coder-projects` `coder-fix` `canvas` |
| شبکه‌ی فهم گفتمان | دوطرفه | خلاصه و زنجیره‌ی علت | `condense` |
| قشر بینایی و ناحیه‌ی خواندن | غالباً چپ | فایل، کتاب، OCR | `attach` `book` `reader` `file-intent` `focus` `ocr-switch` `sources` `sources-ui` `chat-files` `chat-book` `semantic` `bm25` |
| هیپوکامپ | دوطرفه | حافظه و مرور فعال | `memory` `memory-manager` `memory-samples` `idb-store` `session-memory` `conversation` `conversation-manager` `storage` `memory-size` `fusion` `learn` `editor` `study` |
| بادامه | دوطرفه | بازتاب ایمنی | `safety` |
| تالاموس | دوطرفه | رساندن پیام به اندام درست | `brain-intent` `brain` `expert-core` `brain-setup` `agents` `hybrid` `engine` `assistant` `model-manager` `chat-controller` `chat-steps` |
| جسم پینه‌ای | دوطرفه | اتصال دو نیم‌کره | `anatomy` `cortex` |
| قلب و شریان‌ها | خارج از قشر | وب و دانسته‌ها | `web` `knowledge` `atlas-data` `chunks` `research` |
| پوست | خارج از قشر | ظاهر و راه‌اندازی | `app` `chat-view` `chat-chips` `chat-settings` `pwa` `brain-map` |

### مسیر یک پیام · Path of a message
```
پیام → بازتاب ایمنی → گفت‌وگوی طبیعی → گام‌ها (اولین جواب برنده) → لحن → پاسخ + مسیر
```
`app.js` فقط ماژول‌ها را وصل می‌کند. `chat-controller.js` پیام را از گام‌های `chat-steps.js` می‌گذراند و `cortex.js` هر گام را به یک اندام وصل می‌کند. در گام دستیارها، `brain.js` از هر دستیار رأی می‌گیرد و فقط رأی‌های قوی را اجرا می‌کند.

## توانایی‌ها · Capabilities

### زبان فارسی · Persian language
نرمال‌سازی (`norm.js`)، توکن خوانا با نقش و ریشه (`fa-token.js`)، دستور و ویرایش (`grammar.js`)، پاک‌سازی متن PDF (`tokenizer.js`)، تجزیه‌ی نحوی (`fa-parse.js`)، واژه‌نامه و املا (`expert-lang.js`).

### منطق و ریاضی · Logic and mathematics
- `neurosym.js`: یک برچسب‌زن عصبی کوچک جمله را به واقعیت و قاعده تبدیل می‌کند و موتور نمادین با اثبات جواب می‌دهد. برچسب‌زن فقط با جمله‌ی ساختگی آموزش دیده؛ برای جمله‌ی آزاد، تجزیه‌ی نمایش‌داده‌شده را بررسی کنید. · *Trained on synthetic sentences only.*
- `logic-*.js`، `fa-logic.js`، `reason.js`: گزاره‌ای و مرتبه‌اول، اثبات با حالت‌ها، معمای راستگو و دروغگو. اختلاف موتورها گزارش می‌شود و حدس زده نمی‌شود.
- `mathx.js`: ریاضی گسسته و جبر خطی دقیق. `planner.js`: شمارش و احتمال با راستی‌آزمایی مستقل. `exam.js`: سؤال چهارگزینه‌ای با شواهد و امتناع.

### فایل و کتاب · Files and books
`book.js` و `reader.js`: چند کتاب با شماره، خلاصه، نکته، فهرست و پرسش و پاسخ با شماره‌ی صفحه. `semantic.js` + `bm25.js`: بازیابی BM25+ با غلط‌یابی و مترادف. `fusion.js`: تلفیق با RRF (هنوز ارزیابی کمّی نشده).

| سطح | بنویس | حجم تقریبی |
|---|---|---|
| ۱ چکیده | خلاصه سطح 1 | ۴ جمله |
| ۲ کوتاه | خلاصه کوتاه | ۱۰٪ |
| ۳ متوسط (پیش‌فرض) | خلاصه کن | ۲۵٪ و هر صفحه‌ی متن‌دار |
| ۴ مفصل | خلاصه مفصل | ۵۰٪ |
| ۵ کامل | خلاصه کامل | همه‌ی جمله‌های خوانا، بدون تکرار |

دکمه‌های «➖ کوتاه‌تر» و «➕ مفصل‌تر» سطح را عوض می‌کنند. علت‌های صریح («بنابراین/زیرا») همراه جمله‌ی قبل می‌آیند. **مرز کار:** بازنویسی قاعده‌ای است، نه بازنویسی آزادِ یک مدل بزرگ؛ علت‌های ضمنی کشف نمی‌شوند.

**OCR:** دکمه‌ی «👁 OCR» پیش‌فرض خاموش است. روشن که شود Tesseract از CDN دانلود می‌شود؛ تصویر از دستگاه خارج نمی‌شود. فرمول‌ها ممکن است خراب خوانده شوند؛ صفحه را تطبیق دهید.
**پایش خطا:** `monitor.js` تکه‌ی لاتین کم‌اطمینان را از متن فارسیِ OCR برمی‌دارد و جمله‌ی نامفهوم و صفحه‌ی فهرست را وارد خلاصه نمی‌کند. حروف فارسیِ غلط‌خوانده اصلاح نمی‌شوند و دقت آن هنوز سنجیده نشده است.
**پیوست:** تصویر، دوربین، فایل و صدا/ویدئو (فقط پخش، بدون تحلیل).

### حافظه و یادگیری · Memory and learning
شش لایه (`memory-manager.js`): مکالمه، دانشی، رویدادی، معنایی، ترجیحات، ابزارها. این‌ها دسته‌بندی منطقی‌اند، نه شش انباره‌ی جدا. `session-memory.js` تا ۳۰۰ پیام را به‌صورت رویدادی و معنایی نگه می‌دارد. `learn.js` و `editor.js`: آموختن از متن و ویرایش آموخته‌ها. «آموزش با چت» حافظه است، نه تغییر وزن مدل.

### کدنویسی · Coding
`coder*.js` و `canvas.js`: ساخت سایت و پروژه از قالب، رفع خطای کم‌خطر، پیش‌نمایش ایزوله. قالب‌محور است و کد دلخواه نمی‌نویسد. · *Template-based, not free-form code generation.*

### مدل زبانی · Language model
`alireza-yazdi-mini`: ۴٫۳ میلیون پارامتر، ۴ لایه، از صفر روی پرسش‌وپاسخ اطلس و گفت‌وگو آموزش دیده و در مرورگر اجرا می‌شود (`llm-worker.js`). روی ۶۰ پرسش اطلس با عبارت‌بندیِ دیده‌نشده: ۵۸ از ۶۰ بدون منبع و ۶۰ از ۶۰ با منبع (شباهت نویسه‌ای بیش از ۰٫۸). خودِ حقایق در داده‌ی آموزش بوده‌اند؛ این استحکام عبارت را می‌سنجد، نه دانش عمومی. دانش اطلس: ۱۹۰ مدخل (`atlas-data.js`).

## ایمنی و حریم خصوصی · Safety and privacy
**ایمنی:** `safety.js` پیش از هر موتور (و پیش از پیوست) اجرا می‌شود و برای نشانه‌های خطر شماره‌ی اورژانس نشان می‌دهد. تشخیص واژه‌ای است و کامل نیست؛ این برنامه درمانگر نیست. · *Keyword-based and incomplete; not a therapist.*

**چه چیزی به اینترنت می‌رود · What leaves the device**

| وقتی · When | به کجا · Where |
|---|---|
| `وب:` / `عمیق:` | ویکی‌پدیا و صفحه‌ی خواسته‌شده |
| **سؤالی که جواب محلی ندارد (خودکار)** | همان جست‌وجوی «عمیق»؛ متن سؤال فرستاده می‌شود |
| `بخوان:` وقتی خواندن مستقیم نشود | r.jina.ai، فقط با اجازه |
| `ویکی:` | ویکی‌پدیای فارسی |
| روشن‌کردن OCR | دانلود Tesseract از CDN |

*Unanswered questions trigger a web search automatically, so the question text leaves the device.*

**حالت پژوهشی (`research.js`):** مدل بزرگ با API، ترجمه‌ی MyMemory و امبدینگ HuggingFace خاموش‌اند؛ برای همین ترجمه‌ی کامل سند در این حالت کار نمی‌کند.

## سقف‌ها · Limits
برآورد مهندسی برای گوشی است و زیر بار سنگین آزمایش نشده.

| مورد | سقف |
|---|---|
| حافظه‌ی کاری (پیام) | ۳۰۰ |
| پیوست در هر پیام | ۱۰ |
| اندازه‌ی PDF / فایل دیگر (مگابایت) | ۱۵۰ / ۴۰ |
| مسئله‌ی حل‌شده در هر درخواست | ۱۰۰ |

## آزمون و ارزیابی · Tests and evaluation
۳۱ فایل آزمون (`test*.js`)؛ در v28.1 همه موفق‌اند. · *31 test files, all passing at v28.1.*

بازیابی (`node eval-retrieval.js`، ۴۱۴ پرسش، R@1): در املای متفاوت نرمال‌ساز و هم‌معنی پروژه ۹۵٫۹٪ و متن خام ۸۸٫۶٪. پرسش‌ها از خود متن ساخته شده‌اند، پس بازنویسی واقعی سنجیده نشده است. جزئیات و تصمیم‌ها: [`RESEARCH.md`](RESEARCH.md).

## تاریخچه‌ی نسخه‌ها · Version history

### نسخه ۲۸٫۱ · v28.1
| تغییر · Change | دلیل · Reason |
|---|---|
| بازتاب ایمنی گسترده‌تر (safety.js) · Wider safety reflex | از ۱۶ جمله‌ی خطرِ آزمایشی ۱۰ تا دیده نمی‌شد · 10 of 16 risk phrasings were missed |
| ایمنی پیش از پیوست (chat-controller.js) · Safety before attachments | پیام همراه فایل از بازتاب ایمنی رد نمی‌شد · Messages with a file skipped the check |
| نقشه‌ی وضعیت ماژول‌ها (status.js ← architecture.html) · Module status map | ادعای «ساخته شده» باید از کد و آزمون بیاید · Status must come from code and tests |
| برچسب `undefined` و هم‌پوشانی نقشه‌ی مغز · Brain map label and overlap fix | قشر کمربندی برچسب نداشت و نام‌ها روی هم می‌افتادند · Missing label, colliding names |
| بازنویسی README و CONTRIBUTING · Docs rewritten | ادعای «فقط با درخواست تو به اینترنت» با کد نمی‌خواند · The web-access claim did not match the code |

### نسخه ۲۸ · v28
| تغییر · Change | دلیل · Reason |
|---|---|
| دستیار پایش خطا (monitor.js) · Error monitor | نویز لاتین و سطرهای فهرست در خلاصه می‌آمد · OCR noise and contents lines leaked into summaries |
| شکستن سطر در نمای متن · Wrapping text view | متن از لبه‌ی صفحه بریده می‌شد · Text was clipped |

### نسخه ۲۷ · v27
| تغییر · Change | دلیل · Reason |
|---|---|
| خلاصه‌ی پنج‌سطحی از سراسر متن با زنجیره‌ی علت (condense.js) · Five-level causal summaries | خلاصه باید کل سند و «چرا» را برساند · Cover the whole document and the why |
| نقشه‌ی زنده با دو تم؛ حذف نمودار Mermaid · Live two-theme map replaces Mermaid | نمودار ناخوانا و جهت دکمه‌ها گیج‌کننده بود · Unreadable, confusing controls |
| بازچینش علمی اندام‌ها؛ زبان به چپ رفت · Lateralisation corrected, syntax moved left | دقت علمی · Accuracy |
| کلید OCR · OCR switch | صفحه‌های تصویری بی‌صدا جا می‌ماندند · Image pages were silently missed |
| بازتاب ایمنی، مشاور، مرور فعال · Safety reflex, advisor, active recall | مشاوره و مطالعه · Counsel and study |
| سقف‌های تازه · Raised limits | کار طولانی‌تر · Longer sessions |

### نسخه ۲۶ · v26
| تغییر · Change | دلیل · Reason |
|---|---|
| فهم بیان طبیعی خلاصه و نکته (file-intent.js) · Natural summary phrasing | «خلاصه فایل آخر که ارسال شد» گزارش وظیفه برمی‌گرداند · Returned a task report |
| درخواستِ فقط‌خلاصه دیگر برنامه‌ی چندنیتی نیست · Summary-only requests are not planned | برنامه‌ریز جواب واقعی نمی‌داد · No real answer |
| ماندن آخرین فایل پس از بارگذاری دوباره (focus.js) · Last file survives reload | کانون فایل گم می‌شد · Focus was lost |
| نقشه‌ی اندام‌ها و جسم پینه‌ای (anatomy.js، cortex.js) · Organ map and wiring | ماژولاریتی، مسیر قابل‌دیدن، مهار خطای اندام فرعی · Modularity, trace, fault isolation |

### نسخه ۲۵ · v25
| تغییر · Change | دلیل · Reason |
|---|---|
| دستیار تلفیق (fusion.js) با زیردستیارهای فهم، بازیاب، اثبات‌گر و داور؛ دستور «تلفیق: …» · Fusion assistant with sub-agents | هم‌راستایی کتاب، منبع، حافظه، BM25 و منطق · Align retrieval, memory and logic |
| پیگیری سؤال («بیشتر توضیح بده»، «کاربردش چیست») و اثبات از گفته‌های کاربر · Follow-ups and proofs from conversation | فهم پرسش وابسته به گفتگو · Context-dependent prompts |
| BM25 + سه‌حرفی + بازخورد شبه‌مرتبط با RRF · Rank fusion | بازیابی مقاوم‌تر (هنوز ارزیابی کمّی نشده) · More robust retrieval (not yet benchmarked) |
| حجم لمسی هر لایه و هر منبع (memory-size.js)؛ جداکردن داده‌ی نمونه · Touchable sizes; sample records shown apart | شفافیت گزارش · Honest reporting |

### نسخه ۲۴ · v24
| تغییر · Change | دلیل · Reason |
|---|---|
| حافظه‌ی رویدادی و معنایی تا ۱۰۰ پیام (session-memory.js): «پیام ۵ چه بود»، «درباره‌ی X چه گفتیم»، «خلاصه گفتگو»، «اسم من چیست» · Episodic and semantic working memory | پاسخ‌گویی به کل گفتگو · Answer about the whole conversation |
| نمایشگر حافظه‌ی کاری؛ پاک‌شدن با چت جدید · Working-memory meter, cleared on new chat | دیده‌شدن مصرف حافظه · Make usage visible |
| کش LRU با TTL برای «وب:» و «عمیق:»، نسخه‌ی قبلی هنگام قطعی · LRU web cache, stale-if-error | کم‌کردن درخواست شبکه · Fewer network requests |
| صف سریالی پیام‌ها · Serial message queue | پیام‌های پشت‌سرهم به نوبت اجرا شوند · Process messages in order |
| «خلاصه بده از فایل بالا» به خواننده می‌رسد · Natural summary phrasing | به برنامه‌ریز چندنیتی می‌رفت · It went to the planner |

### نسخه ۲۳ · v23
| تغییر · Change | دلیل · Reason |
|---|---|
| خلاصه‌ی کامل در ۶ تا ۲۰ بخش، متناسب با تعداد صفحه؛ «خلاصه کتاب در ۷ بخش» و دکمه‌های ➖ ➕ · Proportional, adjustable multi-section summary | خلاصه‌ی قبلی کوتاه بود · The earlier summary was too short |
| جمله‌ها بریده نمی‌شوند؛ نشانه‌های خراب فونت (▤) پاک می‌شوند · No truncation; broken bullet glyphs removed | متن در گوشی ناخوانا و ناقص دیده می‌شد · Seen broken on the phone |
| دکمه‌ی «📕 متن کامل» · Full-text reader button | خواندن کل فایل با یک لمس · Read the whole file with one tap |
| خط «📌 منبع» با نام فایل و شماره‌ی صفحه‌ها · Exact source line | استناد در کار دانشگاهی · Academic citation |
| «گزارش حافظه» و حجم هر منبع (storage.js) · Storage report | دانستن اینکه چه چیزی چقدر جا گرفته · Show what occupies space |
| CONTRIBUTING.md و این جدول‌ها · Contributor guide and history | مستندسازی پژوهش · Research documentation |

### نسخه ۲۲ · v22
| تغییر · Change | دلیل · Reason |
|---|---|
| دستیار خواننده (reader.js): خلاصه، موضوع، فصل، فهرست، نکته‌ها، پرسش از فایل · Reader assistant | سؤال درباره‌ی PDF از اینترنتِ بی‌ربط جواب می‌گرفت · PDF questions got unrelated web answers |
| جواب خودکار به سؤالِ همراه فایل · Deferred answer to the attached question | سؤال همراه PDF کنار گذاشته می‌شد · It was being dropped |
| واژه‌نامه‌ها، حل‌کننده‌ها و منطق داخلی در خواننده · Lexicons, solvers, logic | تقویت فهم و استدلال بدون مدل بیرونی · Stronger answers without external models |
| حالت پژوهشی (research.js): API، MyMemory، امبدینگ و OCR خاموش · Research mode | پژوهش دانشگاهی بدون مدل بیرونی؛ PDF اسکنی خوانده نمی‌شود · No external models; scanned PDFs are not read |

### نسخه ۲۱ · v21
شماره‌ی کش `sw.js` برابر v21.0 بود؛ فهرست تغییرها در مخزن ثبت نشده است.
The service-worker cache was v21.0; no change list was recorded.

### نسخه ۲۰ · v20
| تغییر · Change | کاربرد · Purpose |
|---|---|
| کتابخانه‌ی چندکتابی · Multi-book library | نگه‌داشتن چند کتاب با شماره · Keep several numbered books |
| ترجمه‌ی کامل سند (doc-translate.js) · Whole-document translation | ترجمه‌ی صفحه‌به‌صفحه و دانلود؛ در حالت پژوهشی خاموش · Page-by-page; off in research mode |

### نسخه‌های پیشین · Earlier versions
دلیل‌ها فقط تا جایی نوشته شده که از مستندات مخزن برمی‌آید. · Purposes are stated only as far as the repository documents them.

| نسخه · Version | تغییر · Change |
|---|---|
| v18 | روتر چندنیتی، کالیبراسیون اطمینان، تقویت تجزیه و منطق فارسی، اصلاح OCR، کانتکست بلندتر، ۶ لایه‌ی حافظه (از test-v18.js) · Multi-intent router, calibration, parser/logic upgrades, longer context, 6-layer memory |
| v16 | آزمون منطق شرطی و شواهد (test-v16.js) · Conditional logic and evidence tests |
| v11 | پروژه‌های کدنویسی، اصلاح خطای نحوی، کنواس · Coding projects, syntax fixes, canvas |
| v10 | دستیار کدنویسی و کنواس · Coding assistant and canvas |
| v9 | دستیار دستور زبان و توکنایزر · Grammar and tokenizer assistants |
| v8 | دستیار وب · Web assistant |
| v7 | توکن فارسی خوانا · Readable Persian tokens |
| v6 | مسیریاب ریاضی و منطق · Math and logic routing |
| v5 | بازیابی معنایی · Semantic retrieval |
| v1–v4, v12–v15, v17, v19 | ثبت نشده · Not recorded |

## حجم فایل‌ها · File sizes
نسخه‌ی ۲۸٫۱، بدون README.md: **۱۷۱ فایل — 6.67 MB**

<details><summary>فهرست کامل · Full list</summary>

| File | Size |
|---|---|
| `alireza-yazdi-mini.bin` | 4.15 MB |
| `chunks.js` | 461.6 KB |
| `architecture.html` | 334.8 KB |
| `brain.jpg` | 236.8 KB |
| `lex-fa-syn.json` | 179.9 KB |
| `alireza-yazdi-atlas-train.jsonl` | 105.2 KB |
| `atlas-data.js` | 104.9 KB |
| `neurosym.js` | 95.5 KB |
| `icon-512.png` | 51.5 KB |
| `alireza-yazdi-mini.json` | 49.0 KB |
| `icon-maskable-512.png` | 42.1 KB |
| `fa-lex.js` | 30.6 KB |
| `reader.js` | 29.8 KB |
| `reason.js` | 23.0 KB |
| `fa-logic.js` | 22.0 KB |
| `coder-projects.js` | 20.8 KB |
| `router.js` | 20.7 KB |
| `knowledge.js` | 17.9 KB |
| `coder-site.js` | 17.6 KB |
| `hybrid.js` | 16.9 KB |
| `nader-lex.json` | 16.6 KB |
| `book.js` | 16.2 KB |
| `icon-192.png` | 16.0 KB |
| `fa-parse.js` | 15.6 KB |
| `doc-translate.js` | 14.1 KB |
| `apple-touch-icon.png` | 13.6 KB |
| `test-v18.js` | 13.2 KB |
| `status.js` | 12.9 KB |
| `assistant.js` | 12.7 KB |
| `index.html` | 12.5 KB |
| `chat-steps.js` | 12.2 KB |
| `semantic.js` | 11.3 KB |
| `skills.js` | 10.8 KB |
| `web.js` | 10.8 KB |
| `llm-worker.js` | 10.6 KB |
| `logic-parse.js` | 10.3 KB |
| `fusion.js` | 10.0 KB |
| `session-memory.js` | 9.9 KB |
| `attach.js` | 9.9 KB |
| `engine.js` | 9.8 KB |
| `model-manager.js` | 9.8 KB |
| `mathx.js` | 9.7 KB |
| `coder-fix.js` | 9.5 KB |
| `translator.js` | 9.2 KB |
| `map-cinema.svg` | 9.0 KB |
| `canvas.js` | 8.9 KB |
| `map-minimal.svg` | 8.9 KB |
| `evidence.js` | 8.9 KB |
| `style.css` | 8.7 KB |
| `exam.js` | 8.6 KB |
| `expert-lang.js` | 8.6 KB |
| `scales.js` | 8.4 KB |
| `lex-fa-en.json` | 8.4 KB |
| `chat-files.js` | 8.1 KB |
| `grammar.js` | 7.9 KB |
| `agents.js` | 7.9 KB |
| `coder.js` | 7.7 KB |
| `RESEARCH.md` | 7.6 KB |
| `app.js` | 7.6 KB |
| `chat-view.js` | 7.1 KB |
| `storage.js` | 6.9 KB |
| `condense.js` | 6.6 KB |
| `planner.js` | 6.5 KB |
| `anatomy.html` | 6.4 KB |
| `turing.html` | 6.2 KB |
| `learn.js` | 6.1 KB |
| `chat-chips.js` | 6.0 KB |
| `coder-lib.js` | 6.0 KB |
| `logic-engine.js` | 5.9 KB |
| `fa-token.js` | 5.7 KB |
| `memory-manager.js` | 5.5 KB |
| `CONTRIBUTING.md` | 5.3 KB |
| `test-reader.js` | 5.1 KB |
| `sources-ui.js` | 5.0 KB |
| `natural.js` | 4.9 KB |
| `chat-settings.js` | 4.9 KB |
| `tone.js` | 4.9 KB |
| `sources.js` | 4.9 KB |
| `anatomy.js` | 4.7 KB |
| `lang-en.json` | 4.6 KB |
| `lex-fa-ant.json` | 4.5 KB |
| `test-logic.js` | 4.4 KB |
| `chat-controller.js` | 4.4 KB |
| `test-coder.js` | 4.3 KB |
| `logic-solve.js` | 4.3 KB |
| `conversation-manager.js` | 4.3 KB |
| `test-reason.js` | 4.2 KB |
| `chat-intents.js` | 4.0 KB |
| `tokenizer.js` | 4.0 KB |
| `norm.js` | 3.8 KB |
| `test-brain.js` | 3.8 KB |
| `brain-map.js` | 3.7 KB |
| `sw.js` | 3.7 KB |
| `exam-sample-1.txt` | 3.4 KB |
| `test.js` | 3.4 KB |
| `lab.js` | 3.2 KB |
| `test-semantic.js` | 3.2 KB |
| `brain.js` | 3.2 KB |
| `agent-executor.js` | 3.1 KB |
| `logic-lex.js` | 3.1 KB |
| `lang-fa.json` | 3.0 KB |
| `math-notes.json` | 2.9 KB |
| `wordmath.js` | 2.9 KB |
| `test-cortex.js` | 2.7 KB |
| `monitor.js` | 2.6 KB |
| `test-token.js` | 2.5 KB |
| `brain-intent.js` | 2.5 KB |
| `test-web.js` | 2.4 KB |
| `test-session.js` | 2.4 KB |
| `exam-solvers.js` | 2.4 KB |
| `test-doc-translate.js` | 2.4 KB |
| `test-parser.js` | 2.3 KB |
| `bm25.js` | 2.3 KB |
| `cortex.js` | 2.3 KB |
| `bench.js` | 2.2 KB |
| `test-fusion.js` | 2.1 KB |
| `eval-retrieval.js` | 2.1 KB |
| `task-planner.js` | 2.1 KB |
| `idb-store.js` | 2.1 KB |
| `logic-cond.js` | 2.1 KB |
| `safety.js` | 2.1 KB |
| `expert-core.js` | 2.1 KB |
| `test-sources.js` | 2.0 KB |
| `test-grammar.js` | 2.0 KB |
| `test-condense.js` | 1.9 KB |
| `eval-decoding.js` | 1.9 KB |
| `study.js` | 1.9 KB |
| `test-chat.js` | 1.9 KB |
| `file-intent.js` | 1.8 KB |
| `logic-form.js` | 1.8 KB |
| `memory-size.js` | 1.8 KB |
| `test-safety.js` | 1.7 KB |
| `exam-sample-2.txt` | 1.6 KB |
| `test-hybrid.js` | 1.6 KB |
| `test-book.js` | 1.6 KB |
| `chat-book.js` | 1.6 KB |
| `editor.js` | 1.6 KB |
| `test-learn.js` | 1.5 KB |
| `modes.js` | 1.4 KB |
| `brain-setup.js` | 1.4 KB |
| `test-agents.js` | 1.4 KB |
| `advisor.js` | 1.3 KB |
| `bench-dev.txt` | 1.3 KB |
| `test-exam.js` | 1.3 KB |
| `quality.js` | 1.3 KB |
| `ocr-switch.js` | 1.2 KB |
| `memory-samples.js` | 1.2 KB |
| `test-monitor.js` | 1.2 KB |
| `eval-semantic.js` | 1.2 KB |
| `test-router.js` | 1.1 KB |
| `memory.js` | 1.1 KB |
| `.github/workflows/unzip.yml` | 1.1 KB |
| `bench-test.txt` | 1.0 KB |
| `test-scales.js` | 1.0 KB |
| `focus.js` | 1.0 KB |
| `eval-exam.js` | 0.9 KB |
| `test-assistant.js` | 0.9 KB |
| `tool-registry.json` | 0.8 KB |
| `test-planner.js` | 0.8 KB |
| `test-v16.js` | 0.7 KB |
| `server.js` | 0.7 KB |
| `conversation.js` | 0.7 KB |
| `manifest.webmanifest` | 0.7 KB |
| `test-html.js` | 0.6 KB |
| `research.js` | 0.5 KB |
| `package.json` | 0.4 KB |
| `eval-results.txt` | 0.4 KB |
| `pwa.js` | 0.3 KB |
| `eval-decoding-results.txt` | 0.3 KB |
| `gen-map.js` | 0.2 KB |
| `metadata.json` | 0.2 KB |

</details>
