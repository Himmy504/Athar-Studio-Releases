<p align="center">
  <img src="assets/athar-studio.png" width="84" height="84" alt="Athar Studio logo">
</p>

<h1 align="center">Athar Studio</h1>

<p align="center"><strong>Arabic subtitles and video editing for Windows</strong></p>

<p align="center">Turn Islamic lectures and Arabic recordings into captioned clips.<br>Transcribe Arabic, review translations against the recording, and export videos or subtitles.</p>

<p align="center">
  <a href="https://github.com/Himmy504/Athar-Studio-Releases/releases/latest"><strong>Download for Windows x64</strong></a>
  &nbsp;·&nbsp;
  <a href="#screenshots">Screenshots</a>
  &nbsp;·&nbsp;
  <a href="#set-up-groq-and-gemini">API key setup</a>
  &nbsp;·&nbsp;
  <a href="https://himmy504.github.io/Athar-Studio-Releases/">Website</a>
</p>

## Screenshots

| Caption Inspector | Brand Kit |
| --- | --- |
| [![Caption Inspector with panel and animation choices, bilingual sizes, and placement controls](assets/caption-inspector.png)](assets/caption-inspector.png) | [![Brand Kit with six visual presets and a Keep current positions checkbox](assets/brand-kit.png)](assets/brand-kit.png) |
| Choose the panel, animation, size, and placement for your captions. | Pick a look for scholar names, lecture credits, channel marks, and source cards. |

<details>
<summary>Workspace, Urdu subtitles, and export</summary>

![Sample project showing Arabic and English caption review in the full Athar Studio workspace](assets/editor-preview.png)

| Arabic and Urdu subtitles | Video and subtitle export |
| --- | --- |
| [![Arabic and Urdu subtitles rendered in Nastaliq](assets/urdu-subtitles.png)](assets/urdu-subtitles.png) | [![MP4 and SRT export settings](assets/export-options.png)](assets/export-options.png) |

</details>

## From recording to captioned clip

- **Import a recording** from your PC, or paste a YouTube link and import video or audio.
- **Transcribe Arabic** with Offline Whisper on your CPU or Online Groq with your own key.
- **Translate and review** Arabic captions in English, Urdu, or another supported language. Use Gemini for a draft, replay individual captions, and approve your edits before export.
- **Style and export** bilingual captions with right-to-left Arabic and Urdu fonts. Save an SRT file or render a vertical, square, or widescreen MP4 up to 1080p.

## Quick start

1. Open the latest release and download the Windows x64 setup file. A matching SHA-256 checksum is listed alongside it. [Latest release](https://github.com/Himmy504/Athar-Studio-Releases/releases/latest)
2. Run setup with internet access. It downloads and verifies the media tools Athar Studio uses. The beta installer is unsigned.
3. Open Athar Studio, import a recording, and select the excerpt you want to caption. For Offline Whisper, download a speech model in **Models**.

## Set up Groq and Gemini

1. For online Arabic transcription, create a Groq API key. [Groq API keys](https://console.groq.com/keys)
2. For translation drafts, create a Gemini API key. [Gemini API keys](https://aistudio.google.com/apikey)
3. Open **API keys** in the Athar Studio toolbar. Paste and save each key under its provider. Windows stores the keys in Credential Manager.

## بالعربية · اردو

<p dir="rtl" lang="ar">أثر ستوديو محرّر فيديو لويندوز لتفريغ المحاضرات العربية وإضافة الترجمة إليها ومراجعتها. يمكنك حفظ الترجمة بصيغة SRT أو تضمينها في فيديو MP4.</p>

<p dir="rtl" lang="ur">اثر اسٹوڈیو ونڈوز کے لیے عربی لیکچرز کو تحریری متن میں بدلنے، اردو ترجمہ بنانے اور سب ٹائٹلز میں ترمیم کرنے کا پروگرام ہے۔ آپ سب ٹائٹلز کو SRT فائل یا MP4 ویڈیو کی صورت میں محفوظ کر سکتے ہیں۔</p>

## Feedback

Include your Athar Studio version, Windows version, and steps to reproduce the issue when reporting a bug. [Report an issue](https://github.com/Himmy504/Athar-Studio-Releases/issues) · [Third-party notices and sources](THIRD-PARTY.md)
