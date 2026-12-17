<p align="center">
  <a href="https://heyhapi.com"><img src="assets/hapi.png" alt="Hapi, the assistant's character" width="150"></a><br>
  <a href="https://heyhapi.com"><b>heyhapi.com</b></a><br>
  <sub>Private beta, invite only · temporary demo address<br>نسخة تجريبية خاصة بالدعوة فقط · عنوان مؤقت للعرض</sub>
</p>

<h1 align="center">Hapi (حابي) · TAX-02</h1>

<p align="center">
<b>Team Phoenix</b> · Impact Hackathon – AI in Public Finance<br>
Track TAX-02: AI assistant for tax facilitations<br>
<a href="#العربية">العربية ↓</a>
</p>

> **Hapi tells every taxpayer which of Egypt's 2025–2026 tax facilitations applies to them, under which law and article, until when, and what to do next, in everyday Egyptian Arabic or English.**

## Start here

| If you have… | Open |
|---|---|
| 3½ minutes | [Demo video, English](Videos/Demo%20Video%20-%20English.mp4) · [عربي](Videos/Demo%20Video%20-%20Arabic.mp4) |
| 10 minutes | [Proposed solution deck, PDF](Decks/Proposed%20Solution%20-%20EN.pdf) · [عربي](Decks/Proposed%20Solution%20-%20AR.pdf) |
| The full detail | [Proposal, PDF](Proposal/Proposal%20-%20English.pdf) · [عربي](Proposal/Proposal%20-%20Arabic.pdf) |

## The problem

Taxpayers miss facilitations they already qualify for. The 2025–2026 packages (Laws 5, 6 and 7 of 2025 and Laws 148 to 153 of 2026) change income tax, VAT, stamp tax and state fees, each with its own conditions and deadlines. Eligibility depends on activity, turnover (for example the EGP 20 million ceiling in Law 6/2025) and the taxpayer's position. Today questions arrive by call centre, email, phone and walk-ins, so answers depend on a staff member being free, and the same questions are answered again and again.

The hard part is not a chat window. It is giving answers that are correct and backed by an article in force, declining instead of guessing, and staying current as new decrees appear.

## The solution

One dated knowledge base with two front doors.

**Public assistant (taxpayers).** Web chat, website widget and a WhatsApp demo with voice notes. Questions in colloquial Arabic or English, by text, voice or file.
- Answers adapt to the question: a verdict card (yes, no, it depends), numbered steps, key-figure tiles, or a quick check with tap options when the answer depends on facts the user hasn't given.
- Every point cites the law and article, and one tap opens the article text with an "in force" or "expired" badge.
- Knows when rules have ended (for example Law 5 of 2025) and points to the route that is still open.
- Says "not covered" instead of guessing, and hands over to staff with a summary when unsure.
- Personal numbers (national ID, tax registration, phone, email) are masked on our server before anything reaches the model. No sign-in.

**Staff console (Tax Authority employees).** Fast search across laws and guides with the source text side by side, an inbox of handed-over conversations with summaries, dashboards of top questions and gaps, and upload of new decrees without a rebuild.

**Already working:** a private beta at heyhapi.com. On our 328-question test set it passes 97%, 99.6% of citations hold up, and it correctly declined 43 of 43 out-of-scope questions.

## Requirements coverage

| Requirement in the TAX-02 brief | How Hapi meets it |
|---|---|
| Colloquial Arabic and English in; simple Arabic and English out | Arabic first with an English switch; language detection |
| Answer only from official sources, with references | Retrieval-only answering; refuses when no passage supports the answer; every citation opens the article |
| Effective date per answer; warn on expired facilitations | Each provision stored with start and end dates; expired rules flagged with the alternative |
| Guidance only, not a binding ruling | Fixed disclaimer on every answer |
| Polite apology and escalation | Confidence threshold, clarifying question, then handover ticket with summary |
| Add new decrees without rebuilding | Admin upload; parsing, indexing and versioning run automatically |
| Dashboard of most frequent questions | Top questions, answers and handovers, gaps and law updates, built only on masked question text |
| Text, voice, text file and scanned file input | Speech-to-text and Arabic OCR before retrieval |
| Three follow-up questions | Generated from the conversation and the retrieved rules |
| No personal data (Law 151/2020) | No ID fields; automatic masking; no uploads kept |
| Ready for the ETA website and call centre | REST API and embeddable web widget |
| External and internal tracks | Public chat and staff console on one knowledge base |
| Taxes only, not customs | Knowledge base limited to income tax, VAT, stamp tax and state fees |

## Architecture

```mermaid
flowchart LR
  subgraph Users
    T[Taxpayers<br>web chat · widget · WhatsApp demo]
    S[Tax Authority staff<br>console]
    A[Admins<br>decree upload]
  end
  subgraph Input[Input processing]
    I1[Speech-to-text]
    I2[Arabic OCR]
    I3[Language detection<br>and ID masking]
  end
  subgraph Engine[Answer engine]
    R[Retrieve, filter by date,<br>answer only from sources]
    C[Check citations;<br>refuse or hand over]
  end
  KB[(Knowledge base of<br>dated provisions)]
  O[Cited answer + disclaimer<br>+ 3 follow-ups]
  H[Handover ticket<br>with summary]
  D[Question dashboard<br>and REST API]
  T --> Input
  S --> Input
  Input --> R --> C
  R <--> KB
  A --> KB
  C --> O
  C --> H
  C --> D
```

