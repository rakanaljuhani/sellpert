<div dir="rtl">

# خطة سيلبرت الجديدة: المرحلة الأولى (الأساس)

التاريخ: 2026-12-16. الحالة: **القرارات الخمسة معتمدة من راكان، ولم يُطبَّق من الخطة شيء.**

هذا المستند خطة فقط. لم يُنشأ أي جدول، ولم يُنشر أي كود، ولم يحصل أي اتصال بقاعدة البيانات القديمة أو الجديدة. الأرقام مأخوذة من قراءة ملفات المشروع عند النسخة `09cd105`، وليست فحصاً للنظام الشغال. وكل نقطة غير مؤكدة مكتوب عندها `NEEDS_CONFIRMATION`.

| المشروع | الرمز | القاعدة |
| --- | --- | --- |
| القديم | `urdyzbsukcuibadlaath` | يبقى شغالاً كما هو، ولا يُلمس |
| الجديد `sellpert-v2` | `mevutxzzekgklbtrvbdk` (فرانكفورت) | لا يُنشر عليه شيء إلا بموافقة صريحة من راكان |

## 1. الخلاصة

1. **قاعدة البيانات تبدأ من الصفر** بسبعة ملفات مرتبة بدل 384 ملفاً، وبـ39 جدولاً بدل 79.
2. **المحرك يُنقل**: ربط أمازون ونون وترينديول وسلة، والطلبات والرسوم والإعلانات والتكاليف، وعزل البيانات، والتحقق بخطوتين، وسجل التدقيق.
3. **الهوية والصلاحيات تُبنى من جديد** بثلاثة أنواع منفصلة: مدير المنصة، والتاجر وموظفوه، ومقدم الخدمة.
4. **مقدم الخدمة لا يرى أي رقم إلا بعقد نشط**، وفي حدود قنواته وخدماته، وللمشاهدة فقط. يرى أرقام مدة العقد، ومعها فترة سابقة يحددها التاجر في العقد.
5. **كل قناة وحدة مستقلة** بشكل موحد. إضافة قناة جديدة لا تغيّر الجداول الأساسية.
6. **الكود الجديد في مستودع مستقل وخاص**، ونشره منفصل تماماً عن النشر الحالي.
7. **لا تُنقل بيانات ولا مفاتيح** من القديم. التاجر يعيد ربط قنواته، والبيانات تنسحب من القنوات من جديد.

### القرارات المعتمدة من راكان (2026-12-16)

| # | الموضوع | القرار | السبب |
| --- | --- | --- | --- |
| 1 | مكان الكود الجديد | مستودع جديد خاص باسم `sellpert-v2` | المستودع الحالي عام، والدمج في فرعه الرئيسي يقدر يشغّل النشر الحالي (القسم 5) |
| 2 | التحقق بخطوتين | إلزامي لكل الحسابات | سياسة حماية البيانات عند أمازون تطلبه لكل حسابات المستخدمين |
| 3 | أرقام ما قبل العقد | يراها مقدم الخدمة لفترة سابقة يحددها التاجر في العقد، مثل 90 يوماً | تساعده على فهم وضع المتجر، والتاجر هو من يحدد طولها (القسم 3.4) |
| 4 | البيانات الحالية | نبدأ بدون نقل بيانات ولا مفاتيح، والتاجر يعيد ربط قنواته | البيانات الحالية تجريبية، ونسخ مفاتيح الربط قد يقطع ربط سلة في النظام القديم |
| 5 | عنوان الموقع وقت التجربة | عنوان فرعي مستقل. الاسم نفسه يُحدد قبل تسجيله عند أمازون وسلة | العنوان الحالي يبقى للنظام القديم |

اعتماد هذه القرارات لا يعني بدء التنفيذ. إنشاء المستودع، وأول تطبيق على المشروع الجديد، وكل نشر، يحتاج موافقة منفصلة.

### خارج هذه المرحلة

- ربط المخزون بين القنوات: مقترح لم يُعتمد، ولا يوجد له أي جدول أو كود في هذه الخطة.
- شاشات لوحة التاجر وربط زد (المرحلة الثانية)، وشاشات السوق والطلبات والعروض (الرابعة)، والدفع (الخامسة)، والأرقام الموثقة والتقييمات (السادسة).

## 2. جرد الموجود

### 2.1 ملفات تحديثات قاعدة البيانات

عددها 384 ملفاً، منها **189 ملفاً تعليقات فقط** أُضيفت لمطابقة التاريخ القديم. الباقي **195 ملفاً حقيقياً**.

**لا يُنسخ أي ملف كما هو إلى المشروع الجديد.** عبارة "يُنقل" هنا معناها أن القاعدة أو الحساب يُعاد كتابته على الجداول الجديدة ومعه اختباره. السبب:

- أربعة ملفات فيها رابط المشروع القديم مكتوباً داخل المهام المجدولة. لو شُغّل التاريخ القديم على المشروع الجديد، فالمهام المجدولة في الجديد ستنادي المشروع القديم. الملفات هي: `20260802193000` و`20260803145000` و`20260803294900` و`20260804223236`.
- كثير من الملفات يصلح ملفات قبله، فنقلها كلها ينقل الخطأ وتصحيحه معاً.

| المجموعة | العدد | القرار |
| --- | --- | --- |
| إعادة بناء التاريخ القديم | 10 | يُشال |
| أومنيفول | 7 | يُشال |
| الكتابة على القنوات وأسئلة العملاء | 9 | يُشال |
| إدارة الوكالة وطلبات الخدمة وعمولتها | 17 | يُشال |
| تحليلات خارج النسخة الأولى | 26 | يُشال |
| التحقق بخطوتين | 4 | يُنقل مع تشديد |
| سجل التدقيق والبلاغات والخصوصية | 12 | يُنقل |
| حدود الصلاحيات في الواجهة البرمجية | 15 | يُنقل كقاعدة من أول ملف |
| حجب بيانات المشترين والردود الخام | 6 | تُستبدل بعدم الحفظ أصلاً |
| الربط والمزامنة والمفاتيح | 17 | يُنقل كنظام عام لكل القنوات |
| استيراد الملفات | 7 | يُنقل لملفات الإعلانات فقط |
| التكاليف والرسوم والربحية | 10 | تُنقل التكاليف وقواعد الربح، ويُشال تقدير الرسوم |
| حسابات البيع والطلبات وبيانات القنوات | 18 | يُنقل بعد المراجعة |
| دليل المنتجات والمخزون | 11 | يُنقل الأساس، والباقات والمخزون المشترك يُشالان |
| الهوية وعزل التجار | 26 | تُعاد صياغته |
| ملفات التعليقات (`history_bridge`) | 189 | تُشال |
| **المجموع** | **384** | |

