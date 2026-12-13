# Smart CV Generator · مولّد السيرة الذاتية الذكي

مولّد سيرة ذاتية يطرح الأسئلة واحداً تلو الآخر، ويعرض معاينة مباشرة لصفحة A4، ثم يقترح ستة تصاميم بلون المستخدم المفضل وصورته، ويصدّر السيرة بصيغة PDF.

A guided CV builder: one question at a time, a live A4 preview, six designs built on the user's favourite colour and photo, and PDF export.

![Design 1](screenshots/design-1.png)

## المزايا · Features

- أسئلة متتالية: الصورة، الاسم الثلاثي، المسمى الوظيفي، العمر وشهر الميلاد، الهاتف، البريد، مكان السكن، نبذة لا تقل عن 25 كلمة، التعليم، الخبرات، المهارات، اللغات، اللون المفضل.
- تحقق من المدخلات: الاسم ثلاثي، البريد ورقم الهاتف صحيحان، والنبذة 25 كلمة على الأقل مع عدّاد للكلمات.
- ثلاث لغات: العربية والإنجليزية والفرنسية. تغيير اللغة يغيّر الواجهة وعناوين السيرة، ويقلب اتجاه التصاميم (من اليمين لليسار أو العكس).
- ستة تصاميم: تقني، دافئ، دوائر، أنيق، كحلي، كلاسيكي. كلها تأخذ ألوانها من اللون المختار.
- تصدير PDF بحجم A4، وحفظ الإجابات تلقائياً في المتصفح.

## التشغيل · Run

The app is a single static file with no build step.

- Locally: open `index.html` in a browser.
- GitHub Pages: push this folder to a repository, then in **Settings → Pages** choose the `main` branch and the root folder. The site will be served at `https://<user>.github.io/<repo>/`.

## ملاحظات · Notes

- Everything runs in the browser; answers are kept in `localStorage` on the user's device.
- PDF export uses html2canvas 1.4.1 and jsPDF 2.5.1, loaded from cdnjs the first time the user exports. Fonts come from Google Fonts.
- Translating answers the user already typed when switching language uses Claude, so it works only when the page runs as a Claude artifact. On GitHub Pages only the interface language and layout direction change.

## Screenshots

| | | |
|---|---|---|
| ![](screenshots/design-1.png) | ![](screenshots/design-2.png) | ![](screenshots/design-3.png) |
| ![](screenshots/design-4.png) | ![](screenshots/design-5.png) | ![](screenshots/design-6.png) |

## License

MIT
