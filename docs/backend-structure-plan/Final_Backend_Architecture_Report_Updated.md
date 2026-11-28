# التقرير الهندسي النهائي — Backend وBackend API Engine

**الإصدار:** 1.0 — Architectural Baseline + Distributed-Readiness Proposal + Module Dependencies Update  
**الحالة:** تصميم معماري قبل التنفيذ؛ لا يمثل كودًا إنتاجيًا أو ضمان أداء مثبتًا.   تحديث الاعتماديات في هذه النسخة تصميم مقترح، لا تنفيذ مثبت.
**التقنيات المستهدفة:** Node.js، TypeScript، Express Adapter، PostgreSQL، Raw SQL.  
**النمط الحالي:** Modular Monolith قابل للتطور تدريجيًا إلى Distributed-Ready Modular Monolith.

---

## فهرس التقرير

1. الهدف والنطاق
2. المبادئ الحاكمة
3. الهيكل النهائي للمشروع
4. تشغيل التطبيق وربط الموديولات
5. الهيكل القياسي للموديول
6. Database Infrastructure والـTransactions
7. Backend API Engine
8. مسار طلب HTTP النهائي
9. الأمن والاعتمادية
10. Distributed-Ready Evolution
11. Deployment Profiles
12. الاختبارات ومعايير القبول
13. خارطة التنفيذ العملية
14. القرارات المعلقة قبل الإنتاج
15. الخلاصة المعتمدة
16. استكمال تفصيلي موثّق للـAPI Engine
17. استكمال تنفيذ الموديولات والتواصل الداخلي
18. استكمال الجاهزية الموزعة دون تحويلها إلى تنفيذ حالي
19. سجل الاكتمال وحدود الاعتماد
20. الأمثلة المرجعية المستعادة للـCore والـTransport
21. التعريفات التوضيحية الكاملة للعقود التسعة
22. مصفوفة المكونات الوظيفية الـ39
23. تصحيح مسار الموديول ومصفوفة الملكية
24. التعديلات الستة عشر للـDistributed Readiness
25. الإضافات المعمارية الثمانية وخريطة التطور
26. التحقق النهائي من الاستكمال

---

## 1. الهدف والنطاق

النظام هو Backend واحد قابل لإعادة الاستخدام في تطبيقات ERP. لا يكون الـAPI Engine مجرد Router أو مجموعة middlewares؛ بل طبقة تشغيل مركزية تدير استقبال طلبات HTTP، التحقق، سياسات التنفيذ، التوجيه للموديولات، تجهيز الاستجابة، والتنظيف التشغيلي.

لا يحتوي المحرك على Business Logic. كل موديول يملك قواعده وبياناته وعملياته. التطبيق يبدأ بسيطًا: process واحد، PostgreSQL واحد، واستدعاءات محلية بين الموديولات. لا تُفرض Redis أو Kafka أو Kubernetes أو Microservices في النسخة الأولى.

المقصد من الجاهزية الموزعة هو منع قرارات اليوم من ربطنا لاحقًا بـinstance واحدة أو باستدعاءات محلية غير قابلة للاستبدال، مع عدم إضافة بنية تحتية لا نحتاجها حاليًا.

## 2. المبادئ الحاكمة

1. لكل مسؤولية مالك واضح، ولكل معلومة مصدر حقيقة واحد.
2. `core` يركّب التطبيق ولا ينفذ قواعد البزنس.
3. `infrastructure` تنفذ التقنية ولا تعتمد على موديول بزنس محدد.
4. الموديولات مستقلة تجاريًا؛ لا تستورد repositories أو جداول موديولات أخرى. تُعلن الاعتماديات على مستوى الموديول والوظيفة باستخدام `dependsOn`، وتُفحص مركزيًا؛ لا imports مباشرة بين internals.
5. `shared` عام ومستقر فقط؛ لا يكون مخزنًا لكود البزنس المشترك بالصدفة.
6. الاعتماد على contracts وDependency Injection، لا على globals أو Service Locator.
7. Raw SQL parameterized، بلا ORM أو طبقة Models persistence.
8. لا abstraction بلا مسؤولية أو قيمة تشغيلية واضحة.
9. لا تفترض أن timeout أو client disconnect يعنيان rollback أو توقف العمل.
10. الذاكرة المحلية لا تكون مصدرًا وحيدًا لصحة business data أو idempotency الحساسة.

---

## 3. الهيكل النهائي للمشروع

```text
backend/
├── src/
│   ├── main.ts
│   ├── core/
│   │   ├── bootstrap.ts
│   │   ├── config/
│   │   └── module-manager/
│   ├── infrastructure/
│   │   ├── api-engine/
│   │   └── database/
│   ├── modules/
│   │   ├── customers/
│   │   ├── accounting/
│   │   ├── inventory/
│   │   └── employees/
│   └── shared/
│       ├── types/
│       ├── contracts/
│       └── utils/
├── tests/                         # E2E واختبارات تعبر حدود الموديولات
├── package.json
├── tsconfig.json
├── .env
└── .env.example
```

### 3.1 مسؤوليات الطبقات

| الجزء | مسؤوليته | لا يضع داخله |
|---|---|---|
| `main.ts` | بدء التطبيق وتفويض التشغيل | routes، SQL، business rules |
| `core` | configuration، composition، lifecycle العام، Module Manager (capabilities/dependencies/availability) | تنفيذ use cases أو SQL |
| `infrastructure` | API Engine، database، adapters التقنية | تفاصيل Customers أو Accounting |
| `modules` | capabilities التجارية وملكيتها | تفاصيل Express أو internals لموديول آخر |
| `shared` | types/contracts/utils عامة حقًا | business logic خاص أو dependencies علوية |

### 3.2 اتجاهات الاعتماديات

```text
main.ts → core
core → infrastructure + modules + shared
infrastructure → shared + عقودها الداخلية
modules → shared + contracts معلنة من infrastructure
shared → لا يعتمد على core أو infrastructure أو modules
```

هذا اتجاه import. أما مسار التنفيذ فيختلف: HTTP Adapter → API Engine → Module API → Operations → Data Gateway → PostgreSQL.

---

## 4. تشغيل التطبيق وربط الموديولات

`core/bootstrap.ts` هو composition root للتطبيق كله. يحمّل configuration ويجري validation، ينشئ database infrastructure، ينشئ API Engine بالاعتماديات، يهيّئ Module Manager، يحمّل الموديولات، يجمع capabilities وdependsOn ويحل imports/exports المصرح بها، يفحص الاعتماديات ويهيئ المزوّدين ويوزع نتائج الإتاحة قبل قبول الطلبات، يسجل route definitions داخل Gateway، ثم يبدأ النقل HTTP فقط بعد نجاح التهيئة.

```text
main.ts
  → Application Bootstrap
  → validate configuration
  → initialize database
  → create API Engine
  → load/register modules → resolve dependencies → bind/initialize → publish availability
  → initialize gateway
  → register module APIs/routes
  → start HTTP adapter
```

عند فشل startup، تُغلق الموارد التي تم إنشاؤها بترتيب عكسي. عند shutdown: يمنع قبول الطلبات الجديدة، تُدار queued/active requests وفق policy، ثم تغلق موارد الموديولات وقاعدة البيانات فقط بعد settlement الفعلي أو انتهاء مهلة الإغلاق.

### 4.1 Module Manager
Module Manager لا يعالج HTTP، لا ينفذ business logic، ولا يعرف internals كل موديول. دوره:

- تحميل تعريفات modules المعروفة عبر `registry/` و`registration/` والتحقق من IDs والإصدارات.
- جمع routes من `module-name/api` وتسجيلها في Gateway مع featureId ثابت لكل route؛ يبقى المسار معروفًا حتى إن كانت وظيفته غير متاحة.
- تسجيل الوظائف في `capabilities/` وربط `integration/imports` بـ`integration/exports` المصرح بها محليًا بعقود وإصدارات متوافقة؛ رفض المزوّدين المتعارضين وعدم استخدام Service Locator عام.
- كشف route conflicts، وتجميع الاعتماديات عبر `dependencies/dependency-collector.ts`، والتحقق منها عبر `dependency-validator.ts`، وحساب المباشرة والمتسلسلة عبر `dependency-resolver.ts`؛ رفض الحلقات في graph الاعتماديات المطلوبة، وتعطيل الجزء المتأثر عند غياب اعتماد أو عدم توافق عقده.
- إدارة initialization/shutdown الخاصين بالموديول عند وجود موارد يملكها؛ `availability/availability-manager.ts` يحدد الإتاحة و`availability-distributor.ts` ينشر snapshots للـModule Availability Stores؛ `module-manager.ts` ينسق و`index.ts` يعلن الحدود العامة. إعادة الفحص عند تغير التكوين أو الجاهزية، مع منع التنفيذ أثناء حالة غير مؤكدة.

التعريف المستهدف للموديول يتضمن: `id` وversion وroutes وimports وexports وrequired configuration وdependencies وlifecycle hooks عند الحاجة. تفاصيل manifest/registry النهائية ما زالت قرارًا يحتاج اعتمادًا. تضم dependencies تعريفات على مستوى module/feature/workflow/capability/API؛ الـroute يشير إلى featureId بدل نسخ القائمة. الفحص في Core، والقراءة من snapshot محلي read-only داخل الموديول؛ `dependsOn: []` يعني لا اعتماد إضافي، والقائمة غير الفارغة تتطلب جميع عناصرها. الاعتماد الأساسي فقط يعطل الموديول كله. تحتفظ النتيجة بـrevision وavailable وmissing/reasons وبخريطة forward/reverse لمعرفة من يعتمد على من، والوظائف المستقلة تظهر بقائمة فارغة. تعريفات التسجيل ثابتة قبل تحميل التنفيذ، وتأكيد جاهزية المزوّد بعد initialization شرط للنشر النهائي.

---

## 5. الهيكل القياسي للموديول

```text
module-name/
├── api/
├── operations/
│   ├── features/
│   └── workflows/
├── business/
│   ├── entities/
│   ├── rules/
│   ├── calculations/
│   ├── functions/
│   ├── types/
│   └── errors/
├── data-gateway/
│   └── internal/
│       ├── functions/
│       ├── repositories/
│       ├── mappers/
│       └── migrations/
├── integration/
│   ├── imports/
│   ├── exports/
│   ├── contracts/
│   ├── dependencies/
│   ├── state/
│   └── index.ts
├── config/
├── tests/
│   ├── unit/
│   └── integration/
├── module.ts
└── index.ts
```
### 5.1 `api/`

هي نقطة دخول الموديول من API Engine. تعرف route metadata: method، path، permission، validation schema، execution policy، featureId، والـhandler. لا تستقبل `Express.Request` أو `Express.Response` ولا ترسل HTTP response.

الـhandler يحول `ExecutionContext` الموثوق إلى مدخلات use case، ويعيد نتيجة منطقية فقط. تُفحص إتاحة الـFeature قبل dispatch ثم داخل مدخل العملية نفسه لحماية الاستدعاءات الداخلية أيضًا.

### 5.2 `operations/`

