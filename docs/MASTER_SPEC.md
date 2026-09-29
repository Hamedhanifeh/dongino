# Dongino Master Spec v1.1

> Task: DNG-P0-001  
> Status: Working baseline / living specification  
> Version 1.1: SEO & public marketing surface added before public launch.

اصل حاکم: در صورت تعارض اسناد قدیمی دنگو با این سند، Master Spec جدید مرجع تصمیم‌گیری است.

## 1. هدف و چشم‌انداز محصول

Dongino یک Web App فارسی، RTL، Mobile-first و چندکاربره برای مدیریت مالی دورهمی‌ها و تعاملات مرتبط با دوستان است. هسته محصول باید محاسبه هزینه، سهم، پرداخت و تسویه را با دقت مالی قطعی انجام دهد؛ سپس روی همین هسته قابلیت‌های اجتماعی، رسانه‌ای، تحلیلی و هوشمند به‌صورت مرحله‌ای اضافه شوند.

چشم‌انداز بلندمدت: Dongino از یک Split-expense ساده فراتر برود و به فضای خصوصی مدیریت مالی و خاطرات دورهمی دوستان تبدیل شود، بدون اینکه قابلیت‌های اجتماعی یا AI اعتبار هسته مالی را تضعیف کنند.

## 2. اصول غیرقابل‌مذاکره محصول و توسعه

- Multi-user / Multi-tenant از روز اول؛ هیچ فرض Single-owner در معماری جدید مجاز نیست.
- مالکیت و Authorization بر پایه Workspace طراحی می‌شود تا همکاری و نقش‌های آینده قابل توسعه باشند.
- User و Friend دو Entity مستقل هستند. Friend ممکن است حساب Dongino نداشته باشد و بعداً به User واقعی Link/Claim شود.
- Git/GitHub منبع حقیقت کد است. Codex عامل اصلی کدنویسی و Sites عمدتاً ابزار UI/Prototype است.
- توسعه Atomic و Scope-preserving است: هر Task کوچک، تست‌پذیر، قابل Commit و قابل Rollback باشد.
- Future-ready, not future-built: معماری راه آینده را نبندد، اما Feature آینده زودتر از Phase خودش ساخته نشود.
- داده مالی authoritative هرگز از Cache یا AI استخراج نمی‌شود؛ Source of Truth و Validation قطعی هستند.
- Production مستقل از runtime اختصاصی Sites قابل Deploy باشد.
## 3. تجربه پایه و استانداردهای رابط

- UI فارسی و RTL؛ Mobile-first و Responsive.
- واحد پول: تومان؛ تمام Amountهای مالی در Backend/Database به‌صورت Integer.
- تاریخ قابل نمایش در UI به‌صورت شمسی؛ مدل ذخیره‌سازی تاریخ در معماری فنی نهایی تعیین می‌شود.
- طراحی مینیمال، سریع، مدرن و Fintech-like؛ Dark/Light واقعی.
- Loading، Skeleton، Empty، Error، Retry، Success و Offline state باید جزو Design System باشند.
- Accessibility پایه، Navigation روشن و پیام‌های خطای فارسی و قابل اقدام.
## 4. مدل مفهومی سطح بالا


| دامنه | اجزای نمونه | نقش |
| --- | --- | --- |
| Identity | User, Profile, Authentication, PaymentMethod | هویت و حساب واقعی کاربر |
| Workspace | Workspace, Membership, Role/Permission | مرز Tenant و همکاری |
| Social Graph | Friend, Friend↔User Link, Group, Invitation | دوستان و گروه‌های تکرارشونده |
| Finance | Gathering, Participant, Expense, ExpensePayment, ExpenseShare, Settlement | Source of Truth مالی |
| Verification | Financial checks, CalculationError, Health | اعتمادپذیری و تشخیص خطا |
| Media | Attachment, Receipt, Gallery, Avatar | Object storage و دسترسی خصوصی |
| Communication | Notification, Push, Gathering Chat | ارتباطات و رویدادها |
| Intelligence | OCR, Vision, Voice, Assistant | ورودی هوشمند با Draft/Confirmation |
| Analytics | Personal, Gathering, Group, Comparative | گزارش و تحلیل |
| Community | Discovery, Public activities, Block/Report | قابلیت عمومی آینده |
| Platform | Admin, Moderation, Audit, Ads/Subscription, Monitoring | مدیریت سرویس |