**Open-source models only, from the Stage 2 MVP on.** The best open Arabic-capable model on our 328 test questions (candidates: Qwen3, Jais, ALLaM, Fanar), hosted first on rented GPUs with no personal data, then in an Egyptian data centre, then on government GPUs. The model sits behind one swappable interface. The private beta runs on a commercial model through that same interface.

**Proposed stack:** Python and FastAPI · FAISS or Chroma vector index · multilingual-e5 embeddings · Whisper speech-to-text · open Arabic OCR · React web front end with an embeddable widget and REST API.

## Team Phoenix

| Role | Member | Owns |
|---|---|---|
| Team lead, AI/ML lead | Marwa ElMasry | Retrieval, open models, accuracy evaluation. BSc Computer Science, Executive MBA, AI and ML diploma; 16 years of experience in data centres, data centre management and multi-cloud, with certifications; runs a WhatsApp Cloud API integration in production |
| Backend, integration and front-end | Ahmed Mohamed Fahmy Ahmed | APIs, integration, chat UI, staff console, dashboard |
| AI and ML junior developer | Nadeen | Data preparation, test question set, evaluation runs and model comparison. BSc Computer Science |

Answers are checked against the official law texts by the team, and an external tax reviewer is planned for Stage 2.

All members are Egyptian graduates, and nobody is employed by the Ministry of Finance, the Tax Authority, the Ministry of Communications or their affiliates.

## Four-week plan (Stage 2: 10 January – 4 February 2027)

| When | Work |
|---|---|
| Before 10 Jan | Beta already running; collect laws, decrees and guides; first 100 test questions; pick models |
| Week 1 · 10–16 Jan | Knowledge base and model: OCR, tag each provision with law, article and dates, search index, score open models on the 328 questions |
| Week 2 · 17–23 Jan | Assistant on the open model; website widget; voice and file input; WhatsApp demo |
| Week 3 · 24–30 Jan | Staff side: eligibility check, estimator, follow-ups, handover, console, dashboards, admin upload |
| Week 4 · 31 Jan–4 Feb | Full test set, privacy checks, demo video, technical report |
| Late Feb – March | User testing with real taxpayers, UX polish, finals rehearsal |

## Impact (proposed estimates)

| KPI | Today | With Hapi (proposed target) |
|---|---|---|
| Questions answered without staff | 0 of about 251,000 calls a year to 16395 | About 126,000 a year (60% of Hapi conversations) |
| Hours of service | Nobody answers around the clock | 24/7 |
| Cost per question answered | EGP 16–60 of staff time (estimate) | About EGP 2 of AI cost (measured in the beta) |
| Time to answer | Slow and uneven | Under 10 seconds |
| Citation accuracy | Not measured | 80% at MVP, 90% at pilot (prototype: 99.6%) |
| Correct refusals | Not measured | 95%+ (prototype: 43 of 43) |

Base case: about **EGP 1.3M saved a year**, payback in about 19 months, and **EGP 3.8–11.3M a year in new income tax per 1,000 newly formal firms**. All targets and savings are the team's proposed estimates, not official figures, and will be replaced with Tax Authority data when shared.

## Files

| Folder | File | What it is |
|---|---|---|
| `Videos/` | `Demo Video - English.mp4` · `Demo Video - Arabic.mp4` | Demo videos, 3 min 31 s, no sound |
| `Decks/` | `Proposed Solution - EN` · `Proposed Solution - AR` (`.pptx` and `.pdf`) | Proposed solution deck (animated PowerPoint and PDF) |
| `Decks/` | `Story Deck - English` · `Story Deck - Arabic` (`.pptx` and `.pdf`) | Illustrated story deck (animated PowerPoint and PDF) |
| `Proposal/` | `Proposal - English.pdf` · `Proposal - Arabic.pdf` | Full written proposal |
| `Dashboards/` | `Dashboards - English.html` · `Dashboards - Arabic.html` | Interactive dashboards mockup. Download and open in a browser |
| `Dashboards/screenshots/` | `en-*.png` · `ar-*.png` | One screenshot per dashboard view |

### Dashboards preview

<p>
<img src="Dashboards/screenshots/en-0-overview.png" alt="Leadership overview dashboard" width="49%">
<img src="Dashboards/screenshots/en-3-gaps.png" alt="Gaps and law updates dashboard" width="49%">
</p>

## Please note