تنسيق use cases. الـOperation تستدعي business rules، تطلب البيانات عبر Data Gateway، وتحدد transaction boundary عندما يلزم. لا تكتب SQL ولا تعيد تنفيذ authentication أو rate limits. تستخدم Integration عند الحاجة لوظيفة من موديول آخر، وتقرأ نتائج الاعتماديات قبل أي side effect؛ لا تُعامل الإتاحة كبديل عن authorization أو business rules.

- `features/`: use case واضح مثل إنشاء عميل أو تعديل بياناته.
- `workflows/`: تنسيق خطوات متعددة فقط عند وجود تعقيد حقيقي، لا wrapper مفروض لكل feature.

### 5.3 `business/`

قلب قواعد الموديول الخالصة من I/O: لا HTTP، لا SQL، لا Express، ولا direct call لموديول آخر.

- `entities`: مفاهيم تجارية وليست ORM models.
- `rules`: شروط السماح والمنع.
- `calculations`: حسابات تجارية؛ للأموال نحدد العملة والدقة والتقريب وتمثيل القيم قبل التنفيذ.
- `functions`: logic تجاري لا يطابق التصنيفات السابقة.
- `types` و`errors`: خاصة بالموديول؛ لا تنتقل إلى `shared` إلا إن كانت عامة فعلًا.

### 5.4 `data-gateway/internal/`

```text
Operations
  → Data Gateway
  → Internal Functions
  → Repositories
  → Database
```

- `functions`: تجميع وصول بيانات أو تحويل أو عزل مفيد للعملية. لا ننشئ وظيفة تطابق repository call بلا قيمة.
- `repositories`: مالك Raw SQL الخاص بجداول الموديول فقط؛ يستقبل executor/transaction وبيانات محددة، لا request/runtime كاملًا.
- `mappers`: تحويل row/storage representation إلى module representation؛ لا SQL ولا authorization complex.
- `migrations`: الموديول يملك schema changes الخاصة ببياناته؛ migration runner مركزي يُصمم لاحقًا.

الاستعلامات parameterized دائمًا. projection لجلب الحقول اللازمة فقط. لا cross-module SQL، ولا تعديل migration لجداول موديول آخر دون قرار تكامل معلن.

### 5.5 `integration/`
هو الحد المصرح للتكامل بين الموديولات، ويستبدل `data-gateway/external/` دون تغيير ملكية SQL أو البيانات. يشمل الوظائف والعمليات وليس الوصول للبيانات فقط.

```text
Accounting Operation
  → accounting/integration/imports
  → availability guard → authorized contract binding
  → customers/integration/exports
  → customers internal implementation
```

`imports` تمثل ما يستهلكه الموديول، `exports` ما يقدمه مالك البيانات، و`contracts` يحدد input/output/errors/caller scope/side effects/versioning. لا يفترض الاستدعاء الداخلي HTTP، ولا يحق للمستهلك معرفة tables أو repositories الخاصة بالمنتج. `dependencies/` يجمع `module.dependencies.ts` و`features.dependencies.ts` و`workflows.dependencies.ts` و`api.dependencies.ts` من مصدر واحد لكل تعريف؛ مثال `accounting.createInvoice: { dependsOn: ["customers.getSummary"] }` مقابل `accounting.readInvoices: { dependsOn: [] }`. `state/availability.store.ts` يستقبل snapshot غير قابل للتعديل من المستهلك، و`availability.selectors.ts` يقرأ الإتاحة وأسباب المنع. Imports تكون functions محقونة ومربوطة بعقد مصرح به، ولا يسمح binding باستدعاء capability غير معلنة أو غير متاحة؛ يحافظ على caller/tenant context والـtransaction executor المصرح به عند الحاجة. عند التعطيل تُمنع العمليات الجديدة وتُدار العمليات النشطة وفق settlement/transaction policy دون حذف بيانات أو افتراض rollback.

---

## 6. Database Infrastructure والـTransactions

`infrastructure/database` يملك connection pools، query execution، transaction executor، lifecycle، health. الموديول يملك SQL وbusiness transaction boundary.

```text
Operation
  → database.transaction(tx)
  → repository A(tx)
  → repository B(tx)
  → COMMIT أو ROLLBACK
```

لا تستخدم خطوات transaction اتصالات عشوائية مختلفة. لا يعني HTTP timeout أو client disconnect أن قاعدة البيانات عملت rollback؛ قد يكون commit حدث بالفعل. DB constraints والـunique indexes جزء من حماية invariants ولا تستبدلها فحوصات `exists()` داخل التطبيق.

---

## 7. Backend API Engine

مكانه: `src/infrastructure/api-engine`. هو مستقل عن Express في core، ويرتبط بالإطار عبر adapter فقط.

```text
api-engine/
├── adapters/http/
│   ├── express.adapter.ts
│   ├── request.mapper.ts
│   └── response.mapper.ts
├── core/
│   ├── gateway.ts
│   ├── gateway.factory.ts
│   ├── gateway.bootstrap.ts
│   ├── lifecycle/
│   ├── orchestration/
│   └── runtime/
├── interfaces/
├── inbound/
├── outbound/
├── shared/
├── tests/
└── index.ts
```

### 7.1 Core

- **Gateway:** الواجهة العامة: initialize/start/stop/getStatus/registerRoute/handleRequest. يفوض ولا ينفذ التفاصيل.
- **Gateway Factory:** composition root الداخلي؛ ينشئ shared services مرة واحدة ويحقنها صراحة في المستهلكين.
- **Gateway Bootstrap:** يهيئ المحرك ويسجل routes التي يمررها التطبيق أو Module Manager؛ لا يعتمد داخليًا على تفاصيل موديولات البزنس.
- **Lifecycle Manager:** الحالات `Created → Initializing → Ready → Running → Stopping → Stopped` و`Failed` عند الفشل الجسيم.
- **Request Orchestrator:** ينسق inbound حتى dispatch.
- **Response Orchestrator:** يحول result/error إلى response آمنة قابلة للإرسال.
- **Completion Coordinator:** ينهي الطلب idempotently ويحرر فقط الموارد التي اكتسبها الطلب وانتهى استخدامها فعليًا.

### 7.2 Runtime

يُنشأ Runtime واحد لكل HTTP request ويحمل فقط الحالة المؤقتة للبوابة: requestId، route، policy snapshot، trusted identity، validated input، context، permit، deadline، cancellation، trace، idempotency metadata، response callback، execution/delivery outcomes.

`RuntimeStore` هو `Map` محلي للمراجع النشطة. `RequestRegistry` يسجل metadata/state تشغيليًا بحد retention، ولا ينسخ كامل Runtime. لا تخزن tokens أو raw sensitive bodies أو Express connection references داخل Registry أو logs.

`ExecutionContext` الذي يصل للموديول أصغر من Runtime: validated data، identity/scope الموثوقان، deadline/signal/trace اللازمون. لا يحتوي callback أو permit أو internals خاصة بالبوابة.

### 7.3 العقود الأساسية التسعة

1. Gateway Contract
2. Route Contract
3. Request Contract
4. Response Contract
5. Error Contract
6. Authentication Contract
7. Authorization Contract
8. Execution Policy Contract
9. Transport Contract

TypeScript interfaces لا تحمي network data وقت التشغيل؛ validation schema/runtime validation مطلوبة للطلبات والعقود الشبكية مستقبلًا. لا تزال `GatewayStatus` و`ExecutionContext` وpath params والـwire response final shape قرارات تفصيلية لازمة قبل الإنتاج.

### 7.4 Inbound: 14 مكوّنًا

| # | المكوّن | مسؤوليته |
|---:|---|---|
| 1 | Request Receiver | فحص readiness وتسجيل وقت الاستقبال |
| 2 | Request Identifier | requestId داخلي غير موثوق كهوية أمنية |
| 3 | Request Parser | تنظيم body/query/path بلا تكرار JSON parsing |
| 4 | Request Validator | schema/type/shape validation لا business state |
| 5 | Security Manager | headers/limits/content/trusted proxy/fحوصات مبكرة |
| 6 | Authentication Manager | هوية موثوقة من provider |
| 7 | Authorization Manager | route-level authorization |
| 8 | Rate Limiter | معدل الوصول، مستقل عن active concurrency |
| 9 | Concurrency Manager | permits منطقية وحجز/تحرير آمنان |
| 10 | Request Scheduler | bounded queue، fairness، priority، cancellation |
| 11 | Admission Controller | Execute أو Queue أو Reject بتنسيق ذري |
| 12 | Context Manager | ExecutionContext محدود للموديول |
| 13 | Request Router | register/resolve، featureId metadata، 404/405/conflicts |
| 14 | Request Dispatcher | قراءة الإتاحة عبر عقد محقون قبل استدعاء handler المسجل فقط |

### 7.5 Outbound: 11 مكوّنًا

| # | المكوّن | مسؤوليته |
|---:|---|---|
| 15 | Response Receiver | استلام result وتسجيل وقت عودته |
| 16 | Response Validator | التحقق من output/final response contracts |
| 17 | Error Handler | تصنيف الأخطاء إلى safe response بلا stack/SQL، ومنها FEATURE_UNAVAILABLE |
| 18 | Response Processor | metadata/pagination عامة بلا logic تجاري |
| 19 | Response Sanitizer | allowlist/field policy كدفاع إضافي لا بديل للصلاحيات |
| 20 | Response Formatter | success/error envelope المناسب |
| 21 | Status Manager | HTTP status الصحيح |
| 22 | Headers Manager | content type/request ID/cache/security/retry headers |
| 23 | Response Serializer | logical body إلى bytes/string مرة واحدة |
| 24 | Compression Manager | ضغط مشروط بلا double compression |
| 25 | Response Sender | callback الإرسال؛ single-delivery guard مطلوب |

### 7.6 Shared Services: 14 مكوّنًا

Configuration Manager، Policy Resolver، Request Registry، Performance Monitor، Adaptive Controller، Logging Manager، Timeout Manager، Cancellation Manager، Circuit Breaker، Idempotency Manager، Health Monitor، Tracing Manager، Resource Manager، Lifecycle Manager.

هذه services ليست pipeline. تُحقن فقط في المكوّن الذي يحتاجها. لا تفشل logging/tracing العادية الطلب التجاري. لا يسمح لـAdaptive Controller بحجز permits أو تغيير الأمن؛ ينتج قرار حد فقط، ويفعل بعد metrics واختبارات واقعية.

---

## 8. مسار طلب HTTP النهائي

```text
Express Adapter
  → Request Mapper
  → Gateway: create local Runtime
  → Receiver / Identifier / RuntimeStore / Registry
  → early Security + pre-auth rate limit
  → Router + Policy snapshot
  → Authentication + Authorization
  → post-auth scoped rate limit
  → Parser + runtime schema Validation
  → Context creation
  → Idempotency reservation when policy requires it
  → Admission: permit أو bounded queue أو reject
  → Dispatcher (availability guard) → Registered Module API → Operation
  → Business + Data Gateway → PostgreSQL
  → Response pipeline
  → Transport callback → client
  → Completion: settle, release, clear, record, remove Runtime
```