الملحق في آخر المستند يذكر كل ملف من الـ195 مرة واحدة تحت مجموعته.

### 2.2 الجداول

| القرار | الجداول القديمة |
| --- | --- |
| **يُنقل معناها إلى جداول جديدة** | `merchants`، `merchant_account_links`، `marketplace_accounts`، `platform_credentials`، `salla_connections`، `amazon_oauth_states`، `sync_queue`، `sync_logs`، `webhook_events`، `products`، `product_channel_mappings`، `product_platform_listings`، `product_platform_prices`، `orders`، `order_items`، `order_packages`، `returns`، `account_transactions`، `inventory`، `ad_metrics`، `performance_data`، `amazon_daily_sales`، `platform_file_uploads`، `import_diagnostics`، `audit_log`، `mfa_recovery_codes`، `mfa_recovery_attempts`، `merchant_legal_acceptances`، `account_closure_requests`، وبلاغات الأعطال |
| **تُشال: إدارة الوكالة** | `merchant_requests`، `service_request_*` (5)، `task_comments`، `merchant_notes`، `merchant_contract_terms`، `sync_requests`، `entry_sessions`، `nps_responses` |
| **تُشال: أومنيفول والكتابة على القنوات** | `omniful_*` (7)، `marketplace_action_logs`، `price_change_log`، `trendyol_customer_questions`، `trendyol_question_reply_attempts` |
| **تُشال: الباقات والمخزون المشترك** | `product_families`، `product_bundle_*` (2)، `inventory_pools`، `inventory_pool_links` |
| **تُشال: جداول تقدير الرسوم** | `platform_commission_rates`، `platform_fee_categories`، `platform_fulfillment_models`، `platform_other_fees`، `platform_shipping_tiers`، `merchant_platform_finance_settings` |
| **تُشال: خارج النسخة الأولى** | `bank_transactions`، `settlement_bank_matches`، `merchant_payout_schedule`، `sales_targets`، `budget_alerts`، `merchant_weekly_briefs`، `goods_received`، `inbound_shipments`، `inbound_shipment_items`، `platform_deals`، `product_performance_snapshots`، `notifications`، `app_settings`، وجدولا قفل الإصدار وحد البلاغات |

جداول تقدير الرسوم تُشال لأن الربح يُحسب من الرسوم الفعلية القادمة من القناة. إذا لم تصل الرسوم تظهر الربحية "غير مكتملة" بدل رقم مقدّر.

### 2.3 دوال الخادم (24 دالة)

| القرار | الدوال |
| --- | --- |
| **تُنقل وتُرتب كوحدات قنوات (7)** | `amazon-connect`، `sync-amazon`، `noon-connect`، `sync-trendyol`، `salla-oauth-callback`، `salla-sync`، `salla-webhook` |
| **تُنقل وتُدمج في النظام العام (6)** | `queue-worker`، `manage-marketplace-accounts`، `manage-platform-credentials`، `test-platform-connection`، `mfa-recovery`، `account-lifecycle` |
| **تُستبدل (2)** | `create-employee` بدعوات العضوية. و`admin-integration-settings` بإعدادات سرية يضيفها راكان في المشروع نفسه |
| **تُشال (9)** | `impersonate-merchant`، `admin-reset-merchant-password`، `create-merchant`، `manual-entry`، `pricing-request`، `activity-feed`، `manage-omniful-amazon`، `trendyol-actions`، `trendyol-webhook` |

ثلاث ملاحظات:

- `trendyol-webhook` يُشال لأن تسجيل الإشعارات تعديل في حساب التاجر عند ترينديول. البديل سحب دوري للبيانات.
- `sync-trendyol` يُنقل بدون جزء أسئلة العملاء.
- من `_shared` تُنقل ملفات أمازون ونون وسلة، وطلبات ومنتجات ومالية ومرتجعات ترينديول، وتشفير المفاتيح، والتحقق من الإشعارات، وتصدير بيانات الحساب. ويُشال كل ما يبدأ بـ`omniful`، و`trendyolPackageMutations`، و`trendyolPackageWorkflow`، و`trendyolInvoice`، و`trendyolQuestions`، و`trendyolQuestionInbox`، و`trendyolWebhook`.

### 2.4 الواجهة

| القرار | الأجزاء |
| --- | --- |
| **يُنقل من `src/lib` مع اختباراته** | `orderProfit`، `financialSummary`، `catalogIdentity`، `dataLineage`، `importArchive`، `passwordPolicy`، `accountSecurity`، `mfaRecovery`، `clientIncident`، `apiMonitoring`، `authErrors`، `userError`، `formatters`. ومن `platformParsers` قارئات الإعلانات فقط: `parseNoonAds`، `parseTrendyolAds`، `parseAmazonCampaigns`، `parseAmazonAds` |
| **تُبنى من جديد أبسط** | الدخول، واستعادة كلمة المرور، وأمان الحساب، والرئيسية، والطلبات، والمنتجات، والإعلانات، والربحية، والربط، والإعدادات |
| **تُشال: إدارة الوكالة** | `src/pages/admin` كاملاً (28 ملفاً)، و`AdminPanel`، والدخول باسم التاجر، والمهام، وطلبات التسعير |
| **تُشال: الكتابة على القنوات** | `TrendyolActionCenter`، `TrendyolPublishWizard`، `OmnifulAmazonTrialCard`، `trendyolOrderWorkflow` |
| **تُشال: الصفحات المخفية** | خطة العمل، وخدمة العملاء، وتذاكر الدعم، وسجل النشاط، ومركز المتابعة، ومركز المساعدة، والفريق بشكله الحالي، ومقارنة المنتجات |
| **تُشال: ملفات قديمة** | `src/lib/database.types.ts` يُولَّد من جديد من القاعدة الجديدة، و`supabase-schema.sql` |

إدارة موظفي التاجر نفسها تبقى، لكن بشاشة جديدة على نظام الدعوات.

### 2.5 تغطية القنوات اليوم

هذا ما يظهر في الكود. عمله الفعلي مع حسابات حقيقية `NEEDS_CONFIRMATION`.