- **Temporary name and look.** The name "Hapi", the domain heyhapi.com, the character and the colours are temporary. They only illustrate the proposal and may change.
- **Proposed estimates.** Savings, targets and impact figures are the team's proposed estimates, not official figures. Dashboard data is illustrative.
- **Try it:** [heyhapi.com](https://heyhapi.com) is the private beta. Access is by invitation only, and the private demo link is shared with the judges separately.
- Answers are guidance only, not a binding ruling. Hapi is not a Tax Authority service.

---

<div dir="rtl">

<h2 id="العربية">حابي · ملفات التقديم (TAX-02)</h2>

**فريق فينكس** · هاكاثون Impact – الذكاء الاصطناعي في المالية العامة · المسار TAX-02: مساعد ذكي للتسهيلات الضريبية

> **حابي يقول لكل ممول أي التسهيلات الضريبية المصرية في 2025–2026 تنطبق عليه، بأي قانون ومادة، وحتى متى، وما الخطوة التالية، بالعامية المصرية أو بالإنجليزية.**

### ابدأ من هنا

- 3 دقائق ونصف: [فيديو العرض بالعربية](Videos/Demo%20Video%20-%20Arabic.mp4)
- 10 دقائق: [عرض الحل المقترح PDF](Decks/Proposed%20Solution%20-%20AR.pdf)
- التفاصيل كاملة: [المقترح المكتوب PDF](Proposal/Proposal%20-%20Arabic.pdf)

### المشكلة

يفوت الممولين تسهيلات يستحقونها لأن القواعد موزعة على تسعة قوانين وقرارات كثيرة، لكل منها شروط ومواعيد، والإجابة اليوم تتوقف على وجود موظف متاح.

### الحل

قاعدة معرفة واحدة مؤرخة ببابين: مساعد للممولين (دردشة على الويب، أداة على موقع المصلحة، وعرض تجريبي على واتساب بالرسائل الصوتية) ولوحة للموظفين (بحث سريع في النصوص، صندوق إحالات بملخص، لوحات متابعة، ورفع القرارات الجديدة بدون إعادة بناء).

- كل نقطة تذكر القانون والمادة، وضغطة واحدة تفتح نص المادة مع حالة «سارٍ» أو «منتهٍ».
- يعرف القوانين المنتهية ويشير إلى البديل المتاح.
- يقول «غير مشمول» بدل التخمين، ويحيل إلى موظف بملخص عند الشك.
- تُخفى الأرقام الشخصية على خادمنا قبل وصول أي نص إلى النموذج، وبدون تسجيل دخول.
- يعمل اليوم كنسخة تجريبية خاصة: نجاح 97% على 328 سؤال اختبار، ودقة 99.6% في الاستشهادات، ورفض صحيح لـ43 من 43 سؤالا خارج النطاق.
- **نماذج مفتوحة المصدر فقط من النسخة الأولية في المرحلة الثانية فصاعدا**، مع إمكانية الاستضافة داخل مصر وعلى بنية حكومية.

### الأثر (تقديرات مقترحة)

نحو 126 ألف سؤال سنويا يجاب عنها بدون موظف، وخدمة على مدار الساعة، ونحو 1.3 مليون جنيه توفير سنوي في الحالة الأساسية، و3.8 إلى 11.3 مليون جنيه ضريبة دخل جديدة سنويا لكل ألف منشأة تنضم للاقتصاد الرسمي. كلها تقديرات مقترحة من الفريق وليست أرقاما رسمية.

### الملفات

| المجلد | الملف | المحتوى |
|---|---|---|
| `Videos/` | `Demo Video - Arabic.mp4` · `Demo Video - English.mp4` | فيديو العرض (3 دقائق و31 ثانية، بدون صوت) |
| `Decks/` | `Proposed Solution - AR` · `Proposed Solution - EN` | عرض الحل المقترح (PowerPoint متحرك وPDF) |
| `Decks/` | `Story Deck - Arabic` · `Story Deck - English` | العرض القصصي المصور (PowerPoint متحرك وPDF) |
| `Proposal/` | `Proposal - Arabic.pdf` · `Proposal - English.pdf` | المقترح المكتوب كاملا |
| `Dashboards/` | `Dashboards - Arabic.html` · `Dashboards - English.html` | نموذج تفاعلي للوحات المتابعة، نزّله وافتحه في المتصفح |
| `Dashboards/screenshots/` | `ar-*.png` · `en-*.png` | صورة لكل لوحة |

### ملاحظات

- **الاسم والشكل مؤقتان.** اسم «حابي» والنطاق heyhapi.com والشخصية والألوان مؤقتة، وهي للتوضيح فقط وقد تتغير.
- **أرقام تقديرية مقترحة.** أرقام التوفير والأهداف والأثر تقديرات مقترحة من الفريق وليست أرقاما رسمية. بيانات لوحات المتابعة توضيحية.
- **جربه:** [heyhapi.com](https://heyhapi.com) هو النسخة التجريبية الخاصة. الدخول بالدعوة فقط، ويرسل رابط النسخة التجريبية الخاص إلى لجنة التحكيم بشكل منفصل.
- الإجابات للإرشاد فقط وليست رأيا ملزما، وحابي ليس خدمة تابعة لمصلحة الضرائب.

</div>