كل مرحلة مكلفة تفحص remaining deadline وcancellation عند الاقتضاء. لا يبدأ queued request بعد cancellation أو deadline. لا يحتفظ queued request بـexecution permit. لا تحرر permit نتيجة إرسال timeout response إن كانت العملية الداخلية ما زالت تعمل.

نجاح business execution، نجاح delivery، وحالة cleanup ثلاث حالات مستقلة. قد commit العملية ثم ينقطع العميل؛ لا ترسل HTTP response ثانية ولا تعلن فشل البزنس تلقائيًا. عند غياب capability مطلوبة يرفض Dispatcher التنفيذ بخطأ `FEATURE_UNAVAILABLE` آمن؛ يبقى authorization مستقلاً ويعاد فحص الإتاحة عند خروج الطلب من queue وقبل الأثر التجاري داخل Operation. حالة عدم الإتاحة المؤقتة يمكن تمثيلها بـ503، أما تعطيل الوظيفة الدائم فيحدد وفق error contract النهائي؛ لا يُكشف graph داخلي للمستخدم غير المصرح.

---

## 9. الأمن والاعتمادية

- لا تثق بـuserId/tenantId/permission/priority في body أو header من العميل.
- route authorization في المحرك؛ entity/record-level authorization وtenant scope في الموديول والـqueries. تُوفر حالة الموديولات والوظائف العامة للفرونت عبر `GET /system/capabilities` بعد التحقق من الهوية والنطاق؛ response illustrative: `{ revision: 12, modules: { accounting: true }, capabilities: { "accounting.createInvoice": false } }`. تُرشح حسب tenant/user والصلاحيات، ولا تعرض internals أو بيانات حساسة. الفرونت يدمجها مع اعتمادياته المحلية ويعيد جلبها عند التهيئة/تغير السياق أو revision/خطأ عدم الإتاحة؛ الباك يظل المرجع النهائي، والـsnapshot ليس تصريحًا أمنيًا.
- Parameterized SQL، allowlist للأسماء الديناميكية، allowlist لحقول الإدخال.
- size/content-type/method/path limits مبكرًا؛ لا تعتمد على Content-Length وحده.
- error response آمنة؛ diagnostics في logs/traces المقيدة فقط.
- idempotency حساس: key + caller/tenant scope + operation + canonical fingerprint + atomic reservation + durable result reference.
- لا تدع Redis lock وحده يزعم exactly-once؛ لا ادعاء exactly-once إلا بضمانات مثبتة عبر كل حدود الأثر.
- Circuit breaker يعزل dependency محددة ولا يعطل التطبيق كله؛ retry مستقل ومحدود ولا يعيد write غير آمن.

---

## 10. Distributed-Ready Evolution

### 10.1 ما يُنفذ الآن

| المجال | القرار الحالي |
|---|---|
| التشغيل | instance واحدة، Modular Monolith |
| module communication | local integration imports/exports contracts + centrally resolved capabilities |
| Runtime / HTTP queue / AbortController | محلية للـinstance |
| business data | PostgreSQL durable state |
| idempotency للعمليات الحساسة | durable store وتنسيق مع transaction قدر الإمكان |
| deployment profile | Local Development وSingle Instance Production |
| observability | structured logs + trace/correlation fields محليًا |
| state contracts | فقط عند وجود استبدال حقيقي أو correctness requirement |

### 10.2 ما نصممه محليًا لكن لا نشغل distributed infra له الآن

- `RateLimitStore` بعقد atomic؛ Memory provider محلي الآن وRedis provider مستقبلي عند الحاجة للحد العام.
- Local concurrency coordinator الآن؛ distributed permit contract فقط حيث يوجد global capacity requirement.
- Request Registry metadata instance-aware اختياريًا؛ Runtime لا يُوزع.
- Instance Identity يولد في Bootstrap ويوفر لـlogs/traces/health.
- Distributed Context صغير وقابل للتسلسل: correlation/trace/parent span/caller service/verified identity subset/deadline/idempotency key.
- Module integration contracts asynchronous-friendly، مع distinction بين local implementation وremote implementation.
- contract versioning عند API boundaries والـremote/events فقط، وليس لكل function داخلية.

### 10.3 ما يؤجل حتى توجد الحاجة

Distributed rate limits، global concurrency، shared registry، remote cancellation، remote module clients، durable jobs، broker، outbox، central logs/traces، multi-instance deployment، replication، services extraction، Kubernetes، service mesh، multi-region.

### 10.4 تصنيف state

| State | الآن | مستقبلًا عند الحاجة |
|---|---|---|
| Request Runtime/Runtime Store | local RAM فقط | يبقى local؛ الربط بالـtrace metadata فقط |
| HTTP queue/connection/callback | local RAM | لا تُنقل إلى broker |
| business data | PostgreSQL | service-owned storage عند extraction |
| idempotency الحساسة | durable PostgreSQL contract | shared durable store وفق ownership |
| rate counters | local memory | atomic shared provider للـglobal scope |
| permits | local | distributed lease/fencing فقط للحد العام الحقيقي |
| registry | local bounded metadata | metadata مشتركة instance-aware عند حاجة تشغيلية |
| tracing/logging | محلي | OTel/collector/central sink |
| configuration | validated snapshot | versioned provider وخطة rollout |
| workflow/job/event delivery | غير مفروض | durable state/outbox/inbox عند احتياج فعلي |

### 10.5 قواعد extraction

عند استخراج Module إلى Service: نحدد ownership للبيانات والعمليات، imports/exports، transaction boundaries، identity propagation، remote contract، idempotency/retry، telemetry، failover/recovery. local call لا يصبح HTTP لمجرد النقل؛ يُستبدل implementation الـintegration import فقط بعد تفعيل remote adapter. لا نفترض distributed transaction أو compensation ممكنة دائمًا.

للـcross-service workflows نحدد إن كان invariant يحتاج strong consistency أم يمكنه eventual consistency. عند reliable event delivery ندرس Transactional Outbox + consumer deduplication بعد commit، لا قبل commit.

---

## 11. Deployment Profiles

| Profile | التشغيل | المزوّدات المطلوبة |
|---|---|---|
| Local Development | instance محلية | memory operational state، local DB/dev config |
| Single Instance Production | instance واحدة | PostgreSQL، Express، local operational providers، health/logging |
| Multi-Instance Production | instances خلف Load Balancer | shared auth/idempotency وscope-limits فقط عند الحاجة، instance identity، readiness/draining |
| Standalone Service | module/service محدد | remote communication/security/trace propagation |
| Distributed Worker | background executable work | durable job contract/worker ownership، لا HTTP Runtime |

Bootstrap يختار profile عبر configuration خارج الكود، ويتحقق من providers المطلوبة ويملك lifecycle لها. لا توجد bootstraps متكررة لكل profile.

---

## 12. الاختبارات ومعايير القبول

### الآن

- Unit: business rules/calculations/mappers/components المعزولة.
- Integration: repositories مع PostgreSQL اختبار، module imports/exports، registration، transactions، dependency resolution/distribution، scoped capabilities API.
- E2E: HTTP → Engine → Module → DB → Response.
- Security: auth/authz/validation/data exposure/SQL injection protection.
- Concurrency: permits، queue، unique constraints، idempotency.
- Resilience: timeout/cancellation/disconnect/DB failure/shutdown.
- Architecture: dependency rules، عدم وجود Express في Business، منع cross-module repository imports. تُختبر قوائم الاعتماديات الفارغة، غياب الاعتماد الفرعي والأساسي، الاعتمادية المتسلسلة والدائرية، توافق البدائل، منع direct invocation، تحديث الإتاحة أثناء queue/execution، وعزل نتائج المستخدمين والشركات.

### عند إدخال distributed features

- Contract compatibility/runtime schema tests.
- Provider atomicity/failure tests.
- Multi-instance authentication/idempotency/shared scopes.
- instance crash/stale lease/lost-cancellation/partial failure tests.
- service impersonation/delegated identity/tenant isolation tests.
- load/stress/soak/horizontal scaling tests بمؤشرات مقاسة لا مفترضة.

لا توجد حاليًا أرقام RPS أو p95/p99 أو memory/SLA معتمدة؛ تُحدد بعد baseline وload tests واقعية.

---

## 13. خارطة التنفيذ العملية

1. **Foundation:** repo structure، strict TypeScript، dependency rules، base contracts.
2. **Database:** PostgreSQL executor وtransaction contract واختبارات حقيقية.
3. **Module Manager:** module definition، registration، route conflict/dependency validation، capability registry، dependency resolver، availability distribution وguard contracts.
4. **Minimum Engine:** Runtime، Receiver، Router، Context، Dispatcher، Completion، local Express adapter.
5. **Reference Module:** Customers feature كاملة API → Operation → Repository → DB → response.
6. **Security & Output:** validation، authentication/authorization provider، error handling، formatting/single delivery.
7. **Execution Control:** policy، local rate/concurrency/queue/admission.
8. **Reliability:** deadline/cancellation/idempotency/circuit breaker وفق الحاجة المثبتة.
9. **Observability:** health/logging/tracing/metrics، ثم adaptive فقط بعد measurement.
10. **Distributed Readiness:** storage/communication contracts، instance identity، context propagation، profiles، tests/design docs؛ لا infra موزعة بلا trigger تشغيلي.

---

## 14. القرارات المعلقة قبل الإنتاج

1. الشكل النهائي للعقود وExecutionContext وruntime schemas.
2. Authentication وAuthorization provider ومصادر scope/tenant.
3. Database API، pool sizing، migration runner، isolation/locking policies.
4. single final response guard وwire serialization/compression ownership.
5. admission algorithm وأوزان/limits/queue fairness وقيم timeouts؛ تقاس ولا تخمّن.
6. idempotency schema وعلاقتها transactionally بعمليات البزنس الحساسة.
7. graceful shutdown policy وسلوك queued/active requests.
8. module manifest/import-export binding/versioning، dependency/availability snapshot contracts، سياسة التعطيل أثناء التنفيذ وcapabilities API synchronization.
9. tenant model إن كان مطلوبًا.
10. deployment/CI/CD/performance targets.

## 15. الخلاصة المعتمدة

الهيكل النهائي هو **Modular Monolith صغير من أربع مناطق داخل `src`**، وموديولات مستقلة بحدود بيانات واضحة، وAPI Engine مركزي يتعامل فقط مع registered module APIs. النسخة الأولى بسيطة وقابلة للتشغيل على instance واحدة، لكنها لا تخزن correctness-critical state في ذاكرة instance وحدها ولا تلوّث Business Layer بتفاصيل HTTP أو الشبكات. يضيف التحديث نظام اعتماديات مركزيًا في Core وIntegration مستقلة لكل موديول؛ لا يضيف functional component جديدًا إلى API Engine.

الاستعداد للتوزيع يتم عبر ownership واضح، contracts محددة فقط حيث توجد compatibility/coordination boundary، runtime محلي لكل instance، وبدائل مزودات قابلة للحقن عند وجود سبب فعلي. ولا يعد هذا التقرير أن النظام موزع أو highly available أو exactly-once قبل تنفيذ واختبار تلك الضمانات.