## 5. هویت، Tenant و Social Graph

هر User حساب واقعی دارد و می‌تواند Profile خود را داشته باشد. داده‌های عملیاتی داخل Workspace قرار می‌گیرند و Membership تعیین می‌کند چه Userهایی چه سطح دسترسی‌ای دارند.

- Profile شامل اطلاعاتی مانند نام و تاریخ تولد است؛ PaymentMethod از Profile جدا می‌ماند تا چند کارت/روش پرداخت و Visibility مستقل ممکن باشد.
- Friend یک موجودیت مالی/اجتماعی داخل Workspace است و الزاماً User نیست.
- مدل Friend باید از ابتدا امکان Link/Claim به User را بدون بازنویسی Finance فراهم کند.
- Group مجموعه تکرارشونده‌ای از Friend/Userها برای ساخت سریع Gatheringهای بعدی است.
- Platform Admin با Workspace roles یکی نیست و این دو سطح دسترسی نباید مخلوط شوند.
- Guest/Shared access برای Invite و لینک‌های امن Read-only طراحی می‌شود.
## 6. هسته مالی و Source of Truth

مفاهیم مالی ارزشمند نسخه قدیمی حفظ و Tenant-aware می‌شوند. Source of Truth مالی باید از داده‌های اصلی Expense/Payment/Share/Participant بازسازی‌پذیر باشد.

- Gathering ظرف اصلی یک دورهمی است و می‌تواند ده‌ها Expense داشته باشد.
- Payer و Consumer مستقل هستند؛ حضور در Gathering به معنی Share داشتن در همه Expenseها نیست.
- Multi-payer پشتیبانی می‌شود و مجموع ExpensePayment باید دقیقاً برابر Expense.total_amount باشد.
- Splitهای پایه: مساوی، افراد انتخابی، مبلغ اختصاصی، Quantity/Usage.
- مجموع ExpenseShare باید دقیقاً برابر Expense.total_amount باشد.
- تقسیم Integer باید Remainder را قطعی توزیع کند؛ نمونه 100 بین 3 نفر = 34، 33، 33.
فرمول‌های پایه:

TotalPaid = SUM(ExpensePayment)

ActualShare = SUM(ExpenseShare)

NetBalance = TotalPaid - ActualShare

NetBalance مثبت = طلبکار، منفی = بدهکار، صفر = تسویه.

## 7. Settlement و Finalization

- Settlement در سطح کل Gathering انجام می‌شود، نه جداگانه برای هر Expense.
- Debtorها و Creditorها بعد از Net شدن کل Gathering Match می‌شوند تا انتقال‌ها تا حد منطقی کم شوند.
- Finalize تنها زمانی مجاز است که Invariantهای مالی و Verificationهای لازم پاس شده باشند.
- Saveهای حساس مالی و Finalize باید Atomic باشند؛ Failure نباید داده نیمه‌کاره باقی بگذارد.
- Settlement می‌تواند وضعیت unpaid/paid و settled_at داشته باشد؛ مدل دقیق در Phase مالی نهایی می‌شود.
## 8. Triple Verification و Financial Integrity

Triple Verification نسخه قدیمی به‌عنوان اصل مالی حفظ می‌شود و در معماری جدید Tenant-aware و تست‌پذیر خواهد شد.

- Method A: محاسبه deterministic اصلی از Source of Truth.
- Method B: Ledger مستقل؛ Payment به‌عنوان Credit و Share به‌عنوان Debit، بدون reuse کردن Function اصلی A.
- Method C: Invariant + Reconstruction مستقل برای Expense، Gathering، Settlement و گزارش‌های مالی.
- برای Amountها Equality دقیق Integer لازم است؛ اختلاف حتی 1 تومان Failure است.
- Failure باید Finalize/Publish را Block کند، Transaction حساس را Rollback کند و خطای قابل تشخیص بسازد.
## 9. Error Diagnosis و Health

