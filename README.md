![ShotSketch: from video idea to a shoot-ready storyboard](banner.png)

# ShotSketch 🎬✏️

**Turn a video idea into a shoot-ready storyboard in one message.**

ShotSketch is a [Claude](https://claude.ai) skill for creators who film talking-to-camera Reels, TikToks and YouTube Shorts. You give it a topic. It writes your script shot by shot and draws a hand-sketch for every shot: how to sit, where the camera goes, what's in your hands and which text appears on screen. You get one mobile page to keep open while you film.

[English](#english) · [العربية](#العربية)

![ShotSketch storyboard preview](preview.png)

---

## English

### Why ShotSketch?
Most creators lose time *on set*, not in the edit: "What do I say next? Where was the camera? Did I already film that part?" ShotSketch answers those questions before you press record.

### Features
- ✍️ **Script split into shots.** Each shot is 2–7 seconds. Shot 1 is always a strong hook, and the last shot is a clear call to action.
- ✏️ **A hand-drawn sketch for every shot.** Close-up, medium or wide; camera in front or from above; camera moves such as zoom, pan and tilt drawn as arrows.
- 🧍 **Pose and props.** Pointing, holding the phone, hands on the laptop, thinking. Props include laptop, phone, mug, plant and paper.
- 🎒 **"Before you start" checklist.** Where to put your phone, where the light should come from, and what to have on the desk.
- ✅ **"Filmed" checkbox on every shot**, so you always know where you are.
- 📱 **Mobile-first page.** Open it on your phone next to the camera.
- 🌍 **Four languages.** The interface and text direction switch automatically.

### Languages
| | Language | Script style |
|---|---|---|
| 🇸🇾 | Arabic | Syrian / Levantine dialect, right-to-left |
| 🇬🇧 | English | Casual, Reels/Shorts tone |
| 🇩🇪 | German | Casual, "du" form |
| 🇫🇷 | French | Natural, "tu" form |

### How to use
Just ask Claude:
```
storyboard about my morning AI routine, in English
storyboard: 3 Windows shortcuts nobody knows
Drehplan auf Deutsch: 3 iPhone-Tricks
storyboard en français : ChatGPT vs Claude
ستوري بورد عن ٣ أسرار بالكمبيوتر
```
Claude writes the script, builds the board and gives you a link to the page.

### How it works
1. **Script.** Claude writes the spoken lines in your chosen language, splits them into shots and varies the framing so viewers keep watching.
2. **Board.** Each shot is described in a small JSON structure (framing, pose, props, camera move, on-screen text).
3. **Page.** A built-in template draws the sketches as SVG with a hand-drawn line effect and turns everything into one self-contained HTML page.

<details>
<summary>Shot options reference</summary>

| Field | Values |
|---|---|
| `lang` | `ar` · `en` · `de` · `fr` |
| `view` | `front` · `top` |
| `framing` | `close` · `medium` · `wide` |
| `camera` | `front` · `side` · `low` · `ots` |
| `pose` | `rest` · `talk` · `point` · `point-down` · `phone` · `laptop` · `hands-up` · `chin` |
| `mood` | `smile` · `surprised` · `serious` · `thinking` |
| `props` | `laptop-closed` · `laptop-open` · `phone` · `mug` · `plant` · `paper` |
| `move` | `none` · `zoom-in` · `zoom-out` · `pan-left` · `pan-right` · `tilt-down` · `handheld` |

</details>

![Sketch styles](sketches.png)

### Install
1. On this page click **Code → Download ZIP**.
2. In Claude, open **Settings → Capabilities → Skills → Upload skill**.
3. Type "storyboard about…" and try it.

Works best on a Claude plan with code execution and Skills turned on.

### Contributing
Ideas for new poses, props, camera moves or languages are welcome. Open an issue or a pull request.

### License
MIT. Free to use, change and share.

---

## العربية

### شو هي ShotSketch؟
سكيل لـ Claude بتحوّل فكرة الفيديو لخطة تصوير جاهزة. بتكتبلك السكربت لقطة لقطة، ولكل لقطة بترسم سكتش بيوضح كيف تقعد، ووين الكاميرا، وشو بإيدك، وشو النص اللي بيطلع ع الشاشة. وبالآخر بتعطيك صفحة وحدة بتفتحها ع الموبايل وإنت عم تصوّر.

### شو بتعمل
- ✍️ سكربت مقسّم لقطات، كل لقطة بين ٢ و٧ ثواني. أول لقطة هوك قوي، وآخر لقطة دعوة للتفاعل.
- ✏️ رسمة يدوية لكل لقطة: قريبة أو متوسطة أو بعيدة، من قدّام أو من فوق، وحركة الكاميرا مرسومة بأسهم.
- 🎒 قائمة «قبل ما تبلّش»: وين تحط الموبايل، ومن وين لازم يجي الضو، وشو تحضّر ع الطاولة.
- ✅ مربع «صوّرتها» لكل لقطة لحتى تعرف وين وصلت.
- 🌍 أربع لغات: عربي بلهجة شامية، وإنجليزي، وألماني، وفرنساوي.

### كيف تستخدمها
اكتب لـ Claude مثلاً:
```
ستوري بورد عن ٣ أسرار بالكمبيوتر
ستوري بورد بالإنجليزي عن أدوات الذكاء الاصطناعي
```

### التركيب
1. اكبس **Code → Download ZIP** بهي الصفحة.
2. بـ Claude روح على **Settings → Capabilities → Skills → Upload skill**.
3. اكتب «ستوري بورد عن…» وجرّب.

---

Made with ❤️ by **Wajih Alkhiami**, IT specialist and tech content creator based in Germany.
If ShotSketch helps you, give the repo a ⭐ and share your storyboard!