---

## 16. استكمال تفصيلي موثّق للـAPI Engine

هذا القسم يستكمل التفاصيل التي كانت مختصرة في التقرير الأصلي، ولا يضيف مكوّنات أو patterns أو قرارات معمارية جديدة.

### 16.1 شجرة الملفات الكاملة

```text
src/infrastructure/api-engine/
├── core/
│   ├── gateway.ts
│   ├── gateway.factory.ts
│   ├── gateway.bootstrap.ts
│   ├── lifecycle/
│   │   ├── lifecycle.manager.ts
│   │   └── lifecycle.types.ts
│   ├── orchestration/
│   │   ├── request.orchestrator.ts
│   │   ├── response.orchestrator.ts
│   │   └── completion.coordinator.ts
│   └── runtime/
│       ├── gateway-runtime.types.ts
│       ├── request-runtime-context.ts
│       └── request-runtime.store.ts
├── interfaces/
│   ├── gateway.contract.ts
│   ├── route.contract.ts
│   ├── request.contract.ts
│   ├── response.contract.ts
│   ├── error.contract.ts
│   ├── authentication.contract.ts
│   ├── authorization.contract.ts
│   ├── execution-policy.contract.ts
│   └── transport.contract.ts
├── inbound/
│   ├── reception/request.receiver.ts
│   ├── identification/request.identifier.ts
│   ├── parsing/request.parser.ts
│   ├── validation/request.validator.ts
│   ├── security/security.manager.ts
│   ├── authentication/authentication.manager.ts
│   ├── authorization/authorization.manager.ts
│   ├── rate-limiting/rate.limiter.ts
│   ├── concurrency/concurrency.manager.ts
│   ├── scheduling/request.scheduler.ts
│   ├── admission/admission.controller.ts
│   ├── context/context.manager.ts
│   ├── routing/request.router.ts
│   └── dispatching/request.dispatcher.ts
├── outbound/
│   ├── reception/response.receiver.ts
│   ├── validation/response.validator.ts
│   ├── error-handling/error.handler.ts
│   ├── processing/response.processor.ts
│   ├── sanitization/response.sanitizer.ts
│   ├── formatting/response.formatter.ts
│   ├── status/status.manager.ts
│   ├── headers/headers.manager.ts
│   ├── serialization/response.serializer.ts
│   ├── compression/compression.manager.ts
│   └── sending/response.sender.ts
├── shared/
│   ├── configuration/configuration.manager.ts
│   ├── policy/policy.resolver.ts
│   ├── registry/request.registry.ts
│   ├── performance/performance.monitor.ts
│   ├── adaptive/adaptive.controller.ts
│   ├── logging/logging.manager.ts
│   ├── timeout/timeout.manager.ts
│   ├── cancellation/cancellation.manager.ts
│   ├── circuit-breaker/circuit.breaker.ts
│   ├── idempotency/idempotency.manager.ts
│   ├── health/health.monitor.ts
│   ├── tracing/tracing.manager.ts
│   └── resources/resource.manager.ts
├── adapters/http/
│   ├── express.adapter.ts
│   ├── request.mapper.ts
│   └── response.mapper.ts
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
└── index.ts
```

العدّ الوظيفي ثابت: 14 Inbound و11 Outbound و14 Shared (ويُحسب Lifecycle وظيفيًا ضمن Shared لكنه موجود فعليًا داخل `core/lifecycle`)؛ الإجمالي 39. الملفات الخاصة بالتركيب والعقود والـRuntime والـAdapter لا تغيّر هذا العدد.

### 16.2 العلاقات الداخلية وقواعد المسارات

```text
HTTP Adapter → Gateway
  → Request Orchestrator → Inbound components → registered module handler
  → Response Orchestrator → Outbound components → transport callback
  → Completion Coordinator

Shared systems: تُستدعى شرطياً من المسارين ولا تمثل pipeline مستقلة.
```

- `Gateway` نقطة الدخول العامة فقط.
- `Request Orchestrator` ينسق ولا ينفذ منطق authentication أو validation أو scheduling بنفسه.
- `Response Orchestrator` ينسق success path وerror path؛ Error Handler ليس مرحلة إجبارية في النجاح.
- `Completion Coordinator` ينفذ cleanup آمنًا عند التكرار ويكمل عمليات التنظيف المستقلة حتى لو فشلت إحداها.
- لا تدخل أي قاعدة business أو معرفة بموديول محدد إلى API Engine.

### 16.3 واجهات Core التفصيلية

| الملف | المسؤولية | الاستخدام |
|---|---|---|
| `gateway.ts` | public façade: lifecycle، route registration، request handling | تطبيق الباك إند والـadapter |
| `gateway.factory.ts` | إنشاء وربط dependencies صراحة | مرة عند تركيب engine instance |
| `gateway.bootstrap.ts` | initialize ثم register routes ثم start | bootstrap التطبيق |
| `lifecycle.manager.ts` | Created/Initializing/Ready/Running/Stopping/Stopped/Failed | gateway وhealth |
| `request.orchestrator.ts` | ترتيب inbound حتى dispatch | لكل request |
| `response.orchestrator.ts` | تجهيز response أو safe error | بعد execution أو failure |
| `completion.coordinator.ts` | settlement والتنظيف وتحرير الموارد فعليًا | في finally بعد كل request |

النموذج السابق لـ`Gateway.handleRequest` يظل مرجعًا للعلاقة فقط: ينشئ Runtime، يخزن callback، ينفذ request orchestration، ثم response orchestration أو error handling، ثم completion في `finally`. قبل الإنتاج يلزم single-response delivery guard وفصل واضح بين انتهاء HTTP delivery وانتهاء business execution.

### 16.4 Runtime وملكية حقوله

| الحقل | المالك الذي يكتبه | الغرض |
|---|---|---|
| `id`, `receivedAt` | Identifier / Receiver | تعريف وتوقيت الطلب |
| `resultReceivedAt` | Response Receiver | تسجيل وقت استلام نتيجة التنفيذ في مسار المعالجة الصادر |
| `route`, `policy` | Router / Policy Resolver | العملية وsnapshot السياسة |
| `user` | Authentication Manager | هوية موثوقة بعد التحقق |
| `validatedData` | Request Validator | مدخلات سليمة للموديول |
| `context` | Context Manager | ExecutionContext محدود |
| `permit` | Concurrency Manager | reservation بعد admission فقط |
| `deadline`, `cancellation` | Timeout / Cancellation | زمن متبقٍ وإلغاء تعاوني |
| `trace`, `idempotency` | Tracing / Idempotency | metadata تشغيلية |
| `sendResponse` | Adapter/Gateway | closure مرتبطة بالعميل الحالي |
| execution/delivery outcomes | orchestration/sender | فصل نتيجة العملية عن الإرسال |
| `completed` | Completion Coordinator | منع double cleanup |

`RuntimeStore` يحتفظ بمرجع محلي لنفس object داخل `Map` للطلبات النشطة. لا يصنع نسخة، ولا يصبح قاعدة بيانات أو سجل auditing. `RequestRegistry` يسجل حالة وتشخيصًا محدودين بمدة احتفاظ، ولا يأخذ نسخة كاملة من Runtime. `ExecutionContext` لا يمرر callback أو permit أو أسرار البوابة إلى الموديول.

### 16.5 العقود التسعة واستعمالها

| العقد | الحدود التي يضبطها |
|---|---|
| Gateway | initialize/start/stop/status/registerRoute/handleRequest |
| Route | id/module/path/method/auth/permission/policy/featureId/handler |
| Request | request موحد مستقل عن Express |
| Response | logical HTTP response قبل final wire mapping |
| Error | code/message/status/safe details فقط |
| Authentication | identity provider result |
| Authorization | route-level access decision |
| Execution Policy | timeout/priority/rate/concurrency/idempotency requirements |
| Transport | lifecycle النقل و`SendResponse` callback |

النماذج الأولية المذكورة في الوثائق تظل غير نهائية في: `GatewayStatus`، `ExecutionContext`، validation schema، path parameters، wire serialization، وسياسة رفض موحدة. لذلك لا يجوز نسخها ككود إنتاجي قبل اعتمادها واختبارها.

### 16.6 تفصيل التشغيل المتخصص

**Inbound:** يبدأ Receiver بالجاهزية ووقت الوصول؛ Identifier ينشئ ID داخلي؛ Security يطبق فحوصًا مبكرة؛ Router يحدد route ثم Policy Resolver يثبت policy؛ Authentication وAuthorization يتحققان قبل dispatch؛ Parser/Validator يعالجان data؛ Context Manager يحدّد ما يرى الموديول؛ Admission ينفذ/يصف/يرفض بالتعاون مع Scheduler وConcurrency؛ Dispatcher يفحص الإتاحة عبر interface محقونة ثم يستدعي handler المسجل.

**Outbound:** Receiver يسجل عودة النتيجة؛ Validator يفحص output؛ Processor يعالج metadata العامة؛ Sanitizer طبقة دفاع لا بديل عن projection أو record authorization؛ Formatter يبني envelope عند ملاءمته؛ Status وHeaders يحددان protocol metadata؛ Serializer ثم Compression يجريان مرة واحدة؛ Sender يستخدم callback ويمنع response ثانية.

**Shared:** Configuration يوفر validated snapshots؛ Policy Resolver يدمج global/module/route policies دون تجاوز hard limits؛ Registry محدود؛ Performance يستخدم monotonic timing للمدد؛ Timeout يرسل cancellation ولا يوقف العمل بالقوة؛ Cancellation يدير AbortController محليًا؛ Circuit Breaker per dependency؛ Idempotency durable للحالات الحساسة؛ Health يفصل liveness/readiness/dependency health؛ Logging/Tracing لا يسربان أسرارًا؛ Resource Manager لا يغلق موردًا لا يملكه.

### 16.7 HTTP Adapter

`express.adapter.ts` يربط Express فقط بالمحرك. `request.mapper.ts` يحول `req` إلى `RequestContract`. ينشئ adapter دالة `sendResponse(response)` داخل closure تحتفظ بـ`res` الصحيح لهذا الطلب. `response.mapper.ts` يفحص `headersSent` و`writableEnded` و`destroyed`، ثم يضبط status/headers/body وفق نوع البيانات المتفق عليه.

لا يحصل أي component داخلي على `Express.Response`. كما لا تتكرر serialization أو compression في adapter بعد تجهيزها داخل outbound. قبل الإنتاج يجب تحديد ownership النهائي لـbody bytes وcontent-length/encoding وحدود body وJSON parse errors وclient disconnect وtrusted proxy.

---

## 17. استكمال تنفيذ الموديولات والتواصل الداخلي

### 17.1 Module API إلى Data Gateway

```text
API Engine
  → Registered Module API Handler
  → Operation (Feature / Workflow)
      ├── Business Layer
      │   ├── Business Rules
      │   ├── Calculations
      │   └── Business Functions
      │
      ├── Data Gateway
      │   └── Internal Data Gateway
      │       ├── Internal Functions (when necessary)
      │       ├── Repositories
      │       └── Mappers
      │           → Database Infrastructure
      │               → PostgreSQL
      │
      └── Integration (imports + availability guard)
          → Authorized Module Exports
```