سیستم نباید فقط بگوید Verification Failed. خطا باید قابل فهم و قابل اصلاح باشد.

- CalculationError شامل محل خطا، Entity، code/category، پیام کاربر، پیام فنی، expected/actual/difference، suggested_action، fix_route، status و timestamps است.
- technical_message فقط برای سطح مدیریتی/فنی مجاز نمایش داده شود.
- هر خطای قابل اصلاح باید کاربر را مستقیم به محل اصلاح هدایت کند.
- Gathering Health حداقل سه حالت سبز/زرد/قرمز دارد.
- Auto Diagnosis در صورت Cache مشکل‌دار باید Repair واقعی انجام دهد، نه صرفاً Alert را ببندد.
## 10. Cache، Recalculation و Performance

Cache فقط ابزار Performance است و هرگز Source of Truth نیست.

- Cache باید rebuildable باشد و metadata شامل scope/entity، period، calculation_version، cache_version، last_rebuilt_at و status داشته باشد.
- Statusهای پایه: valid, dirty, rebuilding, failed.
- الگوی ممنوع: Old Cache + Change = New Cache برای داده‌های مالی حساس.
- الگوی مورد قبول: Event → Invalidate Scope → Rebuild From Source of Truth → Verify → Save Cache.
- تغییر یک Expense فقط Scope مرتبط، Gathering، افراد مرتبط و Summaryهای دوره مربوط را Dirty/Rebuild کند؛ کل تاریخ سیستم Recalculate نشود.
- MonthlyActualSpend از ExpenseShare بازسازی می‌شود.
- قبل از گزارش قطعی/Finalize، Cache موردنیاز باید current/valid باشد و Verification لازم پاس شود.
## 11. Privacy، Security و Authorization

- Backend باید Authorization را enforce کند؛ Hide کردن UI کافی نیست.
- Cross-tenant read/write باید با Policy و Test صریحاً مسدود شود.
- Secrets/Passwords در Frontend hardcode نمی‌شوند.
- Payment details، birthday، gallery، profile، shared links و analytics Visibility مستقل و privacy-safe دارند.
- Global discovery و leaderboard به‌صورت opt-in طراحی می‌شوند؛ Default برای exposure عمومی خاموش است.
- Community قبل از Block/Report/Rate limit/Moderation/Location privacy عمومی نمی‌شود.
- Secure shared tokens/slugs باید غیرقابل حدس، قابل Disable/Regenerate و محدود به Scope خود باشند.
## 12. Sharing، Invitations و Data Ownership

- Gathering invite link یکی از Flowهای اصلی رشد محصول است و Guest/member access باید کنترل‌شده باشد.
- Private Friend financial view و Gathering share view از مدل قدیمی حفظ اما با Identity/Privacy جدید بازطراحی می‌شوند.
- کاربر باید امکان Export داده‌های مجاز خود در قالب‌های مناسب مانند CSV/Excel/JSON را داشته باشد.
- Account/data deletion، media deletion و retention policy قبل از Production عمومی مشخص می‌شوند.
## 13. Media، Receipt و Gallery

- Media به‌صورت generic Attachment/Media infrastructure ساخته می‌شود؛ receipt_image ستون اختصاصی راه‌حل اصلی نیست.
- فایل‌ها در Object Storage قرار می‌گیرند؛ DB metadata/storage key/ownership/ACL را نگه می‌دارد.
- Base64 image در Database ممنوع است.
- Gallery خصوصی Gathering فقط برای اعضا/افراد مجاز قابل مشاهده است.
- Upload باید size/type validation، access control و image optimization داشته باشد.
## 14. AI / OCR / Voice / Assistant

AI هرگز authoritative financial write مستقیم انجام نمی‌دهد.

