# F Lab

**F Lab is a free offline app for Windows.** Local AI chat, helper agents, documents and voice tools, picture generation and photo editing, video generation and editing, remote access and a PC check — all in one window, on your own computer, without the cloud.

- 🆓 **One free version.** Every feature is free.
- 🔒 **Works offline.** Models run on your PC and your data stays with you.
- 🌐 **Three interface languages:** Russian, Chechen (нохчийн), English.
- 💻 **For any computer:** with an NVIDIA, AMD or Intel graphics card, or without one. The “What can my PC handle” check honestly labels every feature: ✅ can handle / 🐢 slow / ⛔ cannot handle.

**⬇ Download:** [latest F Lab release](https://github.com/farid-nohchi/FARID-AI/releases/latest) (the `F_Lab_…_Setup.exe` file)

[Описание на русском языке ниже](#russian)

## Features

### 🏠 Interface
- **Home screen** with a “What do you want to do?” box: describe the task in your own words (or by voice) and F Lab opens the right tool. Section tiles, “Frequent tasks”, “Recent work”.
- **4 interface layouts**, light or dark theme (toggle in the header), **Simple mode** (essentials only) or **Full mode** (all features).
- **10 sections with sub-tabs**, a “where am I” path line and a Back button.
- **Function search with Ctrl+K** (or the “🔎 Find” button): type plain words such as “voice-over” or “compare contract”.
- **Setup wizard** on first launch: PC check, profession choice, one-click download of suitable models; **program tour** and a “What moved where” window.
- Sub-tabs you don't need for your profession can be hidden; search still finds them.

### 💬 Chat
- Conversation with a local model; all chats are saved. The model answers in the language you write in.
- **The model loads by itself:** when you send a message, the needed model loads into memory and the chat shows the loading progress. If no model is downloaded, the chat suggests which one to download; if loading fails, it offers a lighter model.
- **Files in chat** (📎, drag-and-drop or Ctrl+V): images, PDF, Word, Excel, TXT, CSV. Large documents are passed in parts relevant to your question.
- **Photos in chat:** a vision model describes photos, scans and drawings; if the model cannot see images, the text on the image is recognized. “Edit in Pictures” button.
- **🎞 Videos in chat** (mp4, mov, webm, mkv, avi): F Lab tells what happens in the video and what is said, with timestamps. Works offline.
- **Voice:** 🎤 ask by voice, 🔊 read an answer aloud, “Read answers aloud”; **🎙 “Conversation”** — live voice dialogue: you speak, the model answers by voice and listens again.
- **🎨 Picture and 🎬 Video right in chat** — “draw…”, “make a video…”.
- **🧮 Calculation mode** — exact computations in Python with code, result and charts.
- **Word, Excel and PDF files** created from chat (“Open / Folder” card).
- **“Use knowledge base”** — answers based on your documents, with sources.
- **“Search the web”** — optional.
- **Reasoning** — the model thinks before answering.
- **🧪 “Plan → Check”** — the model makes a plan, answers and double-checks itself.
- **🗜 “Compress chat” / “Memory capsule”** — a long conversation is condensed into a summary while recent messages stay as they are.
- **A choice when conversation memory is too small** — instead of a confusing message you get buttons right in the chat: “Increase conversation memory”, “Use a lighter model”, “Keep only the needed tools”. The best option is marked, and the task is retried automatically.
- **Private “Local only” mode** — no internet.
- Copy buttons for text and code blocks.
- Optional cloud models (the key is stored encrypted); for documents and files “Local only” is recommended.

### 🤖 Agents and assistants
- Agents carry out tasks on the computer: browse folders, create and edit files, run commands, draw pictures, search the knowledge base. **Any action that changes something runs only after you click “Allow”**; an agent works only in the folders you allow. Stop button.
- **11 built-in agents:** File assistant, Researcher (internet), Engineer: documents and calculations, Computer management, Programmer: .exe and .apk, Planner, Programmer, Reviewer and Tester, Calculation engineer, Security checker, Model trainer.
- Your own agents (name, instructions, tools, folders), agent import and export (.flab). Files and voice input work with agents too.
- **Each agent keeps its own chat** — switch between agents and come back, the conversation is still there. Agents understand videos too, and show clear messages instead of technical errors.
- **🧩 Skills** — short instructions for the model; a matching skill is attached automatically for your task. 7 built-in skills, your own skills, import and export in the open SKILL.md format.
- **🧠 Agent memory** — rules, preferences, successful solutions and corrected mistakes; a “🧠 Remember” button under answers.
- **🛡 Secret check for text** — offline detection of leaked keys and passwords, dangerous commands, hidden instructions and personal data; can mask them.
- **🎓 Training (dataset factory)** — collect examples from chats (“👍 To dataset”, “👎 Fix for training”) and export them for fine-tuning your own model (ShareGPT, Alpaca, DPO, “Ready to train” ZIP). The app itself does not train models.

### 🖥 Computer (Windows maintenance)
- List of installed programs; search, install, update and uninstall.
- Leftovers of uninstalled programs — found items go to **quarantine** and can be restored.
- Restore point, disk cleanup (shows freed space), startup apps and services.
- **🛡 Safety checker** — a manual check of your PC for suspicious programs without an antivirus. It changes nothing by itself: suspicious files go to quarantine only after you confirm, nothing is deleted.
- Every change requires confirmation; Windows system folders are protected. The same is available through the “Computer management” agent in plain words.

### 📄 Documents
- **Knowledge base:** add PDF, DOCX, TXT, MD files or a whole folder — chat and agents answer from them and show sources.
- **🔎 Smart document search:** ask in plain words; synonyms, clause numbers and table rows are taken into account, documents in force are ranked higher; a short answer with its source. Works even without downloaded models.
- **📚 Study a topic from the internet:** F Lab finds materials, reads the best pages and PDFs, adds them to the knowledge base and writes a summary. Topic export and import (.flab).
- **⚖ Version comparison:** two versions of a contract or document — what was added, removed or changed; risky edits (amounts, dates, deadlines, liability, negations) are highlighted. Report as DOCX, HTML or TXT.
- **🧮 Python calculations** in a separate environment, with charts.

### 🎤 Voice
- **Text to speech** with ready-made voices (fast even without a graphics card) or a **voice copy from a 10–30 second sample** (file or microphone; only your own voice or with the owner's consent). Voice library, WAV/MP3.
- **Transcription to minutes:** a meeting, lecture or call recording (audio or video) → text split by speakers → summary and action items with responsible persons. Saved as Word or TXT.
- **🔇 Noise removal** for recordings and voice samples (the original is not changed).
- **My audio** — all voice-overs and minutes in one place.
- Speech recognition for Russian, Chechen and other languages; the model is chosen by language and computer.

### 🖼 Pictures
- **Create:** a picture from a description — in one click, with “✨ Improve prompt”, formats and settings. The picture and video module can be installed with one button.
- **Edit photo:** a photo plus what to change in words; a brush can mark an area; before/after comparison. The original is not changed; the result is saved separately with an “AI-edited” mark. With the “This is me or I have the person's consent” checkbox on, appearance can be changed (beard, moustache, hair, glasses, makeup, retouching, age); explicit edits, undressing, violence and gore are always blocked.
- **Upscale:** ×2 / ×4 with added detail, several files at once; “Photo” and “Drawings and anime” modes. A choice of method: “With AI” or “Simple (no AI, fast)”; if the AI is not downloaded yet, a download card appears, and under the result you see which method was used.
- **Gallery** of all created pictures.

### 🎬 Video
- **Create:** short clips from a description or from a picture, landscape / portrait / square, 2–5 s long.
- **✂️ Montage:** speech is turned into text; pauses, filler words and retakes are removed automatically; **edit by text** (strike out words and the matching video pieces are cut); best-moment detection and **9:16 reels** with face tracking; **subtitles** (simple, karaoke, big words) with subtitle translation; noise reduction, loudness leveling, music; **re-voicing** (including with your own voice and in another language); intro, outro, name plate, 16:9 and 9:16 covers; suggested inserts; **edits in plain words** (“remove pauses and make a reel”); saved styles; a “Sources” folder with automatic preparation. Publishing is always manual.
- **🎞 Simple editor:** trim, join several clips, text over video, 16:9 / 9:16 / 1:1 formats. Works on any computer.
- **🎭 Replace in video:** replace a face, a whole person, a car (whole, body, interior) or only an object's color. **Scrub to any frame and pick multiple people across different frames (up to 20)** with numbered coloured pins (`1`, `2`, `3`), mini photo previews and click-to-remove marks; assign each person their own character and replace everyone in one run (right-click means “not this one”, and you can check the selection before starting). Only with the person's consent or rights to the video (one checkbox); the file gets a “made with AI” mark. The file table says what each file is for; downloads start right away, show progress for each file (MB, %, speed, time left) and an overall bar, with “Open folder” buttons next to their folders and “Retry”, and resume after a break. If an add-on is missing a library, the table shows it and “🔧 Finish installing” installs it by itself.
- **📚 Library:** manage characters and objects with multiple photo references — add or remove individual photos, rename and delete.
- **Video upscale:** 720p → 1080p or 1080p → 4K with the original sound; can be paused and resumed. A choice of method: “With AI” or “Simple (no AI, fast)”; if the AI is not downloaded yet, a download card appears.
- **My videos.**

### 📦 Models
- **My models:** load and unload, “Auto” mode, speed profiles (Economy / Balance / Maximum), speed test, delete to the Recycle Bin.
- **Catalog:** find and download models for chat, pictures, video and voice; pause and resume downloads; model description and a short summary of whether it fits your PC; description translation.
- **🔍 What can my PC handle** — see below.
- **⚡ Performance:** automatic tuning for your computer and a speed measurement; answer acceleration is enabled only if the measurement shows a gain of at least 10%.
- **🖧 Compute network:** combine several of your computers — a large model is spread across them on the local network (or over a VPN). Access only with an access key.
- Automatic context sizing, out-of-memory protection (the model restarts with safe settings), unloading the model when idle.
- **If the engine is missing** — a window with “Download and install now” (progress bar, then your action repeats automatically), “Open settings” and “Later”. If the download fails, you see the reason and a “Retry” button that resumes where it stopped.
- One shared folder for all models.

### 🎒 Profession and 🎓 For teachers
- **Profession packs:** Engineer, Teacher, Lawyer, Doctor, Business and accounting, Blogger — ready assistants, skills, document templates and prompts. Your own packs, export and import.
- Doctor pack: **text anonymization** (names, dates, ID numbers, passport, phones, addresses) on your PC.
- **🎓 “For teachers”:** lesson plan, lesson flow chart, lesson notes, presentation (PowerPoint), handouts; tests and quizzes in several variants with difficulty levels, answer keys and grading criteria; checking students' work (photos of notebooks or files) with a suggested grade — the teacher gives the final grade; teacher documents; dictation by voice; pictures for lessons. Levels: grades 1–4, 5–9, 10–11, college, university.

### 🌍 Community
- Catalog of packs and skills shared by users (from the project's GitHub Discussions), sections by profession, ratings, an “Apply” button. Each pack is checked before it is applied.
- “Share”: the pack is first checked for personal data on your PC, then a ready discussion draft opens — you publish it yourself.

### 🖥 Remote access
- Control another PC running F Lab — on the local network and over the internet, without your own server.
- Every F Lab has a permanent 10-digit ID. Connect with the ID and a password, or with the ID and the “Allow” button on that PC.
- End-to-end encrypted connection. If a direct connection fails, a built-in fallback path is used.
- The controlled PC shows a red frame and a “Disconnect” button.

### ⌨ “F Lab anywhere”
- A hotkey (Ctrl+Shift+Space by default, customizable) opens the “Quick question” panel on top of any program: selected text or clipboard text — translate, explain, fix mistakes; **screen area** — ask what is on it (an error, a diagram, a table); **actions in other programs** — every step only after your “Do this step”.
- Background mode: the close button minimizes F Lab to the tray near the clock; start with Windows.

### 🧒 Child mode / Student mode
- Parent or teacher PIN; only chosen sections are open; topic filter (normal or strict); daily time limit and allowed hours. An adult can unlock access for a while with the PIN.

### ⚙ Settings and tools
- Language, interface look, hotkey, telemetry, feedback.
- Folders, proxy, cloud models, choice of computing device.
- **Plugins:** “DXF drawing” (opens in CAD programs) and “Unit converter” included; you can write your own.
- **Compilers (optional):** build programs as **Windows .exe** and **Android .apk** — by agents and from chat, every build with your permission.
- **Backup and transfer (.flab):** agents, knowledge base, chats, skills, memory and settings in one file.
- **Updates** — see below.

## 🔍 What can my PC handle

A 2–5 second check: processor (and AVX2 support), RAM, graphics card (NVIDIA, AMD, Intel, integrated graphics), laptop power and free disk space. For every feature it shows **✅ can handle / 🐢 slow / ⛔ cannot handle** with the reason, plus suitable models (chat, agents, pictures, video, voice-over, transcription, photos in chat, photo editing and upscaling) with a “Download” button. Nothing is downloaded unless you click.

Weak computers can use **🍃 Light mode**: small models, only one heavy model in memory, lighter speech recognition.

Graphics cards: NVIDIA, AMD Radeon and Intel Arc; without a graphics card models run on the processor.

## System requirements

- Windows 10 / 11, 64-bit.
- The program takes about 1–2 GB including its runtime components; the installer downloads a missing component itself (if Python is not found, it sets up its own copy — no manual install needed).
- Models are downloaded separately and take from hundreds of MB to tens of GB — “What can my PC handle” suggests what fits.
- A graphics card is not required: without one everything runs on the processor, but more slowly.

## Download and install

1. Open the [latest release page](https://github.com/farid-nohchi/FARID-AI/releases/latest) and download `F_Lab_…_Setup.exe`.
2. Run the installer and choose the program folder (default `C:\AI\F Lab`) and the models folder (default `C:\AI\models`).
3. Start F Lab from the desktop or Start menu shortcut, accept the license agreement and follow the setup wizard.

## Auto-update

F Lab checks for updates at startup; manually: **Settings → Updates → “Check for updates” → “Update”**. Only the program code (1–2 MB) is downloaded, with a checksum verification. A backup is made before updating, and everything is rolled back automatically if something fails. Models, settings, chats and data are not touched.

## Languages

Interface: **Russian, Chechen (нохчийн), English** — switched instantly, without restart. The model answers in the language you write in. Transcription and montage support Russian, Chechen and English speech.

## Privacy

- The app runs on your computer. Internet is used to download models and updates, and by features you turn on yourself (web search, “Study a topic”, community, cloud models, remote access over the internet).
- Chats, documents, knowledge base, voice-overs and pictures are stored only on your PC.
- The anonymous device counter (a hashed identifier, app version and OS version — no personal data, queries or model list) can be turned off in **Settings → Telemetry**.
- Sharing your chats for training is a separate feature, **off by default**; child-mode chats are never collected.

## Developer

**Developer:** Farid Nohcho (Фарид Нохчо)  
**Feedback (Telegram):** [@FARID_NOHCHO](https://t.me/FARID_NOHCHO)

Licenses of third-party components are listed in the app: “About” → “Component licenses”.

---

<a id="russian"></a>

# F Lab (Русский)

**F Lab — бесплатная офлайн-программа для Windows.** Локальный ИИ-чат, агенты-помощники, работа с документами и голосом, создание и правка картинок, создание и монтаж видео, удалённый доступ и проверка компьютера — всё в одном окне, на вашем компьютере, без облака.

- 🆓 **Одна бесплатная версия.** Все функции доступны бесплатно.
- 🔒 **Работает офлайн.** Модели работают на вашем ПК, данные остаются у вас.
- 🌐 **Три языка интерфейса:** русский, нохчийн (чеченский), English.
- 💻 **Для любого компьютера:** с видеокартой NVIDIA, AMD, Intel или без видеокарты. Проверка «Что потянет мой ПК» честно показывает для каждой функции: ✅ потянет / 🐢 медленно / ⛔ не потянет.

**⬇ Скачать:** [последняя версия F Lab](https://github.com/farid-nohchi/FARID-AI/releases/latest) (файл `F_Lab_…_Setup.exe`)

---

## Возможности

### 🏠 Интерфейс и удобство
- **Главный экран** с полем «Что хотите сделать?»: опишите задачу своими словами (можно голосом) — программа откроет нужную функцию. Плитки-разделы, «Частые дела», «Последние работы».
- **4 вида программы** на выбор, светлая или тёмная тема (переключатель в шапке), **простой режим** (только самое нужное) или **полный режим** (все функции).
- **10 разделов с подвкладками**, строка «где я сейчас» над окном и кнопка «Назад».
- **Поиск функции Ctrl+K** (или кнопка «🔎 Найти»): пишите обычными словами — «озвучить», «сравнить договор», «что потянет».
- **Мастер настройки** при первом запуске: проверка компьютера, выбор профессии, скачивание подходящих моделей одной кнопкой; **обзор программы** и окно «Что куда переехало».
- Подвкладки, не нужные вашей профессии, можно скрыть — поиск их всё равно находит.

### 💬 Чат
- Разговор с локальной моделью; все чаты сохраняются. Отвечает на том языке, на котором вы пишете.
- **Модель загружается сама:** при отправке сообщения нужная модель загружается в память, а в чате виден ход загрузки. Если модель не скачана, чат подскажет, какую скачать; если загрузить не удалось — предложит модель полегче.
- **Файлы в чате** (📎, перетаскиванием или Ctrl+V): картинки, PDF, Word, Excel, TXT, CSV. Большие документы передаются частями, подходящими к вопросу.
- **Фото в чате:** модель со зрением описывает фото, сканы и чертежи; если модель не видит картинки — распознаётся текст на ней. Кнопка «Изменить в Картинках».
- **🎞 Видео в чате** (mp4, mov, webm, mkv, avi): F Lab расскажет, что происходит в видео и что говорят, с отметками времени. Без интернета.
- **Голос:** 🎤 сказать вопрос голосом, 🔊 прочитать ответ вслух, «Озвучивать ответы»; **🎙 «Разговор»** — живой голосовой диалог: вы говорите, модель отвечает голосом и снова слушает.
- **🎨 Картинка и 🎬 Видео прямо в чате** — «нарисуй…», «сделай видео…».
- **🧮 Режим расчётов** — точные вычисления на Python с кодом, результатом и графиками.
- **Создание файлов Word, Excel и PDF** прямо из чата (карточка «Открыть / Папка»).
- **«Использовать базу знаний»** — ответы по вашим документам с указанием источников.
- **«Искать в интернете»** — по желанию.
- **«Размышления»** — модель сначала думает, потом отвечает.
- **🧪 «План → Проверка»** — модель составляет план, отвечает и перепроверяет себя.
- **🗜 «Сжать чат» / «Капсула памяти»** — длинный разговор сворачивается в краткое содержание, последние сообщения остаются.
- **Выбор, когда не хватает «памяти разговора»** — вместо непонятного сообщения прямо в чате появляются кнопки «Увеличить память разговора», «Взять модель полегче», «Оставить только нужные инструменты». Подходящий вариант отмечен, после нажатия задача повторяется сама.
- **Приватный режим «Только локально»** — без интернета.
- Копирование текста и блоков кода кнопкой «Копировать».
- По желанию можно подключить облачные модели (ключ хранится зашифрованным); для документов и файлов рекомендуется «Только локально».

### 🤖 Агенты и помощники
- Агенты сами выполняют задачи на компьютере: смотрят папки, создают и правят файлы, выполняют команды, рисуют картинки, ищут в базе знаний. **Любое действие, которое что-то меняет, выполняется только после вашего «Разрешить»**; агент работает только в разрешённых папках. Кнопка «Стоп».
- **11 встроенных агентов:** Помощник по файлам, Исследователь (интернет), Инженер: документы и расчёты, Управление компьютером, Программист: .exe и .apk, Планировщик, Программист, Ревьюер и Тестировщик, Инженер-расчётчик, Проверщик безопасности, Тренер моделей.
- Свои агенты (имя, инструкция, инструменты, папки), импорт и экспорт агентов (.flab). Агентам можно прикладывать файлы и говорить голосом.
- **У каждого агента свой сохранённый чат** — можно переключаться между агентами и возвращаться, переписка на месте. Агенты тоже понимают видео и пишут понятные сообщения вместо технических ошибок.
- **🧩 Навыки** — короткие инструкции для модели; подходящий навык подключается сам под вашу задачу. 7 встроенных навыков, свои навыки, импорт и экспорт в открытом формате SKILL.md.
- **🧠 Память агентов** — правила, предпочтения, удачные решения и исправленные ошибки; кнопка «🧠 Запомнить» под ответом.
- **🛡 Проверка текста на секреты** — офлайн ищет утечки ключей и паролей, опасные команды, скрытые инструкции и личные данные; умеет их скрыть.
- **🎓 Обучение (фабрика датасетов)** — сбор примеров из диалогов («👍 В датасет», «👎 Исправить для обучения») и экспорт для дообучения своей модели (ShareGPT, Alpaca, DPO, ZIP «Готово к обучению»). Сама программа модель не обучает.

### 🖥 Компьютер (обслуживание Windows)
- Список установленных программ, поиск, установка и обновление, удаление.
- Поиск остатков удалённых программ — найденное переносится в **карантин**, можно восстановить.
- Точка восстановления, очистка диска (с показом освобождённого места), автозагрузка и службы.
- **🛡 Проверщик безопасности** — ручная проверка компьютера на подозрительные программы без антивируса. Сам ничего не меняет: подозрительное переносится в карантин только после вашего подтверждения, ничего не удаляется.
- Каждое изменение — только после подтверждения; системные папки Windows защищены. То же доступно агенту «Управление компьютером» обычными словами.

### 📄 Документы
- **База знаний:** добавьте PDF, DOCX, TXT, MD или целую папку — чат и агенты отвечают по ним и показывают источники.
- **🔎 Умный поиск по документам:** вопрос обычными словами; учитываются синонимы, номера пунктов и строки таблиц, действующие нормы ставятся выше; короткий ответ с источником. Работает и без скачанных моделей.
- **📚 Изучить тему из интернета:** программа находит материалы, читает лучшие страницы и PDF, добавляет их в базу знаний и пишет конспект. Экспорт и импорт тем (.flab).
- **⚖ Сравнение версий:** две версии договора или документа — что добавлено, удалено, изменено; рискованные правки (суммы, даты, сроки, ответственность, отрицания) подсвечены. Отчёт в DOCX, HTML или TXT.
- **🧮 Расчёты на Python** в отдельном окружении, с графиками.

### 🎤 Голос
- **Озвучка текста** готовыми голосами (быстро даже без видеокарты) или **копия голоса по образцу** 10–30 секунд (файл или микрофон; только свой голос или с согласия владельца). Библиотека голосов, WAV/MP3.
- **Расшифровка в протокол:** запись встречи, лекции или звонка (аудио или видео) → текст с разделением по говорящим → краткие итоги и поручения с ответственными. Сохранение в Word или TXT.
- **🔇 Убрать шум** из записей и образцов голоса (оригинал не меняется).
- **Мои аудио** — все озвучки и протоколы в одном месте.
- Распознавание речи для русского, чеченского и других языков; модель подбирается по языку и компьютеру.

### 🖼 Картинки
- **Создать:** картинка по описанию на русском — в один клик, с кнопкой «✨ Улучшить промпт», форматами и настройками. Модуль картинок и видео можно установить одной кнопкой.
- **Изменить фото:** фото + что изменить словами, кистью можно выделить область; сравнение «до / после». Исходное фото не меняется, результат сохраняется отдельно с отметкой «изменено ИИ». С включённой галочкой «Это я или есть согласие человека на фото» можно менять внешность (борода, усы, причёска, очки, макияж, ретушь, возраст); откровенные правки, раздевание, насилие и жестокость запрещены всегда.
- **Улучшить качество:** увеличение ×2 / ×4 с дорисовкой деталей, сразу несколько файлов; режимы «Фото» и «Рисунки и аниме». Можно выбрать способ: «С помощью ИИ» или «Простое (без ИИ, быстро)»; если ИИ ещё не скачан, появляется карточка для скачивания, а под результатом написано, каким способом он сделан.
- **Галерея** всех созданных картинок.

### 🎬 Видео
- **Создать:** короткие ролики по описанию или из картинки, формат альбом / портрет / квадрат, длительность 2–5 с.
- **✂️ Монтаж:** видео распознаётся в текст; паузы, слова-паразиты и дубли убираются сами; **монтаж по тексту** (вычёркиваете слова — вырезаются куски видео); поиск лучших моментов и **рилсы 9:16** со слежением за лицом; **субтитры** (простые, караоке, крупные слова), перевод субтитров; шумоподавление, выравнивание громкости, музыка; **переозвучка** (в том числе вашим голосом и на другом языке); заставка, концовка, плашка с именем, обложки 16:9 и 9:16; подбор вставок; **правки словами** («убери паузы и сделай рилс»); свои стили; папка «Исходники» с автоподготовкой. Публикация — только вручную.
- **🎞 Простой редактор:** обрезка, склейка нескольких фрагментов, текст поверх видео, формат 16:9 / 9:16 / 1:1. Работает на любом компьютере.
- **🎭 Замена в видео:** заменить лицо, человека целиком, машину (целиком, кузов, салон) или только цвет объекта. **Перематывайте видео на любой кадр и выбирайте нескольких людей на разных кадрах (до 20)** цветными номерами (`1`, `2`, `3`) с мини-превью и снятием отметки кликом; каждому можно назначить своего персонажа и заменить всех за один запуск (правый клик — «не этот», а до запуска можно проверить выделение). Только с согласия человека или при наличии прав на видео (одна галочка); в файл добавляется пометка «сделано с помощью ИИ». В таблице файлов написано, для чего нужен каждый файл; скачивание начинается сразу, виден ход загрузки каждого файла (МБ, %, скорость, оставшееся время) и общая полоска, кнопки «Открыть папку» стоят рядом со своими папками, есть «Повторить», после обрыва скачивание продолжается. Если дополнению не хватает библиотеки, это видно в таблице, а «🔧 Доустановить» поставит её само.
- **📚 Библиотека:** управление персонажами и объектами с несколькими фото-референсами — добавление и удаление отдельных фото, переименование и удаление.
- **Улучшить качество видео:** 720p → 1080p или 1080p → 4K с исходным звуком; можно остановить и продолжить. Можно выбрать способ: «С помощью ИИ» или «Простое (без ИИ, быстро)»; если ИИ ещё не скачан, появляется карточка для скачивания.
- **Мои видео.**

### 📦 Модели
- **Мои модели:** загрузка и выгрузка, режим «Авто», профили скорости (Экономный / Баланс / Максимум), тест скорости, удаление в Корзину.
- **Каталог:** поиск и скачивание моделей для чата, картинок, видео и голоса; пауза и продолжение загрузки; описание модели и краткая сводка — поместится ли она на вашем ПК; перевод описаний.
- **🔍 Что потянет мой ПК** — см. ниже.
- **⚡ Производительность:** автонастройка под ваш компьютер и замер скорости; ускорение ответа включается, только если замер показал выигрыш не меньше 10 %.
- **🖧 Сеть мощностей:** объедините несколько своих компьютеров — большая модель распределяется по ним в локальной сети (или через VPN). Подключение только по ключу доступа.
- Автоматический подбор контекста, защита от нехватки видеопамяти (модель перезапускается с безопасными настройками), выгрузка модели при простое.
- **Если движок не установлен** — окно с кнопками «Скачать и установить сейчас» (полоска прогресса, после установки действие повторяется само), «Открыть настройки» и «Позже». Если скачать не вышло, видна причина и кнопка «Повторить» — скачивание продолжится с места обрыва.
- Одна общая папка для всех моделей.

### 🎒 Профессия и 🎓 Учителю
- **Наборы для профессий:** Инженер, Учитель, Юрист, Медик, Бизнес и бухгалтерия, Блогер — готовые помощники, навыки, шаблоны документов и запросы. Свой набор, экспорт и импорт.
- Набор «Медик»: **обезличивание текста** (ФИО, даты, СНИЛС, паспорт, телефоны, адреса) на вашем ПК.
- **🎓 «Учителю»:** план урока, технологическая карта, конспект, презентация (PowerPoint), раздаточный материал; тесты и самостоятельные по вариантам с уровнями сложности, ключами и критериями; проверка работ учеников (фото тетрадей или файлы) с предложением отметки — итоговую отметку ставит учитель; документы учителя (рабочая программа, характеристика, протокол и др.); диктант голосом; картинки к уроку. Ступени: 1–4, 5–9, 10–11 класс, колледж, вуз.

### 🌍 Сообщество
- Каталог наборов и навыков, которыми поделились пользователи (из обсуждений проекта на GitHub), разделы по профессиям, рейтинги, кнопка «Применить». Перед применением набор проверяется.
- «Поделиться»: набор сначала проверяется на личные данные на вашем ПК, затем открывается готовый черновик обсуждения — публикуете вы сами.

### 🖥 Удалённый доступ
- Управление другим ПК с F Lab — в локальной сети и через интернет, без своего сервера.
- У каждого F Lab постоянный номер (ID) из 10 цифр. Подключение по номеру и паролю или по номеру с кнопкой «Разрешить» на том ПК.
- Соединение зашифровано из конца в конец. Если прямое соединение не проходит — встроенный «запасной путь».
- На управляемом ПК видна красная рамка и кнопка «Отключить».

### ⌨ «F Lab где угодно»
- Горячая клавиша (по умолчанию Ctrl+Shift+Space, можно задать свою) открывает панель «Быстрый вопрос» поверх любой программы: выделенный текст или текст из буфера — перевести, объяснить, исправить ошибки; **область экрана** — спросить, что на ней (ошибка, схема, таблица); **действия в других программах** — каждый шаг только после вашего «Выполнить шаг».
- Работа в фоне: крестик сворачивает программу в значок у часов; запуск вместе с Windows.

### 🧒 Детский режим / режим ученика
- PIN родителя или учителя; открыты только выбранные разделы; фильтр тем (обычный или строгий); лимит времени в день и разрешённые часы. Взрослый может открыть доступ на время по PIN.

### ⚙ Настройки и инструменты
- Язык, вид программы, горячая клавиша, телеметрия, обратная связь.
- Папки, прокси, облачные модели, выбор, на чём считать.
- **Плагины:** в комплекте «Чертёж DXF» (открывается в CAD-программах) и «Конвертер единиц»; можно писать свои.
- **Компиляторы (по желанию):** сборка программ в **Windows .exe** и **Android .apk** — агентами и из чата, каждая сборка с вашего разрешения.
- **Резервная копия и перенос (.flab):** агенты, база знаний, чаты, навыки, память и настройки — одним файлом.
- **Обновления** — см. ниже.

---

## 🔍 Что потянет мой ПК

Проверка за 2–5 секунд: процессор (и поддержка AVX2), оперативная память, видеокарта (NVIDIA, AMD, Intel, встроенная графика), питание ноутбука и место на диске. Для каждой функции — метка **✅ потянет / 🐢 медленно / ⛔ не потянет** с причиной и подходящие модели (чат, агенты, картинки, видео, озвучка, расшифровка, фото в чате, правка и улучшение фото) с кнопкой «Скачать». Ничего не скачивается без вашего нажатия.

Для слабых компьютеров есть **🍃 лёгкий режим**: маленькие модели, в памяти только одна тяжёлая модель, облегчённое распознавание речи.

Видеокарты: NVIDIA, AMD Radeon и Intel Arc; без видеокарты модели работают на процессоре.

## Системные требования

- Windows 10 / 11, 64-разрядная.
- Программа занимает около 1–2 ГБ вместе со служебными компонентами; если нужный компонент не найден, установщик скачает его сам (если нет Python, программа поставит свою копию — вручную ставить не нужно).
- Модели скачиваются отдельно и занимают от сотен МБ до десятков ГБ — сколько места нужно, подскажет «Что потянет мой ПК».
- Видеокарта не обязательна: без неё всё работает на процессоре, но медленнее.

## Скачать и установить

1. Откройте [страницу последней версии](https://github.com/farid-nohchi/FARID-AI/releases/latest) и скачайте `F_Lab_…_Setup.exe`.
2. Запустите установщик и выберите папку программы (по умолчанию `C:\AI\F Lab`) и папку моделей (по умолчанию `C:\AI\models`).
3. Запустите F Lab ярлыком на рабочем столе или в меню «Пуск», примите лицензионное соглашение и пройдите мастер настройки.

## Автообновление

F Lab проверяет обновления при запуске; вручную — **Настройки → Обновления → «Проверить обновления» → «Обновить»**. Скачивается только код программы (1–2 МБ) с проверкой контрольной суммы. Перед обновлением делается резервная копия, при ошибке всё откатывается само. Модели, настройки, чаты и данные не трогаются.

## Языки

Интерфейс: **русский, нохчийн (чеченский), English** — переключается сразу, без перезапуска. Модель отвечает на том языке, на котором вы пишете. Расшифровка и монтаж поддерживают русскую, чеченскую и английскую речь.

## Конфиденциальность

- Программа работает на вашем компьютере. Интернет нужен для скачивания моделей и обновлений, а также для функций, которые вы сами включаете (поиск в интернете, «Изучить тему», сообщество, облачные модели, удалённый доступ через интернет).
- Чаты, документы, база знаний, озвучки и картинки хранятся только у вас.
- Анонимный счётчик устройств (хеш-идентификатор, версия программы и версия ОС — без личных данных, запросов и списка моделей) можно выключить в **Настройки → Телеметрия**.
- Отправка своих чатов для обучения — отдельная функция, **выключена по умолчанию**; чаты детского режима не собираются никогда.

## Разработчик

**Разработчик:** Фарид Нохчо (Farid Nohcho)  
**Обратная связь (Telegram):** [@FARID_NOHCHO](https://t.me/FARID_NOHCHO)

Лицензии сторонних компонентов — в программе: «О программе» → «Лицензии компонентов».
