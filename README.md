# غرفة الحروف — Letter Room

لعبة ثلاثية الأبعاد لتعليم الأطفال (حوالي ٥ سنوات) الحروف العربية والإنجليزية. يتجوّل الطفل بنظره داخل غرفة، ويبحث عن الأشياء التي تبدأ بحرف معيّن، ويجمع القطع النقدية ليزيّن غرفته.

A 3D game for children around age 5 to learn the Arabic and English alphabets. The child looks around a room, finds the things that start with a given letter, and earns coins to decorate the room.

🤍 تصميم: نور الدين صلاح — صدقة جارية عن والديه، غفر الله لهما
Designed by Nour Eldin Salah — a sadaqah jariyah for his parents, may God forgive them.

## العب / Play

▶️ **العب مباشرة في المتصفح / Play in the browser:** https://nourmarzouka.github.io/letter-room-game/

⬇️ **تحميل للعب بدون إنترنت / Download for offline play:** https://nourmarzouka.github.io/letter-room-game/portable/LetterRoom.html

بدون إنترنت: افتح الملف [`portable/LetterRoom.html`](portable/LetterRoom.html) في أي متصفح، على الهاتف أو الكمبيوتر.
Offline: open [`portable/LetterRoom.html`](portable/LetterRoom.html) in any browser, on a phone or a computer.

## ما في اللعبة / What's inside

- **🔍 Room hunt (the main game):**
  - Nono asks, for example, «ابحث في الغرفة عن شيء يبدأ بحرف الباء».
  - The child drags the room with a finger (or uses ◀ ▶) to look around and taps the right thing. About 16 things are spread over shelves, the bed, the desk, the sofa and the floor.
  - A wrong thing says its own word and letter, so it still teaches.
  - 💡 (or waiting a while) turns the camera to a right answer and makes it jump.
- **The other games:** 👂 Listen & choose, 🖼️ Picture & letter, 🎈 Balloons, ✏️ Trace the letter, 🃏 Memory.
- **🛋️ Decorate:** 12 decorations: rug, plant, lamp, letter poster, star lights, globe, fish tank, turtle, rainbow, tent, planets and a toy castle. A decoration whose word starts with the asked letter also counts in the hunt.
- **💡 Light switch** by the door: night and day.
- **Every sentence is spoken** in children's voices, with full harakat in Arabic. Praise uses only أحسنت، بارع، مجتهد.
- **Parents area:** in the letters book, press and hold «للأهل» to back up, restore or erase progress.

## ⚠️ تنبيه وإخلاء مسؤولية / Disclaimer

صُمّمت هذه اللعبة بعناية، لكنها قد تحتوي على أخطاء في النطق أو الكتابة أو المحتوى، فالأصوات مولّدة بالحاسوب. إن وجدتم خطأً فأخبرونا لنصلحه عبر [GitHub Issues](https://github.com/NourMarzouka/letter-room-game/issues). تُقدَّم اللعبة كما هي، دون أي ضمان، والمصمّم غير مسؤول عن طريقة استخدامها ولا عن أي عواقب أو أضرار تنتج عن استخدامها. يُستحسن أن يلعب الأطفال تحت إشراف الأهل، وألّا تكون اللعبة بديلًا عن المعلّم.

This game was made with care, but it may contain mistakes in pronunciation, spelling or content; the voices are computer-generated. If you find a mistake, please tell us through [GitHub Issues](https://github.com/NourMarzouka/letter-room-game/issues) so we can fix it. The game is provided as is, without any warranty, and the designer is not responsible for how it is used or for any consequences or harm resulting from its use. Children should play under parental supervision, and the game is not a replacement for a teacher.

## للمطوّرين / For developers

- `index.html` is the game. The 3D room is plain CSS 3D, with no library: `buildRoom()`, `SLOTS`, `fillRoom()`, `DECOR` and `decorHTML()`.
- The things in the room are listed in `OBJ_AR` / `OBJ_EN`.
- `node tools/list_phrases.js`, then `python tools/make_voices.py`, record new sentences (it needs `pip install edge-tts`).
- `node tools/build_single.js` builds `portable/LetterRoom.html` (it needs ffmpeg).

Built on the same base as [مدينة الحروف](https://github.com/Nourmarzouka/letter-city-game) and [سيارات الحروف](https://github.com/Nourmarzouka/letter-cars-game). The voices were generated with Microsoft neural text-to-speech, and the font is Baloo Bhaijaan 2 (SIL Open Font License).
