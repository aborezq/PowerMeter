# PowerMeter

[English below](#english)

عدّاد كهربا لكمبيوترك: بيقيس كم واط بيسحب الجهاز هلأ، وبيحسب كم بيكلّف باليوم والأسبوع والشهر.

تطوير **م. محمد عوض** · [LinkedIn](https://www.linkedin.com/in/mohammed-r-awad-11a697411/)

### [⬇️ تحميل ملف التنصيب](https://github.com/aborezq/PowerMeter/releases/latest/download/PowerMeter-Setup.msi)

لأي لابتوب أو كمبيوتر بويندوز 10 أو 11. صيغة `.msi` هي صيغة التنصيب العادية بويندوز، ومش خاصة بأجهزة MSI.

بدون تنصيب: [PowerMeter.zip](https://github.com/aborezq/PowerMeter/releases/latest/download/PowerMeter.zip). بينفك وبيشتغل على طول.

![الأشكال الخمسة](images/looks-ar.png)

## التنصيب

1. تحميل `PowerMeter-Setup.msi` من الرابط فوق، أو من [صفحة الإصدارات](https://github.com/aborezq/PowerMeter/releases/latest).
2. دبل كليك عليه. ما بده صلاحيات أدمن ولا إنترنت.
3. ويندوز ممكن يطلّع "Windows protected your PC"، لأنه الملف جديد ومش موقّع بشهادة مدفوعة. الحل: **More info** وبعدها **Run anyway**.
4. البرنامج بيفتح لحاله، وبيمشي معك بخطوات أول تشغيل: الشكل، وفحص الجهاز، وسعر الكيلو.

**بيشتغل على:** ويندوز 10 (تحديث 1607 وفوق) وويندوز 11، لابتوب أو PC.

## شو فيه

- السحب هلأ بالواط، وتكلفة اليوم وآخر 7 أيام والشهر، والمتوقع لآخره.
- عدّاد وقت لكل جلسة: كم صارله الجهاز شغّال من لما اشتغل، أو صحي من نوم أطول من 5 دقايق، وكم كلّفت. ومجموع الوقت والجلسات بتقرير الشهر.
- صرف المعالج وكرت الشاشة وحرارتهم.
- أكتر البرامج صرفاً: البرنامج اللي ساحب أكتر شي هلأ، وصفحة فيها كل البرامج: هلأ بالواط، واليوم والشهر بوقت التشغيل والتكلفة.
- تصدير البرامج لـ Excel: لوحة فيها الأرقام وتلات رسوم، وجداول فيها فلاتر، لليوم أو لأي شهر.
- تنبيه لما تنزل نسخة جديدة.
- 5 أشكال: السيارة، والألوان، والبلاطات، وعدّاد البيت، والفاتورة. وداكن أو فاتح أو زي النظام، وعربي أو إنجليزي، و12 عملة.
- شريط صغير فوق كل البرامج.
- ملخص لكل يوم ساعة بساعة، وتقرير PDF لكل شهر.
- تنبيه لما تكلفة اليوم أو الحرارة توصل حد معيّن.
- معايرة دقيقة: على البطارية للابتوب، وبمقياس واط على الفيش لأي جهاز.

![الشريط الصغير](images/strip.png)

## ليش العدّاد بيكمل لما ينفصل الشاحن؟

لأنه كهربا البطارية مش ببلاش: حقها اندفع من الفيش وقت الشحن. البرنامج بيحسبها وقت ما تنصرف، ومش وقت الشحن، عشان ما تنحسب مرتين. وهيك بتنحسب حتى لو انشحن اللابتوب وهو مطفي.

واللابتوب وهو نايم كمان بيصرف شوي، والبرنامج بيحسبه لما يصحى: على البطارية من البطارية نفسها، وعلى الشاحن تقدير حسب اللي صرفه وهو نايم على البطارية. وبيطلع بصفحة البرامج بسطر "منهم وهو نايم".

## دقة الأرقام

المعالج وكرت الشاشة بينقاسوا من الجهاز نفسه، إذا الجهاز بيعطي قراءتهم. باقي القطع تقدير، وبتصير أدق:

- **باللابتوب:** من البطارية، كل ما اشتغل عليها دقيقتين ونص أو أكتر.
- **بالـ PC:** الشاشة الخارجية بواط موديلها إذا معروف، من بيانات ENERGY STAR العامة الموجودة جوّا البرنامج، وإلا بالعادي لحجمها. وبتتبع سطوعها إذا الشاشة بتعطيه. وخسارة الباور سبلاي حسب الحمل، إذا انكتبت قدرته وشهادة 80 PLUS بصفحة القطع.
- **بأي جهاز:** بمقياس واط على الفيش.

ضياع الشاحن أو الباور تقدير، إلا إذا انقاس بمقياس واط على الفيش. والبرنامج بيبيّن أي رقم مقاس وأي رقم تقدير، وبشكل الفاتورة كلمة "تقدير" مطبوعة بسطر المعالج وكرت الشاشة وباقي القطع لما يكونوا تقدير.

رقم كل برنامج تقدير: نصيبه من شغل المعالج وكرت الشاشة.

## الخصوصية

كل إشي بيضل على جهازك، والسجل بمجلد `%LOCALAPPDATA%\PowerMeter`. البرنامج ما بيتصل بالإنترنت إلا مرة باليوم ليشوف إذا في نسخة جديدة، وما بيبعت إشي من السجل. وهاد بينطفى من الإعدادات.

## التحديث والإزالة

- **التحديث:** النسخة الجديدة بتتنصّب فوق القديمة، والسجل بيضل.
- **الإزالة:** من Installed apps بإعدادات ويندوز. السجل بيضل لحد ما ينمسح باليد.

## ملاحظات

- البرنامج جديد ولسا ما انجرب على أجهزة كتير. أي مشكلة أو فكرة بتنحكى هون بـ [Issues](https://github.com/aborezq/PowerMeter/issues)، أو على LinkedIn.
- برامج الحماية ممكن تسأل عنه أول مرة، لأنه جديد ومش موقّع.

مجاني للاستعمال. © 2026 محمد عوض.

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
- What the processor and graphics card draw, and how hot they are.
- The programs that draw most: the top one right now, and a page with every program: now in watts, and today and this month with the time each ran and its cost.
- Export the programs to Excel: a dashboard with the main figures and three charts, and tables with filters, for today or any month.
- A notice when a new version is out.
- Five looks: car dial, colour, tiles, meter and receipt; dark, light or system theme; Arabic or English; 12 currencies.
- A small strip that stays on top of other windows.
- A summary of each day, hour by hour, and a PDF report for any month.
- An alert when today's cost or the temperature reaches a limit.
- Precise calibration: on battery for laptops, and with a plug-in power meter for any computer.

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

Everything stays on your computer, and the record is kept in `%LOCALAPPDATA%\PowerMeter`. The program goes online only once a day, to see whether a new version is out, and sends nothing from the record. This can be switched off in Settings.

## Updating and removing

- **Updating:** install the new version over the old one. The record stays.
- **Removing:** from Installed apps in Windows Settings. The record stays until you delete it.

## Notes

- The program is new and has not been tried on many machines yet. Problems and ideas are welcome in [Issues](https://github.com/aborezq/PowerMeter/issues), or on LinkedIn.
- Security software may ask about it the first time, because it is new and unsigned.

Free to use. © 2026 Mohammed Awad.