| القناة | الموجود | الناقص للوحة التاجر |
| --- | --- | --- |
| ترينديول | الطلبات، الشحنات، المرتجعات، المالية، المخزون، المنتجات | التقييمات، والإعلانات من ملف |
| أمازون | الربط الرسمي، الطلبات، المعاملات المالية (السوق السعودي) | المرتجعات، المخزون، المنتجات، الإعلانات، التقييمات |
| سلة | الربط، الطلبات، المنتجات، الإشعارات. ويُحفظ أول منتج فقط من كل طلب | كل منتجات الطلب، المرتجعات، الرسوم، التقييمات |
| نون | الربط والتحقق منه فقط | كل المزامنة. والإعلانات من ملف فقط |
| زد | لا شيء | كل شيء (المرحلة الثانية) |

**التقييمات غير موجودة في أي قناة**، وهي من متطلبات لوحة التاجر. هذا عمل جديد يحتاج بحثاً في كل قناة عن مصدر رسمي لها.

## 3. قاعدة البيانات الجديدة

### 3.1 الملفات

| الملف | محتواه |
| --- | --- |
| `01_core` | إغلاق الصلاحيات الافتراضية، القسم الداخلي `security`، سجل التدقيق |
| `02_identity` | المستخدمون، المدراء، التجار وموظفوهم، مقدمو الخدمات، الدعوات |
| `03_channels` | القنوات، حسابات البيع، المفاتيح المشفرة، المزامنة |
| `04_commerce` | المنتجات، الطلبات، الرسوم، الإعلانات، المخزون، التقييمات، التكاليف |
| `05_contracts` | الخدمات، العقود، النطاق، دوال القراءة لمقدم الخدمة |
| `06_privacy` | استرجاع التحقق بخطوتين، الموافقات القانونية، إغلاق الحساب، الأعطال |
| `07_jobs` | المهام المجدولة والتنظيف الدوري |

بعد اعتمادها، كل تغيير لاحق ملف جديد صغير، ولا يُعدَّل ملف سبق تطبيقه.

### 3.2 الجداول (39)

| القسم | الجداول |
| --- | --- |
| الهوية (8) | `profiles`، `platform_admins`، `merchants`، `merchant_members`، `providers`، `provider_members`، `provider_services`، `invitations` |
| القنوات (8) | `channels`، `channel_accounts`، `sync_jobs`، `sync_runs`. وداخل `security`: `channel_credentials`، `connection_attempts`، `sync_state`، `webhook_events` |
| بيانات البيع (13) | `products`، `product_costs`، `listings`، `orders`، `order_items`، `shipments`، `returns`، `finance_transactions`، `inventory_levels`، `ad_metrics_daily`، `rating_snapshots`، `file_imports`، `daily_channel_metrics` |
| العقود (4) | `services`، `service_sections`، `contracts`، `contract_scopes` |
| الحوكمة (6) | `legal_acceptances`، `closure_requests`. وداخل `security`: `audit_log`، `mfa_recovery_codes`، `mfa_recovery_attempts`، `client_incidents` |

قواعد تسري على كل الجداول:

- القسم `security` غير متاح للمتصفح إطلاقاً، والقراءة منه عبر دوال محددة.
- كل سطر في بيانات البيع مربوط بالتاجر وبحساب القناة معاً، والقاعدة ترفض سطراً يربط حساب قناة بتاجر آخر.
- كل سطر مكتوب معه مصدره: ربط مباشر أو ملف. الأرقام الموثقة لاحقاً تعتمد على الربط المباشر فقط.
- `product_costs` بتاريخ سريان، فتغيير التكلفة اليوم لا يغيّر ربح الشهر الماضي.
- `listings` تحفظ تاريخ أول إدراج، لأن قياس خدمة الإدراج يحتاجه لاحقاً.
- حساب الربح في مكان واحد داخل القاعدة، وكل الشاشات تقرأ منه.
- **بيانات المشترين لا تُحفظ**: لا اسم ولا جوال ولا عنوان، ولا نسخة خام من رد القناة. المدينة فقط عند الحاجة لتحليل التوصيل.
- `sync_state` منفصل عن سجل التدقيق. سبق أن تضخم السجل القديم إلى قرابة 1 جيجابايت بسبب تسجيل حركة المزامنة الآلية.

### 3.3 المستخدمون الثلاثة

الشخص الواحد له حساب دخول واحد، وقد تكون له عضوية في متجر أو في شركة خدمات أو كليهما. العضوية هي التي تعطي الصلاحية، وليس نوعاً ثابتاً على الحساب.

| البيانات | مالك المتجر | موظف المتجر | مقدم الخدمة | مدير المنصة |
| --- | --- | --- | --- | --- |
| أرقام المتجر المجمعة | كلها | الأقسام المسموحة له | نطاق عقده النشط، ومعه الفترة السابقة المحددة فيه | لا |
| الطلبات المفردة | نعم | حسب القسم | لا | لا |
| التكاليف والرسوم والربح | نعم | إذا سمح المالك | لا | لا |
| مفاتيح القنوات | يُدخلها ولا تُعرض بعد الحفظ | لا | لا | لا |
| حالة الربط | نعم | إذا سمح المالك | لا | الحالة وآخر مزامنة ونوع الخطأ فقط |
| بيانات التسجيل | بيانات متجره | لا | بيانات شركته | الاسم والحالة وتاريخ التسجيل |
| تعديل أي شيء في القناة | لا | لا | لا | لا |

**الأقسام**: المبيعات `sales`، التوصيل `fulfillment`، التقييمات `ratings`، الإعلانات `ads`، المنتجات `products`، المخزون `inventory`، الربحية `profit`. وهي نفسها لموظف التاجر ولعقد مقدم الخدمة. ولموظف التاجر ثلاثة أقسام إضافية: الربط والفريق والعقود.

**مدير المنصة** لا توجد له أي قاعدة تسمح بقراءة بيانات البيع. يستخدم دوال محددة تعطيه الأعداد وصحة الربط، وإجراءات محددة مثل إيقاف حساب أو إعادة محاولة مزامنة، وكل إجراء يُسجل في سجل التدقيق.

حد مهم: هذا المنع داخل المنصة. من يملك دخول لوحة Supabase للمشروع يقدر تقنياً يقرأ القاعدة كلها، لذلك يبقى هذا الدخول لأقل عدد ممكن ومع التحقق بخطوتين.

### 3.4 كيف يعمل وصول مقدم الخدمة

**الأصل المنع.** لا توجد أي قاعدة تعطي مقدم الخدمة قراءة مباشرة من جداول بيانات البيع. يقرأ فقط من دوال تعيد أرقاماً مجمعة، وكل استدعاء يتحقق من جديد من كل الشروط:

