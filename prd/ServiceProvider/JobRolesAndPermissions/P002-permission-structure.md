# P002 — Service Provider: Permission Structure and Catalog

**Status:** Ready for review

## Rules

1. Permissions have two levels: **main permissions** and **sub-permissions**.
2. A **main permission** stands for a page of the service provider account. A user can open the page if their roles include at least one of its sub-permissions (see [P003](P003-select-main-permission.md)).
3. **Each main permission has its own list of sub-permissions.** They are not the same for every screen.
4. A sub-permission is one of three kinds:
   - **View**: see the screen's data
   - **Section**: a part of the screen that can be shown or hidden
   - **Action**: something the user can do on that screen
5. Two main permissions have **no View**. Their sections decide what the user sees:
   - **Dashboard**: one sub-permission per widget
   - **Reports**: one sub-permission per report. Each one allows **both viewing and downloading** that report.
6. **Wallet** has a View, and one section per tab. It follows the View rule like any other page, plus its own Download rule (see [P004](P004-view-permission-dependency.md)).
7. The menu item **Tax invoices** (الفواتير الضريبية) is the screen controlled by the **Invoices** (الفواتير) main permission.
8. Every main and sub-permission has a label in **English, Arabic and Urdu**.
9. The catalog below is **complete for now**: 11 main permissions and 52 sub-permissions. Each **View** is named after its page (e.g. "Workers view" / "الاطلاع على العمال"), so the 9 Views can be told apart in a job role (user, 2026-12-14). New screens will get their own PRD.

### Permission Catalog

Kind: **V** = View, **S** = Section, **A** = Action. "Select all" (تحديد الكل) in the form is not a permission; see [P003](P003-select-main-permission.md) rule 7.

#### 1. Dashboard · لوحة التحكم · ڈیش بورڈ

| Sub-permission | Kind | Arabic | Urdu |
|---|---|---|---|
| General indicators | S | المؤشرات العامة | عمومی اشاریے |
| Fuel distribution | S | توزيع الوقود | ایندھن کی تقسیم |
| Station status | S | حالة المحطات | اسٹیشنز کی حالت |
| Fuel sales | S | مبيعات الوقود | ایندھن کی فروخت |
| Fuel sales by city | S | مبيعات الوقود حسب المدن | شہر کے لحاظ سے ایندھن کی فروخت |
| Sales | S | مبيعات | فروخت |
| Most-consuming stations | S | المحطات الأكثر استهلاكاً | سب سے زیادہ کھپت والے اسٹیشنز |
| Latest operations | S | أحدث العمليات | تازہ ترین آپریشنز |

#### 2. Wallet · المحفظة · والیٹ

| Sub-permission | Kind | Arabic | Urdu |
|---|---|---|---|
| Sales (tab) | S | مبيعات | فروخت |
| Financial operations log (tab) | S | سجل العمليات المالية | مالی آپریشنز کا ریکارڈ |
| Transfer request settlements (tab) | S | تسويات (طلبات التحويل) | تصفیے (منتقلی کی درخواستیں) |
| Wallet view | V | الاطلاع على المحفظة | والیٹ دیکھیں |
| Download data | A | تنزيل البيانات | ڈیٹا ڈاؤن لوڈ کریں |

#### 3. Stations · المحطات · اسٹیشنز

| Sub-permission | Kind | Arabic | Urdu |
|---|---|---|---|
| Add station | A | إضافة محطة | اسٹیشن شامل کریں |
| Edit station | A | تعديل محطة | اسٹیشن میں ترمیم کریں |
| Archive station | A | أرشفة محطة | اسٹیشن آرکائیو کریں |
| Delete station | A | حذف محطة | اسٹیشن حذف کریں |
| Archive log | S | سجل الأرشفة | آرکائیو کا ریکارڈ |
| Pause temporarily | A | إيقاف مؤقت | عارضی طور پر روکیں |
| Stations view | V | الاطلاع على المحطات | اسٹیشنز دیکھیں |
| Download | A | تنزيل | ڈاؤن لوڈ کریں |

#### 4. Workers · العمال · کارکنان

| Sub-permission | Kind | Arabic | Urdu |
|---|---|---|---|
| Add worker | A | إضافة عامل | کارکن شامل کریں |
| Edit worker | A | تعديل عامل | کارکن میں ترمیم کریں |
| Activate worker | A | تفعيل عامل | کارکن کو فعال کریں |
| Deactivate worker | A | تعطيل | غیر فعال کریں |
| Delete worker | A | حذف | حذف کریں |
| Workers view | V | الاطلاع على العمال | کارکنان دیکھیں |
| Download | A | تنزيل | ڈاؤن لوڈ کریں |

