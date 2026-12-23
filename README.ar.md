<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/ultrai-mark-dark.svg">
  <img src="./assets/ultrai-mark-light.svg" alt="" width="64">
</picture>

# ULTRAI

**تطبيق سطح مكتب واحد للعمل مع الذكاء الاصطناعي — محادثة وبرمجة وتصميم ووسائط،<br>عبر الاشتراكات التي لديك بالفعل.**

[تنزيل](https://github.com/UltraK18/ULTRAI/releases) · [المشكلات](https://github.com/UltraK18/ULTRAI/issues) · [اللغات](#languages)

[![Release](https://img.shields.io/github/v/release/UltraK18/ULTRAI?style=flat&label=release&color=821c20&labelColor=2b2b2b)](https://github.com/UltraK18/ULTRAI/releases/latest)
![Platforms](https://img.shields.io/badge/Windows%20%C2%B7%20Linux%20%C2%B7%20macOS%20%C2%B7%20Android-2b2b2b?style=flat)

</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.png">
    <img src="./assets/hero-light.png" alt="ULTRAI Studio: two canvases side by side with the chat" width="100%">
  </picture>
</p>

يجمع ULTRAI أربعة أنواع من العمل مع الذكاء الاصطناعي في نافذة واحدة: المحادثة، والبرمجة داخل مجلد مشروع حقيقي، وتصميم الصفحات والواجهات بجوار معاينة حية، وتوليد الصور والفيديو على لوحة. ويسجّل الدخول إلى الاشتراكات التي تدفع ثمنها بالفعل — Claude وChatGPT وGoogle AI وGitHub Copilot وGrok — أو يعمل بمفاتيح API.

يبقى التطبيق ومحادثاتك على حاسوبك. وتذهب الطلبات مباشرة إلى المزوّد الذي ربطته، ولا يوجد بينكما أي خادم تابع لـ ULTRAI.

## التنزيل

| النظام | الحزمة | |
| :--- | :--- | :--- |
| Windows 10 / 11 (x64) | `.msi` | يحدّث نفسه مباشرة |
| Linux (x64) | `.deb` · `.rpm` · `.AppImage` | ينبّهك التطبيق عند صدور نسخة جديدة |
| macOS (Apple silicon · Intel) | `.dmg` | غير موثّق من Apple — عند فتحه أول مرة، اسمح به من الخصوصية والأمن › فتح على أي حال |
| نظام Android 11 أو أحدث | `.apk` | لمتابعة العمل من هاتفك على ULTRAI في حاسوبك، اضغط زر الهاتف أسفل الشريط الجانبي وامسح رمز QR |

نزّله من **[الإصدارات](https://github.com/UltraK18/ULTRAI/releases)**. تصدر نسختا Windows وAndroid مع كل إصدار، أما نسختا Linux وmacOS فتأتيان مع الإصدارات الأكبر، لذا اختر أحدث إصدار يتضمن حزمة لنظامك.

## أربعة تبويبات

- **تبويب Chat** — محادثة مع أي نموذج متصل. لكل محادثة مجلد عمل خاص بها، فيستطيع المساعد أن يكتب ما يلزم ويشغّله دون أن يمسّ ملفاتك. وهنا تجد المشاريع والذاكرة والبحث المعمّق.
- **تبويب Code** — اعمل داخل مجلد مشروع حقيقي. يقرأ المساعد الملفات الفعلية ويعدّلها، وتُظهر خريطة للمشروع أين يعمل وما الذي تغيّر.
- **تبويب Design** — صفحات وواجهات تُبنى بجوار معاينة حية.
- **تبويب Studio** — صور وفيديو على لوحة لا نهائية. ولّد، وضَعْ، وعدّل باستخدام الطبقات، وافتح ما يصل إلى أربع لوحات جنبًا إلى جنب.

تتشارك التبويبات الإعدادات والنماذج والأدوات المتصلة. ولا يقطع التنقل بينها أبدًا عملًا جاريًا في تبويب آخر.

<!-- shots:modes -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/chat-dark.png">
    <img src="./assets/chat-light.png" alt="Chat" width="32%">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/code-dark.png">
    <img src="./assets/code-light.png" alt="Code" width="32%">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/design-dark.png">
    <img src="./assets/design-light.png" alt="Design" width="32%">
  </picture>
</p>
<!-- /shots:modes -->

## يعمل مع الاشتراكات التي لديك

| لديك | يتصل ULTRAI عبر |
| :--- | :--- |
| Claude Pro / Max | أداة Claude Code على حاسوبك |
| ChatGPT Plus / Pro | تسجيل الدخول إلى ChatGPT |
| حساب Google، مجاني أو مع خطة Google AI | أداة Antigravity CLI على حاسوبك |
| GitHub Copilot | تسجيل الدخول إلى GitHub |
| SuperGrok / X Premium+ | تسجيل الدخول إلى xAI |
| مفاتيح API | خدمات Anthropic وOpenAI وGoogle وغيرها، أو أي خادم متوافق مع OpenAI |

اربط أكثر من اشتراك واختر النموذج لكل رسالة. وإن لم يكن هناك أي اتصال بعد، يفتح ULTRAI نافذة تختار منها واحدًا، فيثبّت ما يلزم وينقلك إلى تسجيل الدخول.

## أكثر من نافذة محادثة

<!-- shots:phone -->
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/phone-dark.png">
    <img src="./assets/phone-light.png" alt="The same chat on a phone" width="210" align="right">
  </picture>
<!-- /shots:phone -->

- **مهام مجدولة** — قل «في التاسعة من كل يوم عمل» فتصبح مهمة فعلية مرتبطة بتلك المحادثة. وعندما يحين موعدها، تصل المهمة إلى المحادثة نفسها ويبدأ العمل.
- **الأهداف** — حدّد هدفًا، فيحكم تقييم مستقل على كل جولة. ولا يستطيع المساعد أن يعلن بنفسه أنه انتهى.
- **البحث المعمّق** — يضع خطة، ويبحث ويقرأ بالتوازي، ثم يكتب تقريرًا موثّقًا بالمصادر تحتفظ به في ملف.
- **ميزة ULTRA** — للعمل الذي يتشعّب داخل مشروع برمجي: مخطِّط، ووكلاء يعملون بالتوازي بالنماذج التي تحدّدها، ثم تحقّق، ثم دمج.
- **هاتفك** — يفتح تطبيق Android برنامج ULTRAI الذي على حاسوبك: المحادثات نفسها، متزامنة لحظيًا في المكانين، مع ميكروفون الهاتف وكاميرته وإشعاراته. أما على الهواتف الأخرى فاستخدم المتصفح. يجب أن يبقى حاسوبك قيد التشغيل، وخارج المنزل يحتاج الجهازان إلى شبكة خاصة مثل Tailscale. وإذا كان ULTRAI على عدة حواسيب، يحتفظ التطبيق بقائمة بها لتختار منها.
- **الصوت** — أملِ رسائلك بدل كتابتها، أو استمع إلى الإجابات، أو تحدّث مع المساعد كأنك في مكالمة. ويتطلب ذلك مفتاح API لخدمة Gemini.
- **تسليم العمل بين المحادثات** — يمكن لمحادثة أن تسلّم مهمة إلى محادثة أخرى في أي تبويب، كمشروع برمجي أو لوحة في Studio.
- **جرّب طريقًا آخر** — اطلب توليد الإجابة من جديد واحتفظ بالنسختين، أو أنشئ فرعًا من المحادثة عند أي إجابة؛ وتبقى المحادثة الأصلية كما هي.
- **أشر إلى ما تقصده** — حدّد جملة في إجابة واقتبسها في رسالتك التالية. وضع إشارة مرجعية على الرسائل التي ستعود إليها.
- **أطلع غيرك عليه** — احفظ محادثة أو لوحة في ملف واحد يُفتح في أي متصفح، أو في صورة. أنت تختار ما يدخل فيه، وتراه أولًا تمامًا كما سيراه الآخرون.
- **تطبيقاتك الأخرى** — اربط خدمات مثل Notion وAirtable وLinear وAtlassian بمجرد تسجيل الدخول.
- **متصفح Chrome الخاص بك** — عبر إضافة المتصفح يعمل المساعد في متصفح Chrome الذي تستخدمه فعلًا، داخل مجموعة علامات تبويب خاصة به.
- **ذاكرة يمكنك قراءتها** — الذاكرة ملفات markdown على قرصك. ويمكن قراءة كل سطر منها أو تعديله أو حذفه من الإعدادات، والإجابة التي غيّرت الذاكرة تذكر ذلك وتتيح لك التراجع عنه.

## عدّله كما تشاء

الوكلاء والمهارات وأقسام موجّه النظام كلها ملفات markdown عادية في مجلد ULTRAI `~/.ultrai`. عدّلها من الإعدادات أو في محرّرك الخاص، ويمكن استعادة المدمجة منها في أي وقت. ويمكن ربط خوادم MCP بمحادثة واحدة أو بمشروع واحد أو بكل شيء.

## الخصوصية

تُحفظ المحادثات والإعدادات على حاسوبك. لا يوجد حساب ULTRAI ولا خادم ULTRAI ولا جمع لبيانات الاستخدام. وتُزال من الصور التي ترفقها بيانات الموقع والكاميرا قبل أن يراها أي ذكاء اصطناعي.

## بُني باستخدام

يعتمد التطبيق على Tauri 2 وSolidJS، مع واجهة خلفية مكتوبة بلغة Rust ومجمّعة في ملف تنفيذي واحد.

<a name="languages"></a>

## اللغات

[English](./README.md) · [한국어](./README.ko.md) · [日本語](./README.ja.md) · [中文(简体)](./README.zh.md) · [中文(繁體)](./README.zht.md) · [Deutsch](./README.de.md) · [Español](./README.es.md) · [Français](./README.fr.md) · [Português (Brasil)](./README.br.md) · [Русский](./README.ru.md) · [Polski](./README.pl.md) · [Türkçe](./README.tr.md) · [العربية](./README.ar.md) · [ไทย](./README.th.md) · [Dansk](./README.da.md) · [Norsk](./README.no.md) · [Bosanski](./README.bs.md)

## الترخيص

تطبيق ULTRAI برنامج مجاني، يمكن استخدامه دون مقابل للأغراض الشخصية والتجارية. شيفرته المصدرية غير منشورة، وهذا المستودع مخصّص لتوزيع الإصدارات فقط.

بدأ ULTRAI بوصفه تفرّعًا من [opencode](https://github.com/sst/opencode)، ثم أُعيد بناؤه حتى تجاوزه بكثير، لكنه لا يزال يتضمن شيفرة من opencode مرخّصة بموجب رخصة MIT — Copyright (c) 2025 opencode. ونص رخصة MIT منقول كاملًا في إشعارات الترخيص المرفقة بالتطبيق.
