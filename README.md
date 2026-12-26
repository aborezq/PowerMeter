# PowerMeter

[English below](#english)

عدّاد كهرباء للكمبيوتر: يقيس ما يسحبه الجهاز الآن بالواط، ويحسب تكلفته في اليوم والأسبوع والشهر.

تطوير **م. محمد عوض** · [LinkedIn](https://www.linkedin.com/in/mohammed-r-awad-11a697411/)

### [⬇️ تحميل ملف التثبيت](https://github.com/aborezq/PowerMeter/releases/latest/download/PowerMeter-Setup.msi)

لأي كمبيوتر محمول أو مكتبي يعمل بويندوز 10 أو 11. صيغة `.msi` هي صيغة التثبيت المعتادة في ويندوز، ولا علاقة لها بأجهزة MSI.

دون تثبيت: [PowerMeter.zip](https://github.com/aborezq/PowerMeter/releases/latest/download/PowerMeter.zip). يُفك ضغطه ويعمل مباشرة.

![الأشكال الخمسة](images/looks-ar.png)

## التثبيت

1. تحميل `PowerMeter-Setup.msi` من الرابط أعلاه، أو من [صفحة الإصدارات](https://github.com/aborezq/PowerMeter/releases/latest).
2. النقر عليه نقرًا مزدوجًا. لا يحتاج إلى صلاحيات المسؤول ولا إلى الإنترنت.
3. قد يُظهر ويندوز رسالة "Windows protected your PC"، لأن الملف جديد وغير موقّع بشهادة مدفوعة. والحل: **More info** ثم **Run anyway**.
4. يفتح البرنامج تلقائيًا، ويبدأ بخطوات التشغيل الأول: الشكل، وفحص الجهاز، وسعر الكيلوواط ساعة.

**يعمل على:** ويندوز 10 (التحديث 1607 وما بعده) وويندوز 11، على الكمبيوتر المحمول أو المكتبي.

## الميزات

- السحب الآن بالواط، وتكلفة اليوم وآخر 7 أيام والشهر، والمتوقع لآخر الشهر.
- عدّاد وقت لكل جلسة: المدة التي عمل فيها الجهاز منذ تشغيله، أو منذ استيقاظه من سكون أطول من 5 دقائق، وتكلفتها. ومجموع الوقت والجلسات في تقرير الشهر.
- ساعات الاستخدام: صفحة فيها عمود لكل يوم من آخر 7 أيام أو آخر 30 يومًا، يبيّن مدة عمل الكمبيوتر فيه أثناء تشغيل البرنامج دون وقت السكون، وتحت الأعمدة المعدل اليومي والمجموع.
- استهلاك المعالج وبطاقة الرسومات، وحرارتهما.
- أكثر البرامج استهلاكًا: البرنامج الذي يسحب أكثر من غيره الآن، وصفحة لكل البرامج: الآن بالواط، واليوم والشهر بوقت التشغيل والتكلفة.
- تصدير البرامج إلى Excel: لوحة فيها الأرقام وثلاثة رسوم بيانية، وجداول قابلة للتصفية، لليوم أو لأي شهر.
- تنبيه عند صدور نسخة جديدة.
- 5 أشكال: السيارة، والألوان، والبلاطات، وعدّاد المنزل، والفاتورة. ووضع داكن أو فاتح أو حسب النظام، والعربية أو الإنجليزية، و12 عملة.
- شريط صغير يبقى فوق كل النوافذ.
- ملخص لكل يوم ساعة بساعة، وتقرير PDF لكل شهر.
- تنبيه عندما تبلغ تكلفة اليوم أو الحرارة حدًّا معيّنًا.
- تذكير بإراحة العينين بعد مدة من الاستخدام المتواصل تُختار في الإعدادات، من 5 إلى 240 دقيقة: يدعو إلى النظر إلى شيء بعيد مدة 20 ثانية، والقيام والحركة قليلًا. وهو متوقف حتى يُفعَّل.
- معايرة دقيقة: على البطارية للكمبيوتر المحمول، وبمقياس واط على المقبس لأي جهاز.

![الشريط الصغير](images/strip.png)

![ساعات الاستخدام وتذكير إراحة العينين](images/hours-ar.png)

## لماذا يستمر العدّاد عند فصل الشاحن؟

لأن كهرباء البطارية ليست مجانية: دُفع ثمنها من المقبس عند الشحن. ويحسبها البرنامج عند استهلاكها لا عند الشحن، كي لا تُحسب مرتين. وبذلك تُحسب حتى لو شُحن الكمبيوتر المحمول وهو مطفأ.

ويستهلك الكمبيوتر المحمول قليلًا في وضع السكون أيضًا، ويحسبه البرنامج عند الاستيقاظ: على البطارية من البطارية نفسها، وعلى الشاحن تقديرًا مما استهلكه في وضع السكون على البطارية. ويظهر في صفحة البرامج في سطر "منها في وضع السكون".

## دقة الأرقام

يُقاس المعالج وبطاقة الرسومات من الجهاز نفسه، إن كان يُبلغ عن استهلاكهما. أما بقية القطع فتبدأ تقديرًا، وتزداد دقة:

- **في الكمبيوتر المحمول:** من البطارية، كلما عمل عليها دقيقتين ونصفًا أو أكثر.
- **في الكمبيوتر المكتبي:** تُحسب الشاشة الخارجية بواط طرازها إن كان معروفًا، من بيانات ENERGY STAR العامة المضمّنة في البرنامج، وإلا بالمعتاد لحجمها. ويتبع الرقم سطوعها إن كانت الشاشة تُبلغ عنه. أما خسارة مزوّد الطاقة فتتبع الحمل، بعد إدخال قدرته وشهادة 80 PLUS في صفحة القطع.
- **في أي جهاز:** بمقياس واط على المقبس.

هدر الشاحن أو مزوّد الطاقة تقدير، ما لم يُقَس بمقياس واط على المقبس. ويبيّن البرنامج أي الأرقام مقاس وأيها تقدير، وفي شكل الفاتورة تُطبع كلمة "تقدير" في سطر المعالج وبطاقة الرسومات وبقية القطع حين تكون تقديرًا.

رقم كل برنامج تقدير: نصيبه من عمل المعالج وبطاقة الرسومات.

## الخصوصية

يبقى كل شيء على الجهاز، والسجل في المجلد `%LOCALAPPDATA%\PowerMeter`. ولا يتصل البرنامج بالإنترنت إلا مرة في اليوم ليعرف إن صدرت نسخة جديدة، ويُنزّل معها ملفًا صغيرًا يعدّ GitHub مرات تنزيله، فيُعرف به عدد النسخ المستخدمة. ولا يُرسل شيئًا من السجل، ولا رقمًا خاصًا بالجهاز. ويمكن إيقاف ذلك من الإعدادات. ولتذكير إراحة العينين لا يسأل البرنامج ويندوز إلا عن الوقت الذي مضى منذ آخر لمسة للفأرة أو لوحة المفاتيح، فلا يعرف ما يُكتب، ولا يسجّل ذلك.

## التحديث والإزالة

- **التحديث:** تُثبَّت النسخة الجديدة فوق القديمة، ويبقى السجل.
- **الإزالة:** من "التطبيقات المثبتة" (Installed apps) في إعدادات ويندوز. ويبقى السجل إلى أن يُحذف يدويًا.

## ملاحظات

- البرنامج جديد، ولم يُجرَّب بعد على أجهزة كثيرة. ويُرحَّب بأي مشكلة أو فكرة في [Issues](https://github.com/aborezq/PowerMeter/issues)، أو على LinkedIn.
- قد تسأل برامج الحماية عنه في المرة الأولى، لأنه جديد وغير موقّع.

مجاني للاستخدام. © 2026 محمد عوض.

---

<a id="english"></a>

# PowerMeter

An electricity meter for your PC. It measures how many watts the machine is drawing right now, and works out what that costs per day, week and month.

Developed by **Mohammed Awad** · [LinkedIn](https://www.linkedin.com/in/mohammed-r-awad-11a697411/)

### [⬇️ Download the installer](https://github.com/aborezq/PowerMeter/releases/latest/download/PowerMeter-Setup.msi)

For any laptop or desktop with Windows 10 or 11. `.msi` is Windows' ordinary installer format and has nothing to do with MSI computers.

Without installing: [PowerMeter.zip](https://github.com/aborezq/PowerMeter/releases/latest/download/PowerMeter.zip). Unzip and run.

![The five looks](images/looks-en.png)

## Installing

1. Download `PowerMeter-Setup.msi` from the link above, or from the [releases page](https://github.com/aborezq/PowerMeter/releases/latest).
2. Double-click it. It needs no administrator rights and no internet.
3. Windows may show "Windows protected your PC", because the file is new and not signed with a paid certificate. Choose **More info**, then **Run anyway**.
4. The program opens by itself and walks you through the first run: the look, a check of the machine, and your price per kWh.

**Runs on:** Windows 10 (version 1607 or later) and Windows 11, laptop or desktop.

## What it does

- The draw right now in watts, the cost today, over the last 7 days and this month, and what the month is heading for.
- A time counter for each session: how long the machine has been on since it started, or woke from a sleep of more than five minutes, and what that has cost. The month's report adds up the time and the sessions.
- Hours of use: a page with a column for each of the last 7 or 30 days, showing how long the computer was on with the program running, time asleep left out, and the daily average and total under them.
- What the processor and graphics card draw, and how hot they are.
- The programs that draw most: the top one right now, and a page with every program: now in watts, and today and this month with the time each ran and its cost.
- Export the programs to Excel: a dashboard with the main figures and three charts, and tables with filters, for today or any month.
- A notice when a new version is out.
- Five looks: car dial, colour, tiles, meter and receipt; dark, light or system theme; Arabic or English; 12 currencies.
- A small strip that stays on top of other windows.
- A summary of each day, hour by hour, and a PDF report for any month.
- An alert when today's cost or the temperature reaches a limit.
- A reminder to rest your eyes after a stretch of nonstop use you choose in Settings, 5 to 240 minutes: look at something far away for 20 seconds, and get up and move a little. It is off until you switch it on.
- Precise calibration: on battery for laptops, and with a plug-in power meter for any computer.

![Hours of use and the eye-rest reminder](images/hours-en.png)

## Why does the meter go on when the charger comes out?

Because the battery's power is not free: it was paid for at the wall while charging. The program counts it as it is used, not while charging, so nothing is counted twice. That way it is counted even if the laptop was charged while switched off.

A laptop draws a little while asleep too, and the program counts it when the laptop wakes: on battery from the battery itself, and on the charger as an estimate from what it drew asleep on battery. It shows on the Programs page as Of which asleep.

## How accurate it is

The processor and graphics card are measured by the machine itself, when it reports them. The other parts start as estimates and become more exact:

- **On a laptop:** from the battery, whenever it runs on battery for two and a half minutes or more.
- **On a desktop:** a separate screen goes by its model's watts where known, from ENERGY STAR's public data built into the program, and otherwise by the usual for its size. It follows the screen's brightness when the screen reports it. The power supply's loss follows the load once its watts and 80 PLUS badge are entered on the parts page.
- **On any computer:** with a plug-in power meter.

The charger's or power supply's loss is an estimate unless it was measured with a plug-in power meter. The program shows which figures are measured and which are estimates; in the Receipt look, "estimate" is printed on the processor's, graphics card's and other parts' lines when they are estimates.

Each program's figure is an estimate: its share of the processor's and graphics card's work.

## Privacy

Everything stays on your computer, and the record is kept in `%LOCALAPPDATA%\PowerMeter`. The program goes online only once a day, to see whether a new version is out, and at the same time downloads a tiny file whose downloads GitHub counts, which shows how many copies are in use. It sends nothing from the record, and no number of the computer's own. This can be switched off in Settings. For the eye-rest reminder it asks Windows only how long it has been since the mouse or keyboard was last touched, so it never knows what is typed, and it records none of it.

## Updating and removing

- **Updating:** install the new version over the old one. The record stays.
- **Removing:** from Installed apps in Windows Settings. The record stays until you delete it.

## Notes

- The program is new and has not been tried on many machines yet. Problems and ideas are welcome in [Issues](https://github.com/aborezq/PowerMeter/issues), or on LinkedIn.
- Security software may ask about it the first time, because it is new and unsigned.

Free to use. © 2026 Mohammed Awad.