Operations تنسق Business Layer وData Gateway وIntegration بصورة مستقلة. `features` هي use cases واضحة. `workflows` تستخدم فقط عند تنسيق خطوات متعددة. `business/functions` تجارية خالصة؛ لا تخلط بينها وبين `data-gateway/internal/functions` التي تجمع الوصول للبيانات عند الحاجة. Mappers تحول نتائج repositories ولا تنفذ SQL أو تصل إلى PostgreSQL مباشرة.

### 17.2 اتصال موديولين

```text
Consumer Operation → integration/imports
  → availability guard → authorized contract binding
  → Provider integration/exports
  → provider internal function/operation
```

لا يقرأ المستهلك table أو repository للمزوّد مباشرة، ولا يرسل API Engine request داخليًا لمجرد أن الموديولين في نفس العملية. caller module identity تنتج من binding الموثوق، لا من نص يرسله العميل. الـbinding يتحقق من إتاحة capability وعقدها وصلاحية المستدعي، ويستدعي implementation محلية عبر DI؛ لا يستخدم globals.

إذا احتاج workflow تغييرات في أكثر من موديول، تحدد العملية بوضوح transaction boundary وowner وسلوك failure. لا يُفترض distributed transaction أو event bus أو compensation دون تصميم خاص بالحالة.

---

## 18. استكمال الجاهزية الموزعة دون تحويلها إلى تنفيذ حالي

التعديلات الستة عشر والإضافات الثمانية محفوظة كخطة تطور. الاستكمال التالي يوضح موضعها، لا يفعّل بنية موزعة الآن:

| المجال | الآن | لاحقًا عند trigger تشغيلي حقيقي |
|---|---|---|
| Stateless backend | لا mandatory user/request state في class properties؛ Runtime محلي | load balancer بلا sticky affinity للصحة العادية |
| Factory | explicit DI لمزوّدات محلية | provider بديل مثل shared store بعد تعريف guarantees |
| Bootstrap | local/single profiles | multi-instance/service/worker profile بدون duplicate bootstrap |
| Module Manager | load/bind + resolve/distribute availability محلي | subset modules أو remote dependency implementation |
| Rate limit | local store | atomic global scope provider مع expiry/fail policy |
| Concurrency | local permits | distributed leases/fencing فقط للحد العام الضروري |
| Scheduler | local HTTP queue | durable jobs منفصلة، لا نقل HTTP Runtime |
| Admission Controller | ينسق قرارات execute أو queue أو reject باستخدام local execution capacity وqueue capacity وScheduler وConcurrency Manager | optional global capacity coordination فقط عند وجود system-wide execution limit حقيقي |
| Registry | local bounded metadata | instance-aware shared metadata عند حاجة تشغيلية |
| Auth/Authz | trusted identity الآن | service identity/delegation/audience/rotation عند remote calls |
| Cancellation | AbortController محلي | authorized remote cancel command؛ لا نقل AbortController |
| Idempotency | durable sensitive-operation state | shared durable ownership عبر instances/services |
| Logs/Tracing | structured local telemetry | W3C/OTel propagation وcentral collection |
| Integration layer | local binding | remote adapter HTTP/gRPC/messaging مع network semantics |
| Operations | local transactions الصحيحة | explicit cross-service workflow/saga/outbox فقط عند الفصل |
| Internal gateway | module data ownership | service-owned data/read models/migration boundaries |

### 18.1 إضافات التصميم الثمانية

1. **Storage contracts:** عقود محددة لكل مشكلة (`RateLimitStore`، `IdempotencyStore`، إلخ)، لا generic KV abstraction مضللة.
2. **Communication contracts:** input/output/error/context/deadline/security بين local أو remote implementation.
3. **Contract versioning:** عند independent boundary فقط، مع runtime validation للبيانات الشبكية.
4. **Distributed Context:** serializable minimal metadata؛ لا Runtime أو callbacks أو permits أو raw unrelated body.
5. **Domain events:** contracts تفصل domain/integration/operational events؛ لا broker مفروض؛ outbox بعد commit عند الحاجة للموثوقية.
6. **Instance identity:** application/service/instance/environment/version للاستخدام التشغيلي، وليست credential.
7. **Failure & consistency policies:** timeout/unknown outcome/retry budget/backoff/partial failure/reconciliation بلا fallback يخرق الأمن أو المال.
8. **Distributed readiness tests:** architecture/contracts/multi-instance/failure/consistency/performance/security، تصنف حسب وقت الحاجة.

قواعد Admission المحفوظة: Scheduler يدير waiting requests، وConcurrency Manager يدير execution permits، وAdmission Controller ينسق القرار. queued أو cancelled أو expired request لا يبدأ ولا يحمل permit؛ ولا يحرر permit قبل actual execution settlement. global coordination مؤجلة ولا تُستخدم إلا لحد عام مطلوب فعليًا.

### 18.2 Distributed Context — الحدود الآمنة

```text
يُسمح: correlationId، traceId، parentSpanId، caller service metadata،
verified identity scope عند الحاجة، deadline، idempotency key.

يُمنع: Express req/res، SendResponse callback، AbortController، timers،
local permits، credentials غير مصرح بها، أو كامل Runtime.
```

كل service مستقبلي ينشئ Runtime محليًا مستقلًا، حتى إن اشترك في Trace ID مع العملية الأصلية.

---

## 19. سجل الاكتمال وحدود الاعتماد

تمت إضافة ما كان ناقصًا من: file-level API Engine structure، Core responsibilities، Runtime ownership، العقود، adapter/callback model، execution/delivery state separation، internal data gateway/integration module boundaries، state ownership، وخريطة distributed readiness.

وتظل البنود التالية **غير معتمدة وليست مُخترعة في هذا التقرير**:

- Database Infrastructure API النهائي وpool sizing وmigration runner.
- Module definition/manifest وimport-export registry وdependency/availability contracts وfrontend synchronization النهائية.
- كل TypeScript interface production signature وruntime schemas.
- algorithm وقيم scheduler/admission/concurrency/rate/timeout.
- distributed storage provider وdistributed transaction design.
- performance/availability/SLA figures.

هذه الحدود مقصودة: اكتمال التوثيق لا يعني اختراع قرار غير تمت مناقشته أو اعتباره production-ready بلا اختبار.

---

## 20. الأمثلة المرجعية المستعادة للـCore والـTransport

### 20.1 Gateway — نموذج توضيحي مرجعي

**الملف:** `src/infrastructure/api-engine/core/gateway.ts`  
**يُنشأ:** مرة بواسطة `GatewayFactory`.  
**تُستدعى دوال lifecycle:** عند startup/shutdown.  
**تُستدعى `handleRequest`:** مرة لكل HTTP request.

```ts
import { createRuntime } from "./runtime/request-runtime-context.js";

export class Gateway {
  constructor(
    private readonly lifecycle: LifecycleManager,
    private readonly router: RequestRouter,
    private readonly requestOrchestrator: RequestOrchestrator,
    private readonly responseOrchestrator: ResponseOrchestrator,
    private readonly completionCoordinator: CompletionCoordinator,
  ) {}

  async initialize(): Promise<void> {
    await this.lifecycle.initialize();
  }

  async start(): Promise<void> {
    await this.lifecycle.start();
  }

  async stop(): Promise<void> {
    await this.lifecycle.stop();
  }

  getStatus(): GatewayStatus {
    return this.lifecycle.getStatus();
  }

  registerRoute(route: RouteContract): void {
    this.router.register(route);
  }

  async handleRequest(
    request: RequestContract,
    sendResponse: SendResponse,
  ): Promise<void> {
    const runtime = createRuntime();
    runtime.sendResponse = sendResponse;

    try {
      const result = await this.requestOrchestrator.execute(request, runtime);
      await this.responseOrchestrator.execute(result, runtime);
    } catch (error) {
      await this.responseOrchestrator.handleError(error, runtime);
    } finally {
      await this.completionCoordinator.complete(runtime);
    }
  }
}
```

هذا المثال يشرح التفويض لا التنفيذ الإنتاجي النهائي. يلزم قبل الإنتاج حماية single final response، وفحص هل بدأ delivery بالفعل، وعدم اعتبار إرسال timeout response دليلًا على توقف العملية أو أحقية تحرير permit.

### 20.2 Gateway Factory وDependency Injection

**الملف:** `core/gateway.factory.ts`  
الـFactory هو composition root الداخلي: ينشئ كل shared object مرة واحدة لكل engine instance، ثم يمرر المرجع نفسه إلى المستهلكين الذين يحتاجونه. لا ينشئ `currentUser` أو request-specific data داخل classes shared، ولا ينشئ component جديدًا لكل request.

```ts
// Illustrative wiring; final constructor signatures remain unresolved.
export function createGateway(/* validated application dependencies incl. availabilityReader */): GatewayContract {
  const configuration = new ConfigurationManager(configSource);
  const logger = new LoggingManager(logSink);
  const registry = new RequestRegistry();
  const runtimeStore = new RuntimeStore();
  const router = new RequestRouter();
  const concurrency = new ConcurrencyManager();
  const scheduler = new RequestScheduler();
  const admission = new AdmissionController(scheduler, concurrency);
  const requestOrchestrator = new RequestOrchestrator({
    receiver, identifier, runtimeStore, registry, security, rateLimiter,
    router, policyResolver, authentication, authorization, parser, validator,
    contextManager, idempotency, admission, dispatcher, // dispatcher receives injected availabilityReader
  });
  const responseOrchestrator = new ResponseOrchestrator({
    receiver: responseReceiver, validator: responseValidator, processor,
    sanitizer, formatter, statusManager, headersManager, serializer,
    compressor, sender, errorHandler,
  });
  const completion = new CompletionCoordinator({
    concurrency, scheduler, timeout, cancellation, registry, runtimeStore,
    performance, tracing, logger,
  });
  const lifecycle = new LifecycleManager(configuration, transport, resources);
  return new Gateway(
    lifecycle, router, requestOrchestrator, responseOrchestrator, completion,
  );
}
```

الـFactory قد يحقن لاحقًا implementation مختلفًا لعقد قائم، مثل memory أو shared `RateLimitStore`، لكن هذا لا يحول engine إلى Service Locator ولا يجعل distributed provider مطلوبًا حاليًا.

### 20.3 Gateway Bootstrap وعلاقته بـApplication Bootstrap

**الملف:** `core/gateway.bootstrap.ts` داخل API Engine، وهو غير `src/core/bootstrap.ts` الخاص بالتطبيق كله. لا يعتمد هذا الملف على concrete `ModuleManager`؛ Application Core يستدعي `moduleManager.getRoutes()` ثم يمرر definitions للحد الفاصل الخاص بالمحرك. التوقيع النهائي لمصدر routes ما زال غير محسوم.

