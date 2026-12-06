# Arabic Native-Review Checklist

**Created:** 2026-06-08 (two-pillar website restructure)
**Status:** Awaiting native-speaker review before production deploy.

All Arabic prose on the restructured pages was produced by translation during the restructure, not by a native speaker. Per the project's history of Arabic mojibake/quality issues, **a native Arabic speaker should review the pages below before this branch is merged/deployed.** The page structure, RTL scaffolding (`dir="rtl"` / `dir="ltr"`), links, and the compliance footnotes (copied verbatim from the prior site) are already verified and do not need linguistic review.

## Pages with new/changed Arabic copy
- `ar/index.html` — full home reframe (two chapters)
- `ar/about/index.html` — rewritten About + new founder/author paragraph + reframed principles
- `ar/consulting/index.html` — student-only rewrite, em dashes removed
- `ar/books/index.html` — Books page, humanized, em dashes removed
- `ar/resources/index.html` — reframed from B2B to fully student-facing
- `ar/contact/index.html` — B2B lines removed, humanized

## Specific phrases flagged by the translators

### Home (`ar/index.html`)
1. **h1** "اكتشاف طريقك في مكان جديد." (for "Finding your footing in a new place"). Alternative: "إيجاد موطئ قدم في مكان جديد". Decide which reads better as a headline.
2. **Trust bar languages order** rendered "العربية · Français · English" (Arabic first) vs the EN order. Confirm the RTL-audience convention.
3. **Chapter labels** "الفصل الأول / الفصل الثاني" (Chapter one/two). Arabic doesn't always label page sections as "chapters"; consider "الجزء الأول/الثاني" or leaving them as eyebrow labels.

### Navigation (site-wide, all AR pages)
4. **"الاستشارات"** for the "Consulting" nav label. Standard term; confirm register for educational/career consulting.
5. **"الكتب"** for "Books" (carried from the Books page). Confirm.

### About (`ar/about/index.html`)
6. **h1** "نهج واضح ومنظّم لنجاح الطلاب في الحياة الأكاديمية." Dropped "experiential learning" from the headline; confirm or add "والتعلّم التجريبي".
7. **Realism principle** "نعمل مع الأشياء كما هي فعلاً" (We work with how things actually are). Alternative: "نتعامل مع الواقع كما هو".
8. **Gujarati spelling** "الغوجاراتية" vs "الغوجراتية" in the Language Capability section.

### Consulting (`ar/consulting/index.html`)
9. Page-header line "أخذ قرارات تشعر بالرضا عنها" (make choices you feel good about). Alternative: "اتخاذ قرارات مرضية".
10. Card 1 "بواقعية وطموح في آنٍ واحد" (realistic and ambitious at once). Confirm it reads naturally.

### Books (`ar/books/index.html`)
11. Intro split into three sentences ending "كلاهما يستحق ذلك." (Both deserve that). Confirm the rhythm/callback feels natural.

### Resources (`ar/resources/index.html`)
12. Section 2 heading "التعلّم التجريبي والتعاوني" (added "والتعاوني" to cover co-op). Confirm vs "التعلّم التجريبي" alone.
13. Card "تقييم بيئة العمل بموضوعية" for "Sizing Up a Workplace Honestly" — "بموضوعية" (objectively) vs "بصدق" (honestly).
14. Card "إجراء محادثات مهنية صادقة" for "Having Honest Career Conversations" — "صادقة" vs "واقعية".

### Contact (`ar/contact/index.html`)
15. Eyebrow "يسعدنا أن نسمع منك" (We'd love to hear from you). Confirm warmth/brand voice.
16. "إن كان سؤالك لا يزال في طور التشكّل" (If your question is still taking shape) — somewhat literal; a more idiomatic phrasing may be preferred.

## Added 2026-11-09 (v3.9.5, books copy and Associates disclosure)

New strings, written by translation, to confirm with a native speaker:

17. Books CTA eyebrow (`ar/books/index.html`): "هل تريد أن تعرف ما الذي سيصدر بعد ذلك؟" (Want to know what comes next?).
18. Books CTA text: "صدرت ثلاث قصص حتى الآن، والمزيد في الطريق، ومنها أول دليل للطلاب. إن كان هذا يلامس شيئًا فيك، أخبرنا، وسنُعلمك في اللحظة التي يتوفر فيها العنوان التالي."
19. Amazon Associates disclosure under the book grid: "بصفتها شريكًا في برنامج Amazon Associates، تحصل إيزي كلاريتي على عمولة من عمليات الشراء المؤهلة." Confirm the register, and whether to keep the program name in Latin script.
20. Home "We write" chapter (`ar/index.html`): "صدرت الآن أول ثلاث قصص مصوّرة، والأدلة الخاصة بالطلاب قيد الإعداد."
21. Footer brand line (all AR pages): "استشارات تعليمية للطلاب، إلى جانب كتب للأطفال، وأدلة للطلاب قيد الإعداد."

French strings from the same change, for a French reader's check: the CTA eyebrow "Vous voulez connaître la suite ?", the CTA text, the home sentence "Les trois premiers albums sont maintenant parus, et les guides pour étudiants sont en préparation.", the footer line, and the disclosure (Amazon's own French wording).

## Added 2026-12-06 (footer link to Help Nearby)

22. Footer brand column (all AR pages): "هل تحتاج إلى مساعدة يومية قريبة منك؟ Help Nearby دليل مجاني بلغة بسيطة لكل أنحاء كندا (بالإنجليزية والفرنسية)." (Need everyday help near you? Help Nearby is a free, plain-language guide for anywhere in Canada (in English and French).) The site name stays in Latin script because the site exists only in English and French.

French from the same change: "Besoin d'aide au quotidien près de chez vous ? Aide à proximité est un guide gratuit, en langage clair, pour tout le Canada."

## After review
Vijay will return with any corrections; apply them to the AR pages and re-run the em-dash / structure checks before merge.