Pipeline حاکم: AI Input → Structured Draft → User Confirmation → Deterministic Validation → Transactional Save.

- OCR رسید می‌تواند line itemها را استخراج و برای Smart Receipt Splitting آماده کند.
- Voice از همان Draft/Confirmation pipeline استفاده می‌کند.
- Dongino Assistant در آینده از APIهای داخلی استفاده می‌کند؛ عملیات مالی mutating نیازمند confirmation است.
- Provider و Model دقیق AI در Phase مربوط و بر اساس هزینه/کیفیت/حریم خصوصی انتخاب می‌شود؛ اکنون قفل نمی‌شود.
## 15. Analytics و Reporting

- Personal analytics: خرج واقعی ماه، مبلغ پرداخت‌شده، دسته‌بندی، trend و تعداد Gathering.
- Actual Spend تعریف مالی‌اش ActualShare است، نه Amount Paid.
- Gathering analytics: total، average/person، category breakdown، largest expenses و اطلاعات مرتبط.
- Group analytics در نسخه بعدی.
- Global comparative leaderboard فقط در آینده و با opt-in صریح.
- گزارش‌های authoritative باید با Source of Truth reconcile شوند.
## 16. Notifications، Chat و Social

- Notification infrastructure generic باشد: type، recipient، actor، entity، scheduled_at، read_at و channel.
- Birthday notification، settlement reminder، invite، message و gallery upload می‌توانند روی همین زیرساخت سوار شوند.
- Private Gathering Chat قبل از Public Community ساخته می‌شود.
- Activity Feed ابتدا خصوصی و مرتبط با Workspace/Gathering است.
- Community/Discovery/Public chat تا آماده‌شدن Community Safety به تعویق می‌افتد.
## 17. Monetization و Platform

- Ads در MVP ساخته نمی‌شود و UX پایه حول جایگاه تبلیغ طراحی نمی‌شود.
- Free/Premium/Subscription/Ads می‌توانند بعداً بررسی شوند؛ Architecture نباید ورود Billing را غیرممکن کند.
- Platform Admin/Moderation/Monitoring از Workspace roles جدا هستند.
- Audit Log برای Actionهای حساس Tenant-aware است و Platform-level audit در موارد لازم جدا می‌ماند.
## 18. Deployment، Operations و Quality Gates

- Development، Staging و Production از هم جدا هستند.
- Database migration، seed/demo data، backup/restore، env/secrets و rollback strategy جزو سیستم توسعه‌اند.
- GitHub Actions پلتفرم baseline برای CI است و باید حداقل lint/typecheck/testهای لازم را اجرا کند؛ workflow و checkهای دقیق در Taskهای foundation مجاز بعدی ساخته می‌شوند.
- Vercel می‌تواند برای Development، Preview، Staging یا Early Production استفاده شود، اما نباید به dependency معماری تبدیل شود؛ Deploy مستقل روی یک Standard Linux VPS باید همیشه پشتیبانی شود.
- Application runtime و Core behavior نباید به Vercel-only services مانند proprietary Vercel KV، Blob، Cron، Edge-only runtime behavior یا سرویس مشابه وابسته باشند، مگر اینکه تصمیم صریح بعدی آن را مجاز کند.
- Persistent files/media نباید به filesystem سرور Application متکی باشند و Environment configuration باید portable بماند.
- مسیر مهاجرت موردنظر `Vercel initially → standard Linux VPS later` است و باید بدون Application rewrite ممکن باشد. Shataban Host مقصد VPS ترجیحی فعلی است، اما dependency معماری نیست و باید با هر Standard Linux VPS provider دیگری بدون redesign قابل جایگزینی باشد.
- Releaseهای حساس شامل migration/security/financial smoke checks هستند.
- Logging، error tracking، health checks و audit قبل از Launch عمومی باید وجود داشته باشند.
## 19. نقش ابزارهای AI


