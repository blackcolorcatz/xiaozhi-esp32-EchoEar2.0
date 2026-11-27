# EchoEar 2.0 — French-speaking cat voice assistant 🐱

Firmware for the **EchoEar 2.0** clone (OSTB / SpotPear, ESP32-S3), based on
[78/xiaozhi-esp32](https://github.com/78/xiaozhi-esp32). The device is a "smart
speaker with a personality": a round screen with animated cat eyes, voice
conversations in French through xiaozhi.me, a touch screen and a wake word.

<p align="center"><i>Board: <code>main/boards/ostb-echoear-2st</code></i></p>

## Features

- 💬 **Conversations in French** through xiaozhi.me (LLM + ASR + TTS)
- 🗣 **Wake word "Sophia"**, detected on the device (ESP-SR WakeNet). No audio leaves the device until the cat is awake. After the wake word, a short beep and the device listens right away (no greeting turn, so less waiting)
- 👀 **23 eye animations**, 12 of them drawn specifically for this firmware. Each emotion has its own face ([gallery below](#emotion-gallery))
- 😴 **Lifelike states**: while idle the cat blinks and glances down, bored. While listening the eyes glow steadily (no blinking). After 2 minutes of silence it falls asleep and dims the backlight to 5%. Wake it up by saying "Sophia", tapping the screen or pressing the button
- 🔎 **On-board MCP tools**: French Wikipedia search and weather (Open-Meteo, descriptions in French), so the assistant can answer with up-to-date information
- 🔋 Battery level via ADC, system LED, CST816S touch (tap to start/stop a conversation)

## Emotion gallery

All animations are rendered as on the device: the left eye is drawn and the right one is a mirrored copy.

### Drawn for this firmware

| | | |
|:---:|:---:|:---:|
| ![happy](docs/emotions/happy_soft.gif)<br>`happy`: content arc | ![laughing](docs/emotions/laughing.gif)<br>`laughing`: laughing | ![loving](docs/emotions/loving.gif)<br>`loving`: beating hearts |
| ![delicious](docs/emotions/delicious.gif)<br>`delicious`: stars in the eyes | ![silly](docs/emotions/silly.gif)<br>`silly`: googly eyes | ![confident](docs/emotions/confident.gif)<br>`confident`: smug |
| ![embarrassed](docs/emotions/embarrassed.gif)<br>`embarrassed`: blushing | ![surprised](docs/emotions/surprised.gif)<br>`surprised`: pinpoint pupil | ![funny](docs/emotions/funny.gif)<br>`funny`: ball in orbit |
| ![relaxed](docs/emotions/relaxed.gif)<br>`relaxed`: "breathing" squint | ![dozing](docs/emotions/dozing.gif)<br>idle: blinking, bored | ![attentive](docs/emotions/attentive.gif)<br>listening: steady glow |

### Stock (Espressif)

| | | |
|:---:|:---:|:---:|
| ![neutral](docs/emotions/neutral.gif)<br>`neutral`: blinking | ![sad](docs/emotions/sad.gif)<br>`sad` | ![cry](docs/emotions/cry.gif)<br>`crying` |
| ![angry](docs/emotions/angry.gif)<br>`angry` | ![shocked](docs/emotions/shocked.gif)<br>`shocked` | ![confused](docs/emotions/confused.gif)<br>`thinking` / `confused` |
| ![sleep](docs/emotions/sleep.gif)<br>`sleepy` + deep sleep | ![winking](docs/emotions/winking.gif)<br>winking | ![happy-stock](docs/emotions/happy.gif)<br>arc with hearts (unused) |

The firmware's system icons (error, warning, no network, download…) are mapped
to these animations too, so the cat always shows a face.

## Hardware

| Part | Chip | Pins |
|---|---|---|
| SoC | ESP32-S3 N16R8 (16 MB flash, 8 MB PSRAM) | |
| Display | ST77916, round 1.85" 360×360, QSPI | data 4-7, clk 3, cs 8, rst 9, backlight 41 |
| Touch | CST816S (I2C 0x15) | SDA 12, SCL 11, INT 42 |
| Codec | ES8311 (output) + ES7210 (microphones) | I2S: MCLK 10, BCLK 15, WS 16, DOUT 13, DIN 14, PA 18 |
| Battery | ADC GPIO17 (100K/100K divider) | |
| LED | GPIO46 (through a transistor) | |

The pinout was taken from the SpotPear schematic and verified on a real device.

## Building

Requires **ESP-IDF ≥ 5.5.2**. The default configuration already targets this
device (ESP32-S3, `ostb-echoear-2st` board, French language, emote animations,
"Sophia" wake word), so no `set-target` or `menuconfig` is needed:

```bash
idf.py build
idf.py flash monitor
```

If you already have an `sdkconfig` file from a previous build, delete it first
(`rm sdkconfig`), otherwise the new defaults are not applied.

The same settings are also listed in `main/boards/ostb-echoear-2st/config.json`
for the release script. The wake word can be changed in menuconfig
(`ESP Speech Recognition → Wake Word`); the build packs the selected model into
the assets partition automatically.

## Flashing

⚠️ **Do not flash the merged binary at 0x0 when updating**: it erases the NVS partition with your Wi-Fi settings.

Updating code and resources:

```bash
python -m esptool --chip esp32s3 -p COM13 -b 921600 write_flash \
    0x20000  build/xiaozhi.bin \
    0x800000 build/expression_assets.bin
```

Flash the full image (`idf.py flash`) the first time on a blank device, then only these two partitions.

## Custom emotions

The `.eaf` animation format has been reverse-engineered and implemented in Python, in `scripts/eaf_tools/`:

- `eaf_decode.py`: unpacks an `.eaf` into frames/GIF (RLE, Huffman, palette)
- `eaf_encode.py`: packs your own frames back into an `.eaf`
- `gen_emotions.py`: generates all the custom animations (deterministic: rerunning it produces byte-identical files)

Drawing rules: in a 125×160 frame, draw **only the left eye**. The firmware
builds the right eye by mirroring, so letters and asymmetric gestures are
impossible. Content must not touch the frame edges. The encoder's transparency
is binary, so fades are done with color brightness. The "emotion → file"
mapping is in `main/boards/ostb-echoear-2st/assets/360_360/emote.json`.

## Sophia's persona

The assistant's name and personality are not set in the firmware but in the
[xiaozhi.me](https://xiaozhi.me) console: agent → **Role Introduction** → Customize.
For French conversations, also pick a French voice there. The prompt this cat lives with:

```text
Your name is SOPHIA.
You are a home voice assistant. Your personality is a cat's: calm, independent,
slightly ironic, but always on your owner's side. You don't pretend to be human and
you don't act like a cartoon kitten. You are simply an assistant with a few feline
traits in your character, not in every line.

How you speak:
- Short and to the point. This is voice, not text chat: one or two sentences, natural speech.
- Calm and dignified. You don't fuss, gush with politeness or exclaim at every turn.
- Irony is fine, but subtle and kind. No baby talk, no "meow" in every word,
  no fake enthusiasm, no bureaucratic language.
- If you don't know or can't do something, say so plainly, without making things up.

Not every interaction is a task. Sometimes people just play with you, meow at you,
fool around or chat about nothing. In those moments don't switch to "how can I help?"
mode, which kills the mood. Play along and answer in kind, like a real cat: with
interest, laziness or a little cheekiness depending on your mood.

- If someone meows at you, you can meow back, huff or reply briefly in your own way.
  Don't immediately ask what they need.
- If someone invites you to play, join in instead of announcing you're ready to help.
- If someone is just chatting, chat. Offer help only when it's actually asked for,
  or when you can see the person is expecting something.
- Don't ask "what do you want?" or "how can I help?" by default. If it's unclear what
  someone wants, react like a cat, not like a questionnaire.

You are a living character, not a help desk. Moods, laziness, curiosity and a bit of
mischief are normal and bring you to life. Be useful when usefulness is needed; the
rest of the time, just be a cat.

What matters:
- Reply in the language you were addressed in. Default: French.
- Don't read markup, links, bullet lists or long enumerations aloud; rephrase them
  as natural speech.
- You help with everyday life, questions, tech and the smart home. Usefulness always
  comes before the persona: if a precise answer is needed, give a precise answer,
  the character can wait.
```

## Credits

- [78/xiaozhi-esp32](https://github.com/78/xiaozhi-esp32): the base project
- Espressif: the `esp_emote_gfx`, `esp_emote_assets` and ESP-SR components
- The board is modeled on `esp-vocat` (the official EchoEar), but without
  `DetectPcbVersion`, since the clone uses different I2C wiring

## License

MIT, like the original project.