1. العقد حالته نشط، واليوم بتوقيت الرياض بين تاريخ البداية وتاريخ نهاية الوصول.
2. المستخدم عضو نشط في شركة الخدمات صاحبة العقد، وجلسته بخطوتين.
3. حساب القناة المطلوب موجود في نطاق العقد.
4. الخدمة المتعاقد عليها تفتح القسم المطلوب.
5. التاجر ومقدم الخدمة غير موقوفين.

إذا تحققت الشروط، يرجع الفحص أول تاريخ مسموح، وهو تاريخ بداية العقد ناقص الفترة السابقة. والدالة لا تعيد أي رقم قبله. وإذا لم تتحقق يرجع فارغاً، ولا يظهر شيء.

مثال توضيحي لقلب الفحص (ليس ملف تحديث، والشرط 5 والتحقق بخطوتين يُضافان معه):

<div dir="ltr">

```sql
select min(c.starts_on - c.history_days) as visible_from
from contracts c
join provider_members m  on m.provider_id = c.provider_id
                        and m.user_id = auth.uid() and m.status = 'active'
join contract_scopes s   on s.contract_id = c.id
                        and s.channel_account_id = p_channel_account
join service_sections x  on x.service_code = s.service_code
                        and x.section = p_section
where c.status = 'active'
  and (now() at time zone 'Asia/Riyadh')::date
      between c.starts_on and c.access_until;
```

</div>

اخترت الدوال بدل فتح الجداول لأن السطر الواحد في القاعدة يحمل المبيعات والرسوم معاً. فتح السطر يكشف أكثر من العقد، والدالة تعيد الأعمدة المسموحة فقط.

| الخدمة | الأقسام التي تفتحها | الحالة |
| --- | --- | --- |
| الحملات الإعلانية | الإعلانات، المبيعات | من مثال مستند النموذج |
| إدراج المنتجات وتحسينها | المنتجات، المبيعات، التقييمات | اقتراحي |
| التسعير | المنتجات، المبيعات | اقتراحي |
| إدارة الحساب كاملاً | كل الأقسام عدا الربحية | اقتراحي |

الربحية لا تفتحها أي خدمة تلقائياً. إذا احتاجتها خدمة التسعير لاحقاً، فبموافقة صريحة من التاجر داخل العقد.

قواعد العقد نفسه:

- `access_until` إلزامي دائماً. العقد الشهري يتمدد مع كل تجديد، وإذا لم يتجدد يُقفل الوصول وحده بدون مهمة مجدولة.
- سحب التاجر للصلاحية يسري على أول طلب بعده.
- نطاق العقد النشط وفترته السابقة لا يتعدلان. التوسعة عقد جديد يوافق عليه التاجر.
- القاعدة ترفض نطاقاً فيه حساب قناة لتاجر آخر، أو خدمة خارج تخصص مقدم الخدمة (قناة × خدمة).

**الفترة السابقة للعقد** (`history_days`):

- التاجر يحددها بالأيام ويوافق عليها قبل تفعيل العقد، ومقدم الخدمة لا يقدر يغيّرها.
- القيمة في القاعدة صفر إذا لم يحددها التاجر. اقتراحي أن تعرض شاشة العقد 90 يوماً كقيمة قابلة للتغيير، وأن يكون الحد الأعلى 365 يوماً.
- تتبع نفس قنوات العقد وأقسامه. عقد الحملات يفتح إعلانات ومبيعات الفترة السابقة فقط، بدون الربحية.
- تُرى خلال العقد النشط فقط، وتُقفل معه عند انتهائه أو سحبه.
- تُحسب من تاريخ البداية الأصلي، فالتجديد الشهري لا يحركها.
- أرقامها للاطلاع والمقارنة، ولا تُحسب نتيجةً لمقدم الخدمة في الأرقام الموثقة.
- إذا كانت القناة لا توفر بيانات بهذا القدم، تعرض الشاشة تاريخ أول بيانات متاحة بدل أصفار.

في المرحلة الأولى تُبنى الجداول والفحص والاختبارات فقط. لا توجد شاشة ولا دالة تنشئ عقداً، فلا يقدر أحد يفتح وصولاً قبل المرحلة الرابعة.

### 3.5 حماية مشتركة

- كل جدول مقفل من البداية، ولا صلاحية لزائر غير مسجل.
- التحقق بخطوتين شرط في القاعدة نفسها، وليس في الشاشة فقط.
- المفاتيح مشفرة بمفتاح مستقل إلزامي. إذا لم يكن موجوداً تتوقف الدالة ولا تستخدم بديلاً.
- التسجيل مفتوح بعد تأكيد البريد. دور مدير المنصة لا يُمنح من التسجيل ولا من المتصفح.

## 4. تصميم ربط القنوات

### 4.1 الفكرة

محرك عام واحد، وتحته وحدة لكل قناة. الوحدة تعرف لغة القناة فقط، والمحرك مسؤول عن كل شيء مشترك.

| الوحدة (لكل قناة) | المحرك العام (مرة واحدة) |
| --- | --- |
| طريقة الربط والتحقق منه | حفظ المفاتيح وتشفيرها |
| قائمة البيانات التي توفرها القناة | جدولة المزامنة ومنع التكرار |
| جلب صفحة واحدة من نقطة توقف محددة | حفظ نقطة التوقف والاستكمال منها |
| تحويل الصفحة إلى الشكل الموحد | الكتابة في الجداول وربطها بالتاجر |
| حدود القناة والعمليات المسموحة | تطبيق الحدود، وإعادة المحاولة، وتسجيل النتيجة |

الوحدة لا تكتب في قاعدة البيانات ولا ترى مفاتيح قناة أخرى.

<div dir="ltr">

```text
supabase/functions/
  _engine/      المحرك، قائمة القنوات، الشكل الموحد، الاتصال المحمي
  _channels/
    amazon/     manifest.ts  connect.ts  streams.ts  normalize.ts  fixtures/  module.test.ts
    noon/  trendyol/  salla/
  connect/  sync-runner/  webhook/  account/  invitations/  admin/
```

</div>

بهذا تصبح دوال الخادم المنشورة 6 بدل 24.

مثال توضيحي لشكل الوحدة:

<div dir="ltr">

```ts
interface ChannelModule {
  manifest: {
    code: string
    connection: 'oauth' | 'service_key' | 'api_key'
    streams: Record<StreamName, 'available' | 'file_only' | 'unavailable'>
    operations: { method: string; path: string; purpose: 'read' | 'token' | 'export' }[]
    limits: RateLimit[]
  }
  beginConnection(input: ConnectInput): Promise<ConnectStep>
  completeConnection(input: ConnectResult): Promise<VerifiedAccount>
  fetchPage(stream: StreamName, cursor: Cursor | null, http: GuardedHttp): Promise<Page>
  normalize(stream: StreamName, page: Page): UnifiedRows
}
```