```ts
export async function bootstrapGateway(
  gateway: GatewayContract,
  routes: Iterable<RouteContract>,
): Promise<GatewayContract> {
  await gateway.initialize();
  for (const route of routes) {
    gateway.registerRoute(route);
  }
  await gateway.start();
  return gateway;
}
```

```text
Application Bootstrap: config → database → factory/module manager → gateway bootstrap → transport
Gateway Bootstrap:     create gateway already happened → initialize → register module routes → start
```

`ModuleManager` يجمع definitions ويحل الاعتماديات خارج المحرك ويحقن availability reader في Dispatcher؛ API Engine لا يستورد Customers/Accounting مباشرة. يبدأ HTTP Adapter بعد نجاح initialization وتسجيل routes.

### 20.4 Lifecycle — الحالات والسلوك

```text
Created → Initializing → Ready → Running → Stopping → Stopped
                              ↘ Failed عند فشل جسيم
```

| الحالة | السلوك |
|---|---|
| Created | objects موجودة ولم تُجهز |
| Initializing | config/resources/dependencies/transport تُجهز وتُفحص |
| Ready | engine صالحة للتشغيل ولم تبدأ الاستقبال |
| Running | الطلبات تقبل وفق admission policies |
| Stopping | يمنع admission الجديد؛ queued/active work يُدار حسب shutdown policy |
| Stopped | الموارد المملوكة أُغلقت |
| Failed | فشل يمنع initialization أو continuation الطبيعي |

لا توجد قيم زمنية معتمدة للـdrain أو force termination. الإلغاء تعاوني، ولا يحرر Lifecycle موردًا ما زال يستخدمه request فعليًا.

### 20.5 Request Orchestrator — النموذج وتسلسل المسؤوليات

```ts
async execute(request: RequestContract, runtime: RequestRuntime) {
  this.receiver.receive(request, runtime);
  this.identifier.identify(runtime);
  this.runtimeStore.add(runtime.id, runtime);
  this.registry.register(runtime.id);

  await this.security.check(request, runtime);
  await this.rateLimiter.check(request, runtime); // pre-auth scope when configured

  runtime.route = this.router.resolve(request);
  runtime.policy = this.policyResolver.resolve(runtime.route);
  runtime.user = await this.authentication.authenticate(request, runtime);
  await this.authorization.authorize(runtime.user, runtime.route);
  await this.rateLimiter.checkAuthenticatedScope(runtime);

  const parsed = this.parser.parse(request);
  runtime.validatedData = this.validator.validate(parsed, runtime.route);
  runtime.context = this.contextManager.create(runtime);

  await this.idempotency.checkOrReserveWhenRequired(runtime);
  await this.admission.admit(runtime);
  return this.dispatcher.dispatch(runtime.route, runtime.context);
}
```

هذا التسلسل يوضح orchestration فقط؛ كل component ينفذ مسؤوليته. فحص rate limit الدقيق بعد الهوية، deadlines/cancellation، وفحص استمرار صحة security/session قبل التنفيذ من متطلبات policy عند الحاجة. Admission وحده ينسق execute/queue/reject؛ Scheduler لا يحجز permit، وConcurrency لا يختار من ينتظر. Dispatcher يقرأ الإتاحة الحالية بعد admission، والـOperation تعيد التحقق قبل التنفيذ الداخلي أو أي side effect.

### 20.6 Response Orchestrator — success وerror paths

```ts
async execute(
  result: unknown,
  runtime: RequestRuntime,
): Promise<void> {
  let data = this.receiver.receive(
    result,
    runtime,
  );
  this.validator.validate(
    data,
    runtime,
  );
  data = this.processor.process(
    data,
    runtime,
  );
  data = this.sanitizer.sanitize(
    data,
    runtime,
  );
  const formattedBody = this.formatter.format(
    data,
    runtime,
  );
  const statusCode = this.statusManager.resolve(
    runtime,
  );
  const headers = this.headersManager.build(
    runtime,
  );
  let response: ResponseContract = {
    requestId: runtime.id,
    statusCode: statusCode,
    headers: headers,
    body: formattedBody,
  };
  response = this.serializer.serialize(
    response,
  );
  response = await this.compressor.compress(
    response,
    runtime,
  );
  await this.sender.send(
    response,
    runtime,
  );
}
```

```text
Success: Receiver → Validator → Processor → Sanitizer → Formatter → Status → Headers → Serializer → Compression when applicable → Sender
Error:   caught error → Error Handler → safe logical error response → normal final response preparation subject to delivery state
```

Error Handler لا يُستدعى لكل success response. Compression تُطبق فقط حين تسمح policy ونوع/حجم المحتوى بذلك. الاستجابة المنطقية تختلف عن serialized wire response؛ كما أن execution outcome وdelivery outcome وcleanup outcome حالات مستقلة. لا تحاول error path إرسال استجابة ثانية عندما تكون headers/body قد بدأت بالفعل. ownership النهائي للـwire format وcontent-length وserialization/compression contracts ما زال غير محسوم.

### 20.7 Completion Coordinator

يقرأ ما اكتسبه runtime فعليًا ثم، بالترتيب المناسب، يوقف timers، ينظف cancellation listeners، يحدث Registry، يسجل metrics/final events، ينهي traces، يحرر permit بعد actual settlement، يوقظ/يعيد جدولة ما يلزم، ثم يحذف Runtime reference. `complete()` idempotent: لا double permit release، ولا double timer disposal، ولا data corruption إذا استدعي مرتين. فشل خطوة cleanup لا يمنع cleanup مستقلًا آخر.

### 20.8 Express Adapter وmappers

**الملفات:** `adapters/http/express.adapter.ts`، `request.mapper.ts`، `response.mapper.ts`.

```ts
export class ExpressAdapter {
  readonly app = express();
  server: ReturnType<typeof this.app.listen> | null = null;
  constructor(private readonly gateway: GatewayContract) {}

  initialize(): void {
    this.app.use(express.json());
    this.app.use(async (req, res) => {
      const request = mapRequest(req);
      const sendResponse: SendResponse = (response) => mapResponse(response, res);
      await this.gateway.handleRequest(request, sendResponse);
    });
  }

  start(port: number): Promise<void> {
    return new Promise((resolve, reject) => {
      this.server = this.app.listen(port);
      this.server.once("listening", () => resolve());
      this.server.once("error", reject);
    });
  }

  stop(): Promise<void> {
    return new Promise((resolve, reject) => {
      if (!this.server) return resolve();
      this.server.close((error) => {
        if (error) return reject(error);
        this.server = null;
        resolve();
      });
    });
  }
}

export function mapRequest(req: Express.Request): RequestContract {
  return { method: req.method, path: req.path, headers: req.headers,
    body: req.body, query: req.query, ip: req.ip };
}

export function mapResponse(response: ResponseContract, res: Express.Response): void {
  if (res.headersSent || res.writableEnded || res.destroyed) {
    throw new Error("Response cannot be sent");
  }
  res.status(response.statusCode);
  res.set(response.headers);
  res.send(response.body);
}
```

`sendResponse` تُنشأ داخل adapter لأنها closure تحتفظ بـ`res` الصحيح للطلب. لا تنفذ لحظتها؛ تُخزن داخل Runtime ويستدعيها `ResponseSender` بعد تجهيز response. بذلك لا يستورد core Express. أمثلة adapter تعليمية: ownership النهائي للـserialization/compression، body limits، parsing failures، disconnect، وstart/stop signatures ما زالت غير نهائية.

---

## 21. التعريفات التوضيحية الكاملة للعقود التسعة

**جميع التعريفات التالية illustrative TypeScript contracts وليست توقيعات production نهائية.**

```ts
// interfaces/gateway.contract.ts
export interface GatewayContract {
  initialize(): Promise<void>;
  start(): Promise<void>;
  stop(): Promise<void>;
  getStatus(): GatewayStatus;
  registerRoute(route: RouteContract): void;
  handleRequest(request: RequestContract, sendResponse: SendResponse): Promise<void>;
}

// interfaces/route.contract.ts
export interface RouteContract {
  id: string;
  module: string; featureId: string;
  path: string;
  method: string;
  authenticationRequired: boolean;
  permission: string | null;
  policy: ExecutionPolicyContract;
  handler: (context: ExecutionContext) => Promise<unknown>;
}

// interfaces/request.contract.ts
export interface RequestContract {
  method: string;
  path: string;
  headers: Record<string, string | string[] | undefined>;
  query: Record<string, unknown>;
  body: unknown;
  ip: string;
}

// interfaces/response.contract.ts
export interface ResponseContract {
  requestId: string;
  statusCode: number;
  headers: Record<string, string>;
  body: unknown;
}

// interfaces/error.contract.ts
export interface ErrorContract {
  code: string;
  message: string;
  statusCode: number;
  details?: unknown;
}

// interfaces/authentication.contract.ts
export interface AuthenticationResult {
  authenticated: boolean;
  userId: string | null;
  sessionId: string | null;
}
export interface AuthenticationContract {
  authenticate(request: RequestContract): Promise<AuthenticationResult>;
}

// interfaces/authorization.contract.ts
export interface AuthorizationResult { allowed: boolean; reason?: string; }
export interface AuthorizationContract {
  authorize(userId: string, route: RouteContract): Promise<AuthorizationResult>;
}

// interfaces/execution-policy.contract.ts
export interface ExecutionPolicyContract {
  timeoutMs: number;
  priority: number;
  rateLimitEnabled: boolean;
  concurrencyEnabled: boolean;
  maxConcurrentRequests: number;
  idempotencyRequired: boolean;
}

// interfaces/transport.contract.ts
export type SendResponse = (response: ResponseContract) => void | Promise<void>;
export interface TransportContract {
  initialize(): void | Promise<void>;
  start(): Promise<void>;
  stop(): Promise<void>;
}
```

Consumers: Gateway يستخدم Gateway/Request/Transport؛ Router وDispatcher يستخدمان Route؛ inbound يستخدم Request/Auth/Authz/Policy؛ outbound يستخدم Response/Error/Transport. `details` لا تعني public disclosure، و`unknown` في request body لا يعني runtime validation. ما زال يلزم حسم auth context الأوسع، tenant scope، schemas، response wire types وTransport port configuration.

### 21.1 أمثلة المكونات الصغيرة المتاحة سابقًا

```ts
// inbound/reception/request.receiver.ts
receive(request: RequestContract, runtime: RequestRuntime): RequestContract {
  if (this.lifecycle.getStatus() !== "Running") {
    throw new Error("Gateway unavailable");
  }
  runtime.receivedAt = Date.now();
  return request;
}

// inbound/identification/request.identifier.ts
import { randomUUID } from "node:crypto";
identify(runtime: RequestRuntime): string {
  const id = randomUUID();
  runtime.id = id;
  return id;
}

// inbound/dispatching/request.dispatcher.ts
async dispatch(route: RouteContract, context: ExecutionContext): Promise<unknown> {
  this.availabilityReader.assertAvailable(route.featureId, context); return route.handler(context);
}

// outbound/reception/response.receiver.ts
receive(result: unknown, runtime: RequestRuntime): unknown {
  runtime.resultReceivedAt = Date.now();
  return result;
}

// outbound/sending/response.sender.ts
async send(response: ResponseContract, runtime: RequestRuntime): Promise<void> {
  await runtime.sendResponse(response);
}
```

