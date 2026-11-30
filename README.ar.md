<div align="center">

<img src="assets/oh-my-hermes-wordmark.png?v=spectrum" alt="Oh-My-Hermes" width="70%">

<img src="assets/omh-logo.png" alt="شعار Oh-My-Hermes" width="200">

[English](README.md) | [العربية](README.ar.md) | [简体中文](README.zh.md) | [日本語](README.ja.md) | [Русский](README.ru.md) | [한국어](README.ko.md) | [Español](README.es.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Português (Brasil)](README.pt-BR.md) | [Italiano](README.it.md)

<div dir="rtl">

**oh-my-hermes** إضافة إلى [Hermes Agent](https://github.com/NousResearch/hermes-agent) لتنظيم المهام وتوزيعها على وكلاء متخصصين. تستمر في مخاطبة Hermes، ويتولى OMH اختيار المهارة والنموذج لكل مسار وتشغيل المهام المستقلة بالتوازي.

</div>
</div>

<h2 dir="rtl" align="right">التثبيت والإعداد</h2>

<p dir="rtl" align="right">ثبّت Hermes Agent، ثم ثبّت حزمة OMH باستخدام الأمر المناسب لنظامك. بعد تثبيت إصدار يتضمن التعريب، مرّر خيار اللغة إلى أمر الإعداد.</p>

**macOS / Linux**

```sh
curl -fsSL https://omher.app/install | sh
omh setup --language ar
omh doctor --language ar
```

**Windows PowerShell**

```powershell
irm https://omher.app/install.ps1 | iex
omh setup --language ar
omh doctor --language ar
```

<p dir="rtl" align="right">يدعم إصدار OMH الذي يتضمن التعريب أيضًا متغير البيئة <code>OMH_LANG</code>. استخدمه لاختيار العربية لأوامر الإعداد والتحديث والتشخيص التي تشغّلها في الجلسة نفسها.</p>

```sh
export OMH_LANG=ar
omh update
```

```powershell
$env:OMH_LANG = 'ar'
omh update
```

<p dir="rtl" align="right">إذا أردت تجربة الإعداد دون تطبيقه، استخدم <code>omh setup --dry-run --no-interactive --language ar</code>. يغطّي التعريب رسائل OMH الموجودة في قاموس سطر الأوامر وعناوين مثبّت macOS وLinux. يمرّر مثبّت Windows اختيار اللغة إلى الإعداد عند تشغيله. لواجهات Hermes Agent وتطبيق omher المكتبي إعدادات لغة مستقلة.</p>

<p dir="rtl" align="right"><a href="docs/INSTALLATION.md">خيارات التثبيت والإعداد بالتفصيل</a></p>

<h2 dir="rtl" align="right">ماذا يضيف OMH؟</h2>

<ul dir="rtl" align="right">
<li><strong>نموذج لكل فئة من المهام.</strong> تصنّف المهام بفئات مثل <code>deep</code> و<code>quick</code>، ولكل فئة سلسلة نماذج قابلة للتعديل. إذا رفض المزوّد نموذجًا، ينتقل المسار إلى التالي في السلسلة.</li>
<li><strong>تنفيذ المهام بالتوازي.</strong> يقسّم <code>/dag-ulw</code> الهدف إلى مهام مترابطة ويشغّل المهام الجاهزة بالتوازي ضمن نطاقات كتابة منفصلة. تتحقق مهمة مستقلة من تحقق الهدف.</li>
<li><strong>مهارات متخصصة عند الحاجة.</strong> يختار OMH مهارات تناسب المهمة، مثل تطوير الواجهات ومراجعة الكود والتحقق من النتائج.</li>
<li><strong>ذاكرة بين الجلسات.</strong> يشرح OMH سبب حفظ كل معلومة أو تأجيلها أو رفضها، ويسترجع المعلومات التي تخصّ المهمة ضمن ميزانية السياق.</li>
<li><strong>واجهة طرفية.</strong> شغّل <code>omh</code> لفتح الواجهة والتحدث إلى Hermes. يعرض <code>/dag-ulw</code> مخطط العمل وحالة كل مسار والنموذج المستخدم.</li>
<li><strong>حالة تستند إلى التحقق.</strong> يعرض OMH إن كان العمل مخطّطًا له، أو أُبلغ عن إنجازه، أو تم التحقق منه باختبار أو مراجعة أو فحص CI.</li>
</ul>

<h2 dir="rtl" align="right">الوثائق والمساهمة</h2>

<ul dir="rtl" align="right">
<li><a href="docs/INSTALLATION.md">التثبيت والتحديث واستكشاف الأعطال</a></li>
<li><a href="docs/WORKFLOWS.md">دليل سير العمل</a></li>
<li><a href="apps/omher/README.md">تطبيق omher المكتبي</a></li>
<li><a href="CONTRIBUTING.md">المساهمة في المشروع</a></li>
<li><a href="LICENSE">رخصة MIT</a></li>
</ul>