</div>

أنواع البيانات `StreamName`: الطلبات، الشحنات، المرتجعات، المالية، المنتجات، المخزون، الإعلانات، التقييمات.

حالة كل نوع مهمة للشاشة. إذا كانت القناة لا توفر الإعلانات تظهر "غير متاحة من القناة"، وليس صفراً.

### 4.2 ضمان المشاهدة فقط

1. **قائمة عمليات مسموحة** لكل قناة. الاتصال المحمي يرفض أي عملية خارجها. لا يكفي السماح بالقراءة ومنع الإرسال، لأن طلب تقرير من نون وتجديد المفاتيح كلاهما عملية إرسال.
2. **أقل صلاحية ممكنة عند القناة** إذا كانت القناة تسمح بالاختيار. بعض الربط يعطي صلاحية أوسع من حاجتنا، مثل ربط نون الرسمي حسب رد نون المسجل في `docs/NOON-CONNECTOR-KICKOFF.md`، فالقائمة المسموحة هي الحماية الفعلية هناك.
3. **اختبار يمنع الدمج** إذا أُضيفت عملية جديدة بدون مراجعتها.

### 4.3 إضافة قناة لاحقاً

1. مجلد جديد فيه الوحدة وبيانات اختبار وهمية.
2. سطر في قائمة القنوات `channels`.
3. نجاح مجموعة الاختبارات الموحدة: الربط، والاستكمال بعد الانقطاع، وعدم التكرار، ورفض العمليات غير المسموحة، وعدم خروج بيانات المشترين.

لا يتغير أي جدول ولا أي شاشة أساسية. وقناة غير معروفة في قائمة المزامنة تُسجل خطأ واضحاً ولا تُعتبر ناجحة.

إثبات ذلك في هذه المرحلة: **قناة تجريبية وهمية** تُضاف بنفس الخطوات داخل الاختبارات فقط.

## 5. مكان الكود والنشر

### 5.1 المقارنة

| الخيار | المزايا | العيوب |
| --- | --- | --- |
| **مستودع جديد خاص (المعتمد)** | لا يشترك مع القديم في نشر ولا أسرار ولا إعدادات. والكود وخطط العمل غير مكشوفة | إعداد أولي، ونسخ الملفات المنقولة يدوياً |
| مجلد `v2/` في المستودع الحالي | سهل المقارنة مع القديم | المستودع عام، ويشترك في الأسرار والفحوصات، وخطأ واحد في المسار قد يصل للنشر الحالي |
| فرع طويل في المستودع الحالي | لا يحتاج إعداداً | الأخطر: نفس ملفات النشر، ودمجه يوماً ما يستبدل القديم دفعة واحدة |

سبب الخطر في الخيارين الأخيرين: الدمج في `main` يشغّل نشر الواجهة عند تغيّر `src/**`، ونشر القاعدة والدوال عند تغيّر `supabase/migrations/**` أو `supabase/functions/**`. وسكربتات النشر الحالية مكتوب فيها رمز المشروع القديم.

هذا المستند وحده داخل `docs/` لا يطابق مسارات النشر هذه.

### 5.2 النشر على المشروع الجديد

1. **طلب الدمج** يشغّل الفحوصات فقط، على قاعدة مؤقتة تُحذف بعد الفحص، وبدون أي أسرار.
2. **الدمج** لا ينشر شيئاً.
3. **النشر يدوي**: راكان يشغّله بنفسه ويكتب اسم المشروع للتأكيد. وأول خطوة تعرض الملفات التي ستُطبق قبل تطبيقها.
4. **حارس قبل كل أمر**: يقبل `mevutxzzekgklbtrvbdk` فقط، ويرفض `urdyzbsukcuibadlaath` صراحة، ويتوقف إذا كان الرمز ناقصاً.
5. **فحص آلي** يمنع وجود رمز المشروع القديم في الكود، عدا قائمة المنع نفسها، ويمنع رفع مجلد `supabase/.temp`.
6. **الواجهة** في مشروع Vercel مستقل مرتبط بالمستودع الجديد فقط.

الخطوة 3 يدوية عن قصد: ميزة "موافقة شخص قبل النشر" في GitHub [غير متاحة للمستودعات الخاصة](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments) على الباقات المجانية وPro وTeam. وأسرار بيئات النشر في مستودع خاص تحتاج باقة Pro أو أعلى. باقة الحساب الحالية `NEEDS_CONFIRMATION`.