هذه أمثلة تعليمية متاحة من المصادر: لا تكفي وحدها لإثبات error taxonomy أو delivery guard أو final runtime types.

### 21.2 Runtime وRuntime Store — النماذج المستعادة

```ts
export function createRuntime() {
  return {
    id: null,
    receivedAt: null,
    resultReceivedAt: null,
    user: null,
    route: null,
    policy: null,
    validatedData: null,
    context: null,
    permit: null,
    deadline: null,
    cancellation: null,
    trace: null,
    idempotency: null,
    sendResponse: null,
    executionOutcome: null,
    deliveryOutcome: null,
    completed: false,
  };
}

const runtimeStore = new Map();
runtimeStore.set(runtime.id, runtime);
const currentRuntime = runtimeStore.get(runtime.id);
runtimeStore.delete(runtime.id);
```

`Map` يحتفظ بالمرجع ذاته لا clone؛ لذلك ترى المكونات المصرح لها تغيرات نفس Runtime. الحذف يكون بعد actual execution settlement والتنظيف، لا لمجرد انتهاء اتصال العميل أو timeout response.

### 21.3 Public API وModule Registration

```ts
// api-engine/index.ts
export { createGateway } from "./core/gateway.factory";
export { bootstrapGateway } from "./core/gateway.bootstrap";
export type { GatewayContract } from "./interfaces/gateway.contract";
export type { RouteContract } from "./interfaces/route.contract";

// modules/customers/api/routes.ts — illustrative
export const routes = [{
  id: "customers.create",
  module: "customers", featureId: "customers.create",
  method: "POST",
  path: "/customers",
  authenticationRequired: true,
  permission: "customers.create",
  policy: customersCreatePolicy,
  handler: createCustomerHandler,
}];

// Application Core owns the binding.
for (const route of moduleManager.getRoutes()) gateway.registerRoute(route);
// Dispatcher eventually invokes: availabilityReader.assertAvailable(route.featureId, context), then route.handler(context)
```

`customersCreatePolicy` مرجع illustrative لسياسة العملية؛ لا يحدد قيم timeout أو priority أو rate/concurrency في هذا التقرير. `index.ts` يعلن public boundary محدودًا؛ لا يبرر استيراد RuntimeStore أو Sender من الخارج. `module.ts` يعرّف/يركّب الموديول للتسجيل، و`index.ts` هو entry point العام الذي يصدر definition المسموح بها. Route validation schema وModule Manager final interfaces وExecutionContext signatures غير محسومة.

### 21.4 Storage Contract — النموذج السابق

```ts
interface RateLimitStore {
  consume(
    key: string,
    policy: RateLimitPolicy,
  ): Promise<RateLimitDecision>;
}
```

```text
Rate Limiter → RateLimitStore Contract
                 ├── Local Memory Implementation
                 └── Future Distributed Implementation
```

العقد يفصل Rate Limiter عن التخزين، ولا يفرض Redis أو يخلق generic store لجميع مشكلات الاتساق. الضمانات المطلوبة — atomicity/expiry/error behavior — توثق قبل أي provider موزع.

---

## 22. مصفوفة المكونات الوظيفية الـ39

### 22.1 Inbound

| ID | Component / file | dependencies والمدخل | المخرج/الوظيفة | القيود الأساسية |
|---:|---|---|---|---|
| IN-01 | Receiver `reception/request.receiver.ts` | Lifecycle، request/runtime | `receive`/وقت الوصول | يرفض عند عدم Running؛ لا auth |
| IN-02 | Identifier `identification/request.identifier.ts` | runtime | `identify`/requestId | ليس هوية ولا idempotency key |
| IN-03 | Parser `parsing/request.parser.ts` | RequestContract | `parse`/organized data | لا يكرر JSON parse ولا business validation |
| IN-04 | Validator `validation/request.validator.ts` | parsed data/route schema | `validate`/validated data | لا يتحقق من database state |
| IN-05 | Security `security/security.manager.ts` | config/policy/request | `check` allow/reject | limits/headers؛ ليس SQL defense بديلًا |
| IN-06 | Authentication `authentication/authentication.manager.ts` | identity provider/credentials | trusted identity | لا يثق userId من client |
| IN-07 | Authorization `authorization/authorization.manager.ts` | permission provider/route | allow/deny | record-level access داخل module |
| IN-08 | Rate Limiter `rate-limiting/rate.limiter.ts` | policy/key state | `check`/allow-reject | rate ≠ active concurrency |
| IN-09 | Concurrency `concurrency/concurrency.manager.ts` | capacity/permit store | `tryAcquire/release` permit | atomic، release بعد settlement فقط |
| IN-10 | Scheduler `scheduling/request.scheduler.ts` | queue/cancellation/priority | `enqueue/remove/next` | bounded، no permit while queued |
| IN-11 | Admission `admission/admission.controller.ts` | scheduler/concurrency/policy/runtime | execute/queue/reject | لا handler؛ يمنع double admission |
| IN-12 | Context `context/context.manager.ts` | runtime | `create` execution context | لا callback/permit internals |
| IN-13 | Router `routing/request.router.ts` | route registry/request | `register/resolve` route | featureId metadata، conflicts، 404/405، no business call |
| IN-14 | Dispatcher `dispatching/request.dispatcher.ts` | route handler/context | `dispatch` result | guard before dispatch؛ لا SQL/module implementation knowledge |

### 22.2 Outbound

| ID | Component / file | dependencies والمدخل | المخرج/الوظيفة | القيود الأساسية |
|---:|---|---|---|---|
| OUT-15 | Receiver `reception/response.receiver.ts` | result/runtime | `receive`/time stamp | لا يغير result |
| OUT-16 | Validator `validation/response.validator.ts` | response schema/data | decision | invalid module output internal failure |
| OUT-17 | Error Handler `error-handling/error.handler.ts` | error/runtime | safe error | no stack/SQL؛ ليس success stage |
| OUT-18 | Processor `processing/response.processor.ts` | result/policy | processed data | لا business calculations |
| OUT-19 | Sanitizer `sanitization/response.sanitizer.ts` | field policy/data | safe data | additional layer فقط |
| OUT-20 | Formatter `formatting/response.formatter.ts` | data/outcome | envelope | يراعي 204/files/streams |
| OUT-21 | Status `status/status.manager.ts` | outcome/error map | status code | لا يحول كل شيء 500/200 |
| OUT-22 | Headers `headers/headers.manager.ts` | response/transport policy | headers | ينسق type/length/encoding |
| OUT-23 | Serializer `serialization/response.serializer.ts` | logical response/type | string/bytes | no double serialization |
| OUT-24 | Compression `compression/compression.manager.ts` | serialized body/encoding policy | encoded response | لا double compression ولا ضغط غير مفيد |
| OUT-25 | Sender `sending/response.sender.ts` | callback/final response | delivery attempt | single delivery، disconnect-aware |

### 22.3 Shared (والـLifecycle موقعه Core)

| ID | Component / file | dependencies | الوظيفة | القيود الأساسية |
|---:|---|---|---|---|
| SH-26 | Configuration `shared/configuration/...` | config source | load/get/snapshot | validates؛ لا يقرر route policy وحده |
| SH-27 | Policy Resolver `shared/policy/...` | config/route | resolve effective policy | snapshot؛ hard limits محفوظة |
| SH-28 | Request Registry `shared/registry/...` | runtime metadata | register/update/complete | bounded؛ ليس Runtime copy |
| SH-29 | Performance `shared/performance/...` | monotonic clock/events | record/snapshot | low cardinality؛ لا يغيّر limits |
| SH-30 | Adaptive `shared/adaptive/...` | metrics/admission | evaluate limits | لا يحجز permits أو يغير security |
| SH-31 | Logging `shared/logging/...` | log sink | info/warn/error | redaction؛ ليس tracing/metrics |
| SH-32 | Timeout `shared/timeout/...` | policy/cancellation | start/clear/remaining | abort لا يوقف بالقوة |
| SH-33 | Cancellation `shared/cancellation/...` | runtime/AbortController | cancel/dispose | لا rollback أو early release |
| SH-34 | Circuit Breaker `shared/circuit-breaker/...` | dependency outcomes | allow/record | per dependency؛ ليس retry manager |
| SH-35 | Idempotency `shared/idempotency/...` | durable state | reserve/complete | atomic، no generic exactly-once claim |
| SH-36 | Health `shared/health/...` | lifecycle/dependencies | check | liveness ≠ readiness |
| SH-37 | Tracing `shared/tracing/...` | trace sink/context | start/end spans | no secrets؛ ليس logging replacement |
| SH-38 | Resource `shared/resources/...` | resource owners | track/release | لا يغلق what it does not own |
| SH-39 | Lifecycle `core/lifecycle/...` | config/transport/resources | initialize/start/stop/status | drain/cancel safely؛ no business handling |

هذه الجداول تصف injected dependencies وruntime coordination، لا تعني أنها كلها source-code imports أو أن كل component يستدعي كل آخر مباشرة.

---

## 23. تصحيح مسار الموديول ومصفوفة الملكية

المخطط الصحيح يحافظ على استقلال Business Layer:

```text
Module API
  → Operations
      ├── Business Layer
      │   ├── Rules
      │   ├── Calculations
      │   └── Business Functions
      ├── Data Gateway
      │   └── Internal: Functions (when necessary) → Repositories → Database Infrastructure → PostgreSQL
      └── Integration: Imports → availability guard → Authorized provider exports
```

Operations تنسق Business Layer وData Gateway وIntegration كفروع مستقلة؛ Business لا يعتمد على repository أو database أو HTTP أو Express أو external service. Entities ليست ORM models. التواصل بين الموديولات exposed functions وليس Commands/Queries architecture مفروضة.

### 23.1 مثال Accounting ← Customers

```text
Accounting createInvoice operation
  → customers integration import: getCustomerSummary(customerId)
  → availability guard → authorized contract binding
  → Customers integration export
  → Customers internal function/repository
  → result summary to Accounting operation
```

Customers يملك customer tables وSQL/export implementation. Accounting يملك invoice operation وقواعدها. الـconsumer لا يستورد private repository ولا ينفذ `SELECT` على customers tables. local binding اليوم يمكن استبدال implementation الخاصة به لاحقًا بremote adapter، مع اختلاف حقيقي في network failure/auth/deadline/retry semantics. تعريف `accounting.createInvoice` يعلن `dependsOn: ["customers.getSummary"]`؛ عند غياب المزوّد تتوقف هذه الوظيفة فقط، وتبقى قراءة الفواتير متاحة إذا لم تعتمد عليه.

### 23.2 State Ownership Matrix