#### 5. Delivery requests · طلبات التوصيل · ڈیلیوری کی درخواستیں

| Sub-permission | Kind | Arabic | Urdu |
|---|---|---|---|
| Accept / reject request | A | قبول طلب ورفضه | درخواست قبول یا مسترد کریں |
| Change request status | A | تعديل حالة الطلب | درخواست کی حالت تبدیل کریں |
| Delivery requests view | V | الاطلاع على طلبات التوصيل | ڈیلیوری کی درخواستیں دیکھیں |
| Download | A | تنزيل | ڈاؤن لوڈ کریں |

#### 6. Operations log · سجل العمليات · آپریشنز کا ریکارڈ

| Sub-permission | Kind | Arabic | Urdu |
|---|---|---|---|
| Operations log view | V | الاطلاع على سجل العمليات | آپریشنز کا ریکارڈ دیکھیں |
| Download | A | تنزيل | ڈاؤن لوڈ کریں |
| Report a problem (open a ticket) | A | الإبلاغ عن مشكلة (فتح تذكرة) | مسئلہ رپورٹ کریں (ٹکٹ کھولیں) |

#### 7. Invoices · الفواتير · انوائسز

| Sub-permission | Kind | Arabic | Urdu |
|---|---|---|---|
| Invoices view | V | الاطلاع على الفواتير | انوائسز دیکھیں |
| Download | A | تنزيل | ڈاؤن لوڈ کریں |
| Upload invoice | A | رفع فاتورة | انوائس اپ لوڈ کریں |

#### 8. Users · المستخدمون · صارفین

These cover user details only (name, phone, email, password). They **never** allow assigning or removing job roles; see [P006](P006-assign-job-roles-to-users.md).

| Sub-permission | Kind | Arabic | Urdu |
|---|---|---|---|
| Users view | V | الاطلاع على المستخدمين | صارفین دیکھیں |
| Add | A | إضافة | شامل کریں |
| Edit | A | تعديل | ترمیم کریں |
| Download | A | تنزيل | ڈاؤن لوڈ کریں |
| Delete | A | حذف | حذف کریں |

There is no Activate / Deactivate permission: only the main account changes a user's status ([P006](P006-assign-job-roles-to-users.md) rules 31–32; user, 2026-12-14).

#### 9. Shop · المتجر · اسٹور

| Sub-permission | Kind | Arabic | Urdu |
|---|---|---|---|
| Buy products | A | شراء منتجات | مصنوعات خریدیں |
| Shop view | V | الاطلاع على المتجر | اسٹور دیکھیں |

#### 10. Customer support · الدعم الفني · کسٹمر سپورٹ

| Sub-permission | Kind | Arabic | Urdu |
|---|---|---|---|
| Create ticket | A | إنشاء تذكرة | ٹکٹ بنائیں |
| Edit | A | تعديل | ترمیم کریں |
| Customer support view | V | الاطلاع على الدعم الفني | کسٹمر سپورٹ دیکھیں |

#### 11. Reports · التقارير · رپورٹس

Each report allows both viewing and downloading that report.

| Sub-permission | Kind | Arabic | Urdu |
|---|---|---|---|
| Financial report | S | التقرير المالي | مالیاتی رپورٹ |
| Sales report | S | تقرير المبيعات | فروخت کی رپورٹ |
| Workers performance report | S | تقرير أداء العمال | کارکنان کی کارکردگی کی رپورٹ |
| Stations performance report | S | تقرير أداء المحطات | اسٹیشنز کی کارکردگی کی رپورٹ |

> **Changed on 2026-12-08** (user's permission list): Wallet now has **View** (الاطلاع), and the Dashboard widget **Least-consuming stations** (المحطات الأقل استهلاكاً) was removed. Reports (#11) is **not yet in the Figma**, so the design needs to add it.

## Acceptance Criteria

- **Given** the main account is creating or editing a job role, **when** the permissions are shown, **then** all 11 main permissions appear, each with exactly the sub-permissions in the catalog above.
- **Given** any main or sub-permission, **when** the form is shown in English, Arabic or Urdu, **then** its label in that language is shown.
- **Given** the Dashboard and Reports main permissions, **when** their sub-permissions are shown, **then** there is no View option.
- **Given** a role with only **Sales report** under Reports, **when** a user with that role opens Reports, **then** they can see and download the Sales report and no other report.

## Open Questions

None. Urdu labels closed on 2026-12-08: translated from the user's Arabic list.
