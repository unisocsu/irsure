# IRSure – שלט רחוק אוניברסלי למזגנים (IR)

אפליקציית Android (חבילה `kernel.unisocsu.irsure`, שם תצוגה "AC Universal Remote") שהופכת מכשיר עם משדר אינפרה-אדום לשלט רחוק אוניברסלי למזגנים.

## מה האפליקציה עושה

- **מסד נתוני קודי AC** – טוענת מאגר קודי `codesets` מתוך `app/src/main/assets/ac_codesets.zip` אל מסד נתונים מקומי (SQLite דרך `DbHelper`, ייבוא ב-`DataImporter`). מסך האתחול (`SetupActivity`) מציג את ההתקדמות ("Loaded X AC models, Y codes").
- **בחירת מכשיר** (`DevicePickerActivity`) – חיפוש לפי מותג או דגם מתוך רשימת הדגמים שיובאו.
- **שלט** (`RemoteActivity`) – שליחת אותות IR באמצעות `ConsumerIrManager`:
  - הדלקה/כיבוי
  - העלאת/הורדת טמפרטורה (16–30°C)
  - מעבר בין מצבים: AUTO, COOL, HEAT, DRY, FAN
  - מהירות מאוורר: AUTO, LOW, MED, HIGH
  - נדנוד (Swing) והצגת מצב נוכחי
- **סריקה** (`ScanActivity`) – זיהוי קודי IR מתאימים מתוך `res/xml/ir_codes.xml` (`IrLoader`).
- **תזמון פעולות** (`ScheduleListActivity`, `ScheduleEditorActivity`, `ScheduledActionReceiver`) – תזמון שליחת מצב נוכחי / הדלקה / כיבוי לאחר פרק זמן (דקות או שעות) בעזרת `AlarmManager`.

## הרשאות

- `TRANSMIT_IR`
- `android.hardware.consumerir` (נדרש — המכשיר חייב לכלול משדר IR)

## בנייה

- `minSdk 19`, `compileSdk / targetSdk 34`, Java 8, AndroidX + Material.
- ה-workflow `.github/workflows/build.yml` (**Android CI (IR Sure Scanner)**) מריץ `./gradlew :app:assembleDebug` ומעלה את ה-APK כ-Artifact בשם `IRSureScanner-Debug`.
- קיים גם APK מוכן בשם `app-debug.apk` בריפו.