| state | owner | current scope/storage | future behavior |
|---|---|---|---|
| Request Runtime | Gateway | local RAM | يبقى local |
| Runtime references | Runtime Store | local `Map` | يبقى local |
| Request metadata | Registry | bounded local metadata | shared instance-aware عند حاجة مثبتة |
| HTTP connection/callback | Adapter/Runtime | local process/RAM | لا يُوزع |
| HTTP queue | Scheduler | local RAM | لا تتحول إلى job queue |
| permits | Concurrency | local RAM | coordination فقط للglobal limit الحقيقي |
| rate counters | Rate Limiter | local state | shared atomic store للglobal scope |
| cancellation/timers | Cancellation/Timeout | local RAM | propagate deadline/authorized cancel request فقط |
| auth state | auth provider | mechanism-specific | لا server affinity للصحة العادية |
| idempotency | Idempotency manager | durable for sensitive operations | durable shared ownership |
| metrics/circuit state | monitor/breaker | local operational state | aggregation/coordination عند الحاجة |
| config/trace context | config/tracing | snapshot/local context | versioned config/propagated metadata |
| business/workflow data | module | PostgreSQL/durable module state | service-owned durable state عند extraction |

---

## 24. التعديلات الستة عشر للـDistributed Readiness

كل بند هنا **proposal/documentation readiness**؛ لا يفرض distributed infrastructure الآن.

| ID | التعديل | السلوك المحلي المعتمد | الامتداد المستقبلي المقترح والضوابط |
|---|---|---|---|
| M01 | Stateless Architecture | Runtime/request/callback/timers محلية؛ business correctness durable | load balancing بلا mandatory sticky session؛ لا complete Runtime distribution |
| M02 | Gateway Factory | explicit local provider injection | inject shared provider فقط بعقد guarantees موثق |
| M03 | Bootstrap | Local/Single profile وresource validation | Multi-instance/service/worker profiles بلا duplicated bootstrap |
| M04 | Module Manager | load/bind modules + central dependency resolution/availability محليًا | selected modules وlocal/remote dependency implementation؛ handle cycles/version mismatch |
| M05 | Rate Limiter | policy/algorithm/state منفصلة؛ memory scope | atomic global store، expiry/clock/fail open-or-closed policy |
| M06 | Concurrency Manager | local logical permits | distributed lease/ownership/recovery/fencing فقط عند global capacity requirement |
| M07 | Request Scheduler | bounded local HTTP waiting queue | durable job/distributed work فقط بعقد executable transferable؛ لا move Runtime |
| M08 | Admission Controller | Execute/Queue/Reject مع local capacity/queue/deadline/cancel | optional global capacity دون خلط scheduler/concurrency أو partial acquisition leak |
| M09 | Request Registry | limited local operational metadata | instance/service/trace aware shared lookup عند operational need، لا Runtime/secrets |
| M10 | Authentication & Authorization | trusted end-user/route identity | service identity/delegation/audience/rotation؛ receiver enforces independently |
| M11 | Cancellation Manager | local AbortController cooperative cancel | authorized remote cancellation command؛ requested ≠ stopped/rolled back |
| M12 | Idempotency Manager | durable sensitive-operation record | cross-instance atomic reservation/reconciliation؛ no Redis-lock-only guarantee |
| M13 | Tracing & Logging | structured local fields | W3C/OTel-compatible propagation, service/instance correlation, centralized sinks optional |
| M14 | Integration (formerly External Data Gateway) | local import/export binding | remote transport implementation behind contract; local call ≠ remote call |
| M15 | Operations/Transaction Boundaries | legitimate local DB atomic transactions | classify cross-service workflows; saga/outbox/compensation only when needed |
| M16 | Internal Gateway/Data Ownership | module owns entities/tables/SQL/migrations | service-owned data/read models/replication only on extraction need |

M08 يعيد التعديل المفقود من الجدول المختصر: Scheduler يملك waiting/selection، Concurrency يملك permits، Admission ينسق القرار. queued/cancelled/expired request لا يبدأ ولا يحمل permit، ولا global coordination بلا حاجة نظامية فعلية.

---

## 25. الإضافات المعمارية الثمانية وخريطة التطور

| # | الإضافة | مكانها المعماري | الحالة |
|---:|---|---|---|
| A01 | Storage Contracts | contracts/providers حيث توجد state correctness boundary | local first، shared later |
| A02 | Communication Contracts | module integration contracts + future adapters | local active، network deferred |
| A03 | Contract Versioning | public/remote/event boundaries | strategy deferred until independent compatibility boundary |
| A04 | Distributed Context | serializable contract قرب communication boundary | illustrative only |
| A05 | Domain Event Contracts | module-owned business event contracts | broker/outbox not mandatory |
| A06 | Instance Identity | bootstrap operational metadata | available when profile requires it |
| A07 | Failure & Consistency Policies | policies at owner boundary | relevant local rules now، distributed activation later |
| A08 | Distributed Readiness Tests | test architecture | multi-instance tests when features introduced |

### 25.1 Distributed Context — نموذج ومثال Server A/B

```ts
interface DistributedContext {
  correlationId: string;
  traceId: string;
  parentSpanId?: string;
  caller: { serviceId: string; instanceId?: string };
  identity?: { userId?: string; tenantId?: string };
  execution?: { deadline?: number; idempotencyKey?: string };
}

interface InstanceIdentity {
  applicationId: string;
  serviceId: string;
  instanceId: string;
  environment: string;
  version: string;
}
```

التعريفان illustrative وغير نهائيين. Instance Identity ينتج في Bootstrap ويخدم Registry/Logging/Tracing/Health/Performance/Lifecycle، لكنه ليس authentication credential.

```text
Server A — Accounting
Runtime A: REQ-001, user 50, customer 100, invoice amount 5000,
           local permit, callback, timers
  → only { customers.get, customerId:100, verified caller/needed user context,
           trace/correlation, remaining deadline }
Server B — Customers
  → creates independent Runtime B
  → returns only requested customer result
```

لا يرسل Server A invoice amount أو full invoice، Runtime A، permit، callback، Express connection، AbortController، أو timers. البيانات عند مالكها ولا تشارك إلا لما تحتاجه العملية المستقبلة فعلًا.

### 25.2 ست مراحل للتطور

1. **Distributed-Ready Modular Monolith:** instance واحدة، PostgreSQL، local modules وقواعد readiness.
2. **Horizontally Scaled Modular Monolith:** instances متعددة خلف Load Balancer مع shared state الضرورية فقط.
3. **Distributed Infrastructure:** coordination/messaging/background jobs/observability عندما تثبت الحاجة.
4. **Hybrid Architecture:** بعض modules local وأخرى independently deployed.
5. **Full Distributed Architecture:** services مستقلة، service-owned data، independent deployment/scaling.
6. **Advanced Distributed Deployment:** high availability، traffic management، multi-region عند التبرير.

هذه خريطة تطور وليست releases إلزامية ولا تفويضًا لتفعيل Redis/Kafka/RabbitMQ/Kubernetes الآن.

---

## 26. التحقق النهائي من الاستكمال

- [x] استعيدت شجرة Backend وModule وAPI Engine الكاملة.
- [x] حُفظت 39 functional components و9 contracts وأسماؤها ومساراتها.
- [x] استعيدت Gateway/Factory/Bootstrap/Lifecycle/Orchestrators/Completion examples وعلاقاتها.
- [x] استعيد Runtime، Runtime Store، Registry، Execution Context وDistributed Context boundaries.
- [x] استعيد Express adapter وrequest/response mappers وcallback/closure explanation.
- [x] استعيدت مصفوفة الـ39 component dependency/runtime roles ومصفوفة state ownership.
- [x] صُحح مسار الموديول: Operations تنسق Business وData Gateway وIntegration، وليس Business → Repository.
- [x] استعيدت inter-module imports/exports/contracts ومثال Accounting/Customers. وأضيفت تعريفات dependsOn، الفحص المركزي، snapshots الموديولات، guard للـDispatcher والـOperations، ومزامنة الإتاحة مع الفرونت؛ العدد 39 والعقود التسعة دون إضافة مكونات جديدة.
- [x] أُعيد M08 Admission Controller، فأصبحت M01–M16 حاضرة.
- [x] أُعيدت A01–A08 ومراحل التطور الستة.
- [x] حُفظت الحدود: Business بلا I/O، Runtime محلي، Raw SQL/PostgreSQL، distributed infrastructure مؤجلة.

### 26.1 مصفوفة تتبّع المصادر

| ID | المصدر الأصلي | قسم المصدر | التفصيل التقني | قسم الوثيقة الحالي | حالة التحقق |
|---|---|---|---|---|---|
| SC-01 | Backend Structure Engineering Report | Directory Structure / Dependency Rules | Core/Infrastructure/Modules/Shared واتجاه imports | 3–5 | Preserved / Updated (module dependencies) |
| SC-02 | Backend Structure Engineering Report | Module API / Operations / Business | استقلال Business وmodule data ownership وRaw SQL | 5، 17، 23 | Preserved / Updated (Integration) |
| SC-03 | Backend API Engine Engineering Report | Core / Factory / Bootstrap / Lifecycle | Gateway وDI وstartup/shutdown boundaries | 7، 16، 20 | Preserved / Restored |
| SC-04 | Backend API Engine Engineering Report | Runtime / Registry | Runtime المحلي وStore وRegistry وCompletion | 7، 16، 21 | Preserved / Restored |
| SC-05 | Backend API Engine Engineering Report | Interfaces & Contracts | العقود التسعة ونماذجها illustrative | 7، 16، 21 | Preserved / Restored |
| SC-06 | Backend API Engine Engineering Report | Inbound / Outbound / Shared | 14 + 11 + 14 مكوّنًا ومسؤولياتها | 7، 16، 22 | Preserved |
| SC-07 | Backend API Engine Engineering Report | HTTP Adapter / Public API | Express mapper/callback/`index.ts` | 16، 20، 21 | Preserved / Restored |
| SC-08 | ملحق استكمال التقرير | Runtime / contracts / module path | الأمثلة التفصيلية والـcallback والمصفوفات | 16، 20–23 | Restored |
| SC-09 | Distributed-Ready Architecture | M01–M16 | readiness proposals، ومنها Admission Controller | 10، 18، 24 | Preserved / Corrected |
| SC-10 | Distributed-Ready Architecture | A01–A08 / stages | context/identity/events/policies/tests ومراحل التطور | 18، 25 | Previously Proposed |
| SC-11 | Final Documentation Patch | consistency requirements | policy في route و`resultReceivedAt` وترتيب response | 16، 20، 21، 26 | Corrected |
| SC-12 | المصادر المتاحة | production provider/algorithm values | numeric limits وimplementations النهائية | 14، 19، 26 | Previously Unresolved |

المصادر SC-01 إلى SC-11 كانت متاحة وتمت مراجعتها. لم تتوفر وثيقة مستقلة تثبت production implementation نهائيًا للبنود SC-12؛ لذلك لا توصف بأنها تفاصيل مفقودة أو قرارات معتمدة.

**مواد غير متاحة للاستعادة كقرار معتمد:** لا توجد في المصادر المتاحة production signatures نهائية أو numeric capacity/timeout/shutdown values أو database/module-manager/distributed-provider implementations نهائية. بقيت هذه صراحةً unresolved، ولم يُضف لها حل مخترع.