| ابزار | کار اصلی | نباید |
| --- | --- | --- |
| ChatGPT | Product architecture, roadmap, task design, review, decision gates | کدنویسی مستقیم Production به‌عنوان مسیر اصلی |
| Codex | Implementation, migrations, tests, refactor محدود و صریح، Git diff | تغییر خارج Scope یا تصمیم محصول بدون Spec |
| Sites | UI exploration, page prototype, visual flow | مالک هسته Finance/DB/Auth یا runtime اجباری Production |

هر Task اجرایی باید حداقل Tool، Scope، Context، Skills/Guards، Forbidden Changes، Tests و Definition of Done داشته باشد.

## 20. Scope Preservation Rule

- فقط فایل‌ها/ماژول‌های لازم برای Task فعلی تغییر کنند.
- Opportunistic refactor، cleanup و formatting خارج Scope ممنوع است.
- API/Schema مشترک بدون نیاز صریح Task تغییر نکند.
- اگر انجام Task نیازمند تغییر خارج Scope است، عامل اجرا باید قبل از آن موضوع را گزارش کند.
- بعد از Implementation، git diff بررسی و تغییرات غیرمرتبط حذف شوند.
- Task باید مستقل Commit و در صورت نیاز مستقل Rollback شود.
این Rule بعداً هم در AGENTS.md و هم در Scoped Change Guard Skill رسمی می‌شود.

## 21. Release Scope


| Release | محدوده |
| --- | --- |
| Foundation | Governance, repo, architecture, tenant/security foundation, design system |
| MVP | Account/Profile, Friends/Groups, Gathering/Invite, Expense/Splits, Settlement/Verification, Cache/Audit, core sharing/analytics |
| V1 | Production hardening, notifications/reminders, PWA/offline baseline, export/privacy maturity, receipt upload/OCR |
| V2 | Gallery, private chat, birthday, activity feed, smart receipt splitting, richer group analytics |
| V3+ | Voice/Assistant maturity, Community/Discovery/Public chat, opt-in leaderboard, gamification/year review, monetization |

## 22. Legacy Decision Map


| بخش قدیمی | تصمیم | توضیح |
| --- | --- | --- |
| Stage 1 Core finance | KEEP + ADAPT | حفظ مفاهیم مالی؛ افزودن Workspace/Tenant و معماری Production |
| Stage 2 Friend financial profile | KEEP + ADAPT | Actual Spend = ExpenseShare؛ Tenant-aware |
| Stage 2 secure friend/public links | MODIFY | ادغام با Identity/Guest/Privacy جدید |
| Stage 3 admin roles | REPLACE | تفکیک Platform Admin از Workspace roles |
| Stage 3 audit log | KEEP + ADAPT | Tenant-aware + platform audit در صورت نیاز |
| Stage 4 Triple Verification | KEEP + ADAPT | A/B/C مستقل، atomic failure، tenant-aware |
| Error Diagnosis | KEEP + ADAPT | Actionable errors + monitoring |
| Cache V2 | KEEP + ADAPT | Scoped rebuild/versioning، cache هرگز source of truth نیست |

## 23. مواردی که عمداً هنوز قفل نشده‌اند

- PostgreSQL remote provider و hosting topology، ORM/query builder و migration tool.
- Object Storage provider؛ abstraction باید provider-independent و S3-compatible باشد.
- Hosting provider و topology نهایی، subject to Stack/Deployment decisions و الزام قفل‌شده Deployment Portability.
- Observability، monitoring و error-tracking vendor.
- Realtime، queue/background jobs، cron و SMTP/email provider.
- OCR/AI/Voice provider.
- Push notification provider.
- Search provider، CDN topology و self-hosted database topology.
- مدل درآمدی دقیق و قیمت‌گذاری.