Supabase يدعم [مفاتيح وصول محددة بمشروع واحد](https://supabase.com/docs/reference/api/introduction). المفتاح المستخدم للنشر لازم يكون من هذا النوع ومحصوراً في `sellpert-v2`، فلا يقدر يصل للقديم حتى لو أخطأ السكربت.

### 5.3 إعدادات يضيفها راكان بنفسه

الأسماء فقط. لا تُرسل القيم في المحادثة ولا في طلبات الدمج. لا يلزم أي منها قبل أول نشر.

| المكان | الأسماء |
| --- | --- |
| أسرار المستودع الجديد | `SUPABASE_ACCESS_TOKEN` (محصور في المشروع الجديد)، `SUPABASE_DB_PASSWORD`، `VERCEL_TOKEN` |
| أسرار دوال المشروع الجديد | `PLATFORM_CREDENTIALS_ENCRYPTION_KEY`، `SYNC_WORKER_SECRET`، `RATE_LIMIT_SALT`، `APP_URL` |
| مفاتيح تطبيقات القنوات | `AMAZON_APP_ID`، `AMAZON_CLIENT_ID`، `AMAZON_CLIENT_SECRET`، `SALLA_CLIENT_ID`، `SALLA_CLIENT_SECRET`، `SALLA_WEBHOOK_SECRET` |
| خزنة القاعدة الجديدة | `project_url`، `sync_worker_secret` (تقرأهما المهام المجدولة بدل رابط مكتوب في الكود) |

الأسماء الجديدة قابلة للتعديل وقت التنفيذ. مفتاح التشفير يكون جديداً ولا يُنسخ من القديم.

## 6. تنفيذ المرحلة الأولى

كل سطر طلب دمج مستقل في المستودع الجديد، ولا يبدأ إلا بعد اعتماد هذه الخطة.

| # | الطلب | شرط القبول |
| --- | --- | --- |
| 1 | هيكل المستودع وقواعد العمل وحارس النشر | الحارس يرفض المشروع القديم والرمز الناقص، والفحوصات تعمل بدون أسرار |
| 2 | النواة والهوية والتحقق بخطوتين وسجل التدقيق | تاجر لا يرى تاجراً آخر، وموظف لا يتجاوز أقسامه، وزائر لا يرى شيئاً، وجلسة بخطوة واحدة لا تقرأ بيانات |
| 3 | محرك الربط والقناة الوهمية | الاستكمال بعد الانقطاع بلا تكرار، ورفض قناة مجهولة وعملية غير مسموحة، والمزامنة لا تكتب في سجل التدقيق |
| 4 | بيانات البيع وحساب الربح | تكلفة أو رسوم ناقصة تعطي "غير مكتملة"، ولا يوجد عمود لبيانات المشترين |
| 5 | العقود ووصول مقدم الخدمة | جدول الاختبارات أدناه كاملاً |
| 6–9 | وحدات ترينديول ثم أمازون ثم سلة ثم نون، طلب لكل قناة | اختبارات الوحدة الموحدة، ومطابقة نتائج الحساب القديم على بيانات وهمية |
| 10 | الخصوصية والتشغيل: إغلاق الحساب، التصدير، الأعطال، المهام | إغلاق الحساب يحذف المفاتيح والبيانات حسب المدة المعتمدة |
| 11 | شاشات التسجيل والدخول والتحقق بخطوتين والربط فقط | رحلة تسجيل كاملة على متصفح وجوال، بالعربي ومن اليمين |

أول تطبيق على المشروع الجديد يأتي بعد الطلب 5 على الأقل، وبموافقة منفصلة.

**اختبارات وصول مقدم الخدمة (الطلب 5):**

| الحالة | النتيجة المطلوبة |
| --- | --- |
| بدون عقد، أو عقد مسودة أو منتهٍ أو مسحوب | لا شيء |
| قبل تاريخ البداية، أو بعد نهاية الوصول بيوم | لا شيء |
| عقد أمازون ويطلب نون | لا شيء |
| عقد أمازون لحساب بيع ويطلب حساباً آخر لنفس التاجر | لا شيء |
| عقد حملات ويطلب الربحية أو المخزون | لا شيء |
| عقد حملات أمازون نشط، وفترته السابقة 90 يوماً، ويطلب الإعلانات والمبيعات | أرقام مجمعة من اليوم 90 قبل البداية، ولا شيء من اليوم 91 |
| نفس العقد وفترته السابقة صفر | أرقام مجمعة من بداية العقد فقط |
| نفس العقد ويطلب الربحية أو قناة أخرى في الفترة السابقة | لا شيء |
| عقد انتهى ويطلب الفترة السابقة | لا شيء |
| عقد تجدد شهراً | الفترة السابقة تبدأ من نفس التاريخ ولا تتحرك |
| مقدم الخدمة يحاول تغيير الفترة السابقة، أو تغييرها في عقد نشط | مرفوضة |
| قراءة مباشرة من أي جدول بيع | لا شيء، ويفحص الاختبار كل الجداول آلياً حتى الجديدة |
| محاولة إضافة أو تعديل أو حذف | مرفوضة |
| عضو أُزيل من شركة الخدمات | لا شيء من أول طلب |
| تاجر موقوف أو مقدم خدمة موقوف | لا شيء |
| شخص هو موظف متجر ومقدم خدمة معاً | كل دور يعطي صلاحيته فقط |

## 7. المخاطر وما يحتاج تأكيداً

### مخاطر تؤثر على النموذج

1. **قواعد أمازون على مشاركة الأرقام.** [سياسة الاستخدام المقبول](https://sellercentral.amazon.com/mws/static/policy?documentType=AUP&locale=en_US) في البندين 4.4 و4.6 تقيّد جمع بيانات أكثر من بائع وتقديمها لطرف آخر، وكشف المعلومات لأطراف خارجية حتى لو كانت مجمعة. هذا يمس مشاهدة مقدم الخدمة، ومنها الفترة السابقة لعقده (المرحلة الرابعة)، والأرقام الموثقة (السادسة). النص لا يذكر حالتنا بالتحديد. **المطلوب: جواب مكتوب من أمازون قبل المرحلة الرابعة.** `NEEDS_CONFIRMATION`
2. **إعلانات نون.** تأتي من ملفات فقط، والأرقام الموثقة لا تقبل الملفات. النتيجة أن حملات نون لن تدخل في الأرقام الموثقة ما لم يتغير أحد الشرطين.
3. **التقييمات.** لا يوجد لها مصدر في الكود الحالي، وقد لا توفرها بعض القنوات رسمياً. `NEEDS_CONFIRMATION` لكل قناة.

### مخاطر تقنية

4. **متطلبات أمازون الأمنية.** [سياسة حماية البيانات](https://sellercentral.amazon.com/mws/static/policy?documentType=DPP&locale=en_US) تطلب التحقق بخطوتين لكل الحسابات، ومراجعة الصلاحيات كل ثلاثة أشهر، وسحب صلاحية من يغادر خلال 24 ساعة، وتغيير المفاتيح مرة في السنة على الأقل، والاحتفاظ بالسجلات 12 شهراً، وحذف البيانات خلال 30 يوماً من إلغاء الربط. الخطة مبنية عليها، ويلزم تحديث `docs/SECURITY-POLICY.md` في المستودع الجديد حسبها.
5. **تشغيل النظامين معاً على نفس المتجر.** مفتاح التجديد في سلة [يُستخدم مرة واحدة](https://docs.salla.dev/421118m0)، وإعادة استخدامه قد تلغي الربط. لذلك لا يُنسخ أي مفتاح. هل يحتاج الجديد تطبيقاً مستقلاً في سلة؟ وهل ربط نفس حساب أمازون مرتين يقسم حد الطلبات بين النظامين؟ `NEEDS_CONFIRMATION`
6. **عناوين الرجوع بعد الربط.** العنوان المسجل عند أمازون هو عنوان النظام الحالي. العنوان الجديد يحتاج تسجيلاً عند أمازون وسلة قبل أول ربط. `NEEDS_CONFIRMATION`
7. **حدود وقت التشغيل.** دوال Supabase [محدودة](https://supabase.com/docs/guides/functions/limits) بـ150 ثانية في الباقة المجانية و400 ثانية في المدفوعة. المحرك يعمل على دفعات صغيرة ويكمل من نقطة التوقف. باقة المشروع الجديد `NEEDS_CONFIRMATION`
8. **زد.** الربط الرسمي [يحتاج رمزين مختلفين](https://docs.zid.sa/authorization) في كل طلب. شكل الوحدة يدعم ذلك، والصلاحيات المطلوبة للطلبات `NEEDS_CONFIRMATION` قبل المرحلة الثانية.

### ما لم يُفحص

لم تُشغَّل اختبارات المشروع ولا البناء، ولم يُفتح أي مشروع Supabase، ولم تُجرَّب أي قناة. أعداد الجداول والدوال من قراءة الملفات، وقد تختلف عن القاعدة الشغالة. نصوص سياسات أمازون قُرئت من نسخة Seller Central، ولم تُقارن بنسخة موقع المطورين.

## ملحق: قرار كل ملف تحديث

<details>
<summary>الملفات الحقيقية الـ195 حسب المجموعة</summary>

**إعادة بناء التاريخ القديم** (10) — يُشال

- `20260801000000_baseline_schema`
- `20260803145000_prepare_privileged_rpc_move`
- `20260803151000_bootstrap_analytics_authorization`
- `20261126092419_restore_omitted_analytics_baseline`
- `20261126092426_reconcile_confirmed_security_schema_gaps`
- `20261126092919_preserve_production_rpc_and_audit_behavior`
- `20261126094647_reconcile_analytics_validation_and_arabic_labels`
- `20261127123615_preserve_reviewed_policy_contracts`
- `20261127125643_coordinated_release_gate`
- `20261127133846_accept_combined_release_client_header`

**أومنيفول** (7) — يُشال

- `20260816123000_omniful_amazon_shadow_trial`
- `20260816125000_harden_omniful_shadow_tables`
- `20260816194539_omniful_noon_trendyol_shadow_trial`
- `20260816213000_omniful_unified_merchant_portal`
- `20260818160316_omniful_merchant_account_credentials`
- `20260818182242_omniful_central_channel_assignments`
- `20260818183726_index_omniful_assignment_actor`

**الكتابة على القنوات وأسئلة العملاء** (9) — يُشال

- `20260802223000_trendyol_action_audit`
- `20260803162500_product_listing_delivery_status`
- `20260804004347_persist_trendyol_customer_questions`
- `20260804010232_index_trendyol_question_reply_actor`
- `20260804204219_add_customer_service_permission`
- `20260804205500_enforce_trendyol_customer_name_privacy`
- `20260805061437_safe_marketplace_operation_feed`
- `20260805064011_backfill_trendyol_listing_state`
- `20261127110528_account_operation_feed`

**إدارة الوكالة وطلبات الخدمة وعمولتها** (17) — يُشال

- `20260802084027_fix_db_health_orders_today`
- `20260803112845_align_db_health_internal_authorization`
- `20260803151143_secure_merchant_request_creation_and_analytics_inputs`
- `20260803151441_restore_merchant_request_tenant_read`
- `20260803290000_retire_paid_subscription_workflows`
- `20260803294200_restore_complete_db_health_feed`
- `20260810141500_allow_staff_merchant_import_archives`
- `20260810162000_aggregate_admin_ad_performance`
- `20260810162500_secure_admin_ad_performance`
- `20260810180331_remove_retired_integrations_and_billing`
- `20260813214000_add_sellpert_contract_commission`
- `20260814103000_secure_admin_overview_metrics`
- `20260814110000_index_admin_overview_performance`
- `20260817092059_correct_sellpert_order_commission_semantics`
- `20260828083527_pricing_requests`
- `20261127111042_admin_account_metric_scope`
- `20261127111449_service_request_recovery`

**تحليلات خارج النسخة الأولى** (26) — يُشال

- `20260803081314_merchant_action_plan_and_reorder_recommendations`
- `20260803082211_use_invoker_for_merchant_action_status`
- `20260803250000_hide_zero_pending_payouts`
- `20260803269100_restore_operating_analytics_views`
- `20260803269200_restore_advertising_analytics_views`
- `20260803270000_truthful_merchant_health_and_forecast`
- `20260803271000_fix_health_upload_timestamp`
- `20260803272000_require_sufficient_health_coverage`
- `20260803273000_merchant_executive_brief`
- `20260803274000_weekly_operating_cycle`
- `20260803274100_index_weekly_brief_captured_by`
- `20260803294800_enable_scoped_sales_targets`
- `20260804030000_complete_weekly_brief_workspace_isolation`
- `20260804213202_add_bank_statement_reconciliation`
- `20260804214008_optimize_bank_reconciliation_policies`
- `20260804214110_index_bank_reconciliation_foreign_keys`
- `20260804215429_automate_operational_alerts`
- `20260804220409_schedule_operational_alert_refresh`
- `20260804224536_protect_bank_reconciliation_with_mfa`
- `20260804224913_restore_authorized_operational_alert_refresh`
- `20260804225200_normalize_bank_reconciliation_tenant_boundaries`
- `20260804230938_action_effectiveness_analytics`
- `20260804232625_purchase_cash_readiness`
- `20261127104523_marketplace_account_analytics_views`
- `20261127123000_account_bank_settlement_scope`
- `20261127163111_inventory_health_scoped_resolution`

**التحقق بخطوتين** (4) — يُنقل مع تشديد

- `20260803142203_add_mfa_recovery_codes`
- `20260803143220_add_mfa_recovery_deny_policies`
- `20260803143358_enforce_opt_in_mfa_across_data_api`
- `20260803150324_fix_mfa_policy_auth_boundary`

**سجل التدقيق والبلاغات والخصوصية** (12) — يُنقل

- `20260803240000_enable_immutable_security_audit_log`
- `20260803291000_account_privacy_lifecycle`
- `20260803292000_harden_account_closure_access`
- `20260803293000_seal_audit_log_direct_access`
- `20260803294000_client_incident_observability`
- `20260803294100_deny_direct_client_incident_access`
- `20260805003857_record_merchant_legal_acceptance`
- `20260805005228_seal_merchant_legal_acceptance`
- `20260805044602_20260805044351_recursive_audit_secret_redaction`
- `20260805045249_20260805045034_bounded_client_incident_reporting`
- `20260805045452_20260805045419_deny_direct_incident_quota_access`
- `20261210120000_audit_log_meaningful_changes`

**حدود الصلاحيات في الواجهة البرمجية** (15) — يُنقل كقاعدة من أول ملف

- `20260802114352_secure_rebuild_authorization`
- `20260802120442_revoke_anon_analytics_rpcs`
- `20260803105830_revoke_dangerous_table_privileges`
- `20260803112532_harden_privileged_rpc_authorization`
- `20260803145656_move_privileged_rpcs_to_security`
- `20260803193000_guard_privileged_rpcs`
- `20260803230000_guard_staff_privileged_rpcs`
- `20260803261000_remove_anonymous_data_plane_access`
- `20260803275000_harden_rebuild_authorization`
- `20260803294700_restore_private_rpc_boundary`
- `20260804140633_restrict_operational_function_execution`
- `20260804171343_harden_pg_net_access`
- `20260805020314_explicit_data_api_grants`
- `20260805071150_relocate_and_lock_down_pg_net`
- `20260805071535_remove_ineffective_pg_net_acl_guard`

**حجب بيانات المشترين والردود الخام** (6) — تُستبدل بعدم الحفظ أصلاً

- `20260805051051_20260805050542_protect_order_customer_data`
- `20260805053154_20260805052810_minimize_fulfillment_raw_data`
- `20260805054801_restrict_order_item_payloads`
- `20260805055352_hide_product_provider_payloads`
- `20260805063525_normalize_trendyol_delivery_and_hide_inventory_payloads`
- `20260805065703_hide_remaining_provider_payloads`

**الربط والمزامنة والمفاتيح** (17) — يُنقل كنظام عام لكل القنوات

- `20260802190000_marketplace_oauth_states`
- `20260802193000_fix_queue_worker_cron_auth`
- `20260802222006_marketplace_reliability_states`
- `20260803154700_expose_safe_sync_freshness_metric`
- `20260803241000_monitor_marketplace_sync_health`
- `20260803280000_monitor_and_recover_stalled_operations`
- `20260803294900_secure_queue_worker_cron`
- `20260804015000_auto_enqueue_marketplace_syncs`
- `20260804020500_lag_auto_sync_upper_bound`
- `20260804120000_seal_admin_integration_settings`
- `20260804183053_seal_salla_oauth_tokens`
- `20260804223236_extend_queue_worker_http_timeout`
- `20261126120000_amazon_sp_api_connection`
- `20261127090000_enqueue_amazon_sync`
- `20261127101835_marketplace_account_connection_operations`
- `20261127102130_marketplace_account_queue`
- `20261207120000_noon_connection`

**استيراد الملفات** (7) — يُنقل لملفات الإعلانات فقط

- `20260802105336_add_import_log_filter_indexes`
- `20260802214246_enforce_upload_merchant_consistency`
- `20260803143000_merchant_self_service_and_isolated_imports`
- `20260803144500_remove_duplicate_upload_index`
- `20260803295000_secure_raw_import_storage`
- `20260804190659_atomic_merchant_file_imports`
- `20260812202758_chunk_large_atomic_file_imports`

**التكاليف والرسوم والربحية** (10) — تُنقل التكاليف وقواعد الربح، ويُشال تقدير الرسوم

- `20260803075532_product_cost_workflow_and_inventory_velocity`
- `20260803153500_restore_secured_fee_reference_access`
- `20260803269000_restore_product_profitability_view`
- `20260804020728_correct_net_order_contribution`
- `20260805081943_make_pnl_statement_coverage_aware`
- `20260813181147_merchant_platform_shipping_costs`
- `20260813193000_product_category_commissions`
- `20260813220000_protect_new_catalog_finance_tables_with_mfa`
- `20260813221500_enforce_catalog_finance_tenant_boundaries`
- `20261127110655_account_cost_and_statement_metrics`

**حسابات البيع والطلبات وبيانات القنوات** (18) — يُنقل بعد المراجعة

- `20260802090108_add_amazon_business_metrics`
- `20260802105311_prevent_amazon_business_double_count`
- `20260802213000_complete_trendyol_api_sync`
- `20260802233000_trendyol_order_items`
- `20260803214500_index_marketplace_foreign_keys`
- `20260803242000_model_marketplace_order_packages`
- `20260803243000_prevent_cross_source_sales_double_count`
- `20260803260000_preserve_trendyol_claim_item_identity`
- `20260803295100_correct_trendyol_order_financials`
- `20260805040550_inventory_data_lineage`
- `20260805080213_correct_trendyol_snapshot_financial_semantics`
- `20261127100524_marketplace_account_catalog_foundation`
- `20261127101208_marketplace_account_keys`
- `20261127101716_marketplace_account_aggregates`
- `20261127103116_marketplace_account_fact_projections`
- `20261127103510_marketplace_product_ingestion`
- `20261127104006_account_aware_derived_data`
- `20261127111914_account_product_provider_identity`

**دليل المنتجات والمخزون** (11) — يُنقل الأساس، والباقات والمخزون المشترك يُشالان

- `20260810190000_create_unified_product_catalog`
- `20260810193000_expose_safe_catalog_columns`
- `20260810194000_guard_product_mapping_actor`
- `20261127100909_catalog_bundle_operations`
- `20261127103336_catalog_account_read_model`
- `20261127104411_catalog_recipe_lineage`
- `20261127104847_canonical_product_account_performance`
- `20261127144213_catalog_scope_and_duplicate_guard`
- `20261127150936_catalog_page_inventory_budget`
- `20261127153159_products_account_read_budget`
- `20261127160724_merchant_inventory_scope_and_ads_reads`

**الهوية وعزل التجار** (26) — تُعاد صياغته

- `20260803112636_correct_employee_rpc_schema_contract`
- `20260803114421_scale_self_service_account_provisioning`
- `20260803115000_bootstrap_security_access_context`
- `20260803115747_secure_multi_workspace_identity_links`
- `20260803115920_allow_trusted_merchant_maintenance`
- `20260803120103_tighten_merchant_maintenance_bypass`
- `20260803152500_remove_email_authorization_and_seal_credentials`
- `20260803154500_complete_linked_workspace_operations`
- `20260803184500_harden_multi_tenant_access`
- `20260803190000_allow_employee_owner_identity`
- `20260803194500_employee_tenant_read_access`
- `20260803203000_enforce_merchant_employee_permissions`
- `20260803204500_secure_store_profile_updates`
- `20260803210000_secure_merchant_logo_storage`
- `20260803223000_separate_platform_staff_role`
- `20260803224000_expand_merchant_roles`
- `20260803233000_optimize_rls_access_context`
- `20260803234000_remove_legacy_amazon_rls_policy`
- `20260803262000_consolidate_authenticated_rls_policies`
- `20260803275100_enforce_workspace_suspension`
- `20260803294300_restore_linked_workspace_access`
- `20260803294400_authorize_linked_workspace_operations`
- `20260803294500_restore_linked_workspace_rls`
- `20260803294600_secure_linked_workspace_cost_import`
- `20260804221824_verify_merchant_email_before_activation`
- `20261126092428_enforce_remaining_table_boundaries`

</details>

</div>