Stack Decision Gate ابتدای P1 با D014 و D015 تأیید شده است. baseline قفل‌شده شامل Next.js App Router، TypeScript strict mode، Node.js 24 LTS، pnpm، PostgreSQL استاندارد، Better Auth، Tailwind CSS، Vitest، Playwright و GitHub Actions است. PostgreSQL موتور authoritative پایگاه داده است و Supabase بخشی از Stack نیست. Business APIها و authorization/domain logic داخل Dongino می‌مانند؛ Better Auth فقط primitives احراز هویت را فراهم می‌کند و Workspace همچنان مرز اصلی ownership/authorization و multi-tenant isolation است.

Persistent media از abstraction مستقل از provider و سازگار با S3 استفاده می‌کند و به filesystem سرور Application متکی نیست. Providerهای Storage، Realtime، Jobs/Cron و Email همچنان deferred هستند. الزام‌های D013 بدون تغییر برقرارند: Vercel اختیاری است، Standard Linux VPS باید بدون application rewrite پشتیبانی شود و Shataban Host ترجیح فعلی است نه dependency معماری. P2 این Stack را مصرف می‌کند، آن را دوباره انتخاب نمی‌کند، و exact PostgreSQL query/migration abstraction و معماری Application/Domain/Data Model را نهایی می‌کند. سند canonical جزئیات و مرزها `docs/architecture/STACK.md` است.

## 24. SEO، Discoverability و Public Marketing Surface

Dongino دو سطح وب متمایز دارد: (1) خود Functional App برای کاربران و داده‌های خصوصی/احراز هویت‌شده، و (2) یک Public Marketing/SEO Surface برای معرفی محصول و جذب ارگانیک. Landing Page عمومی نباید جای خود اپ را بگیرد؛ فقط دروازه عمومی و قابل ایندکس محصول است.

- Public Landing Page باید مستقل از تجربه احراز هویت‌شده قابل Crawl و Index باشد و ارزش پیشنهادی، قابلیت‌های اصلی، اعتماد/حریم خصوصی و CTA واضح برای ورود یا ثبت‌نام را ارائه کند.
- Private/authenticated app routes و هر صفحه‌ای که برای جست‌وجوی عمومی ساخته نشده است نباید به‌طور ناخواسته Index شود.
- Technical SEO baseline قبل از Public Launch شامل title/meta description، canonical، sitemap.xml، robots.txt، Open Graph/social metadata، favicon/brand assets و structured data مناسب است؛ نوع دقیق Schema در Phase مربوط انتخاب می‌شود.
- HTML معنایی، Mobile-first بودن، Accessibility پایه و Performance/Core Web Vitals بخشی از آمادگی SEO هستند، نه تزئینات بعد از Launch.
- پس از تثبیت Domain، پروژه باید برای Search Console verification و ارسال Sitemap آماده باشد.
- Sites می‌تواند برای Prototype و طراحی Landing استفاده شود، اما Production implementation و Source of Truth همچنان در Git/GitHub باقی می‌ماند.
- انتخاب Framework، Hosting، Domain topology یا SEO provider در این Spec قفل نمی‌شود؛ این تصمیم‌ها در Phase فنی مربوط گرفته می‌شوند.
## 25. Definition of Done برای DNG-P0-001

- Vision، Scope و اصول محصول مکتوب شده‌اند.
- معماری مفهومی Multi-user/Multi-tenant و Workspace ثبت شده است.
- قواعد مالی قدیمی مهم بدون تغییر معنایی ثبت شده‌اند.
- Future features جایگاه نسخه‌ای دارند و وارد MVP نشده‌اند.
- Legacy requirements تعیین تکلیف شده‌اند.
- نقش ChatGPT/Codex/Sites و Scope Preservation ثبت شده است.
- تصمیم‌های فنی زودهنگام که هنوز شواهد کافی ندارند عمداً باز مانده‌اند.
پس از تأیید این سند، Task بعدی P0 باید ایجاد AGENTS.md و Guardrailهای اجرایی باشد.

## 26. تغییرات Master Spec


| نسخه | وضعیت | توضیح |
| --- | --- | --- |
| 1.0 | Draft for approval | تجمیع الزامات شش سند Legacy، تصمیم‌های جدید Multi-user/SaaS، Feature roadmap و قواعد توسعه. |
