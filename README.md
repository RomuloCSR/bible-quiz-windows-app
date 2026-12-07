# Bible Quiz – Windows Computer App

A free Bible quiz for your Windows computer: 1,338 questions from the 66 books of the Bible.

## 🪟 [DOWNLOAD FOR WINDOWS (click here)](https://github.com/RomuloCSR/bible-quiz-windows-app/releases/latest/download/BibleQuiz-Windows.zip)

**Free • No ads • Works without internet • No installation • Always the newest version**

**Share it:** copy this link and send it:

```
https://github.com/RomuloCSR/bible-quiz-windows-app/releases/latest/download/BibleQuiz-Windows.zip
```

---

## How to use (no installation)

1. Click **DOWNLOAD FOR WINDOWS** above. The file `BibleQuiz-Windows.zip` is downloaded.
2. In the *Downloads* folder, right-click the file → **Extract All...** → **Extract**.
3. Open the `BibleQuiz` folder and **double-click** `BibleQuiz.exe`.

> If you see the blue screen **"Windows protected your PC"**, click **More info** and then **Run anyway**.

### To carry it on a USB drive

Copy the whole `BibleQuiz` folder to the USB drive. On any computer with Windows, open the folder and double-click `BibleQuiz.exe`.
Keep `BibleQuiz.exe`, `WebView2Loader.dll` and the `ui` folder together in the same folder; without them the app does not open.

### Is it safe? (about "Windows protected your PC")

Yes. Windows shows this warning for any new program that is not signed with a paid certificate or sold in the Microsoft Store.

* The app is free and is not sold in a store. That is the only reason for the warning.
* It works without internet and collects no data.
* All the code is open on this page, so anyone can check it.

### Needs

* **Windows 11** or an updated **Windows 10** (64-bit).
* **Microsoft Edge WebView2 Runtime**, which already comes with updated Windows 10 and 11. If it is missing, the app tells you.

---

## What the app does

* **1,338 questions** from the 66 books of the Bible.
* Play **All**, **Old Testament**, **New Testament** or **by book**.
* **3 answers** and one is right. If you are unsure, the **hint** shows the verse.
* After you answer, read the **verse** and the **lesson**.
* **Final score** at the end of each round and a next challenge, always a little bigger.
* Questions are drawn **without repeats**, and your progress is saved on the computer.
* **4 colors** and **light or dark** mode.
* **Recommend the app** button copies the invitation to paste in WhatsApp or email.
* **Bible text:** WEB, a public domain Bible in modern English ([ebible.org](https://ebible.org/)).
* **Free, no ads, no sign-up, no data collected, and it works without internet.**

## Links

* **Play online:** [biblialivre.app.br/bible-quiz](https://www.biblialivre.app.br/bible-quiz/)
* **Bible Quiz for Android phones:** [bible-quiz-android-app-apk](https://github.com/RomuloCSR/bible-quiz-android-app-apk)
* **Bible Quiz for Linux:** [bible-quiz-linux-app](https://github.com/RomuloCSR/bible-quiz-linux-app)

**Found an error?** Please report it only in the [Issues](https://github.com/RomuloCSR/bible-quiz-windows-app/issues) tab. Write the book, the question and what is wrong.

**Voluntary donations to the ministry via PayPal:** rocosari@gmail.com

---

## For developers

Everything the app needs is in this repository; nothing is read from other folders.

| Folder / file | What it is |
|---|---|
| `ui/` | the quiz screen (HTML, CSS and JavaScript); `ui/dados/perguntas.js` is generated, do not edit it by hand |
| `windows/src/app.cpp` | the Windows window (WebView2) that opens `ui/index.html` |
| `windows/kit/` | Microsoft WebView2 SDK files (`WebView2.h` and `WebView2Loader.dll`) |
| `windows/compilar.ps1` / `windows/empacotar.ps1` | build `BibleQuiz.exe` / make `release-1.1\BibleQuiz-Windows.zip` |
| `windows/capturar-janela.ps1` / `windows/testar-indicar.ps1` | test: screenshot of the real window / test of "Recommend the app" |
| `dados/perguntas-en/` | the questions, one JSON file per book (01-GEN to 66-REV) |
| `dados/site/` | `livros.js` (book names) and `todas.js` (verse reference and text), copied from the site |
| `ferramentas/gerar_dados.py` / `ferramentas/conferir_dados.py` | make / check `ui/dados/perguntas.js` from `dados/` |
| `ferramentas/gerar-icones.ps1` | makes `windows/src/quiz.ico` from `ui/imagens/icone.png` |
| `ferramentas/testes.ps1` | all tests: question draw, Edge screenshots, the real app, forbidden words |

**Build and check** (PowerShell, in the repository root; needs GCC / MinGW-w64 with `g++` and `windres`, and WSL with Python 3 for the data):

```powershell
wsl -e sh -c "python3 -B ferramentas/gerar_dados.py && python3 -B ferramentas/conferir_dados.py"
powershell -ExecutionPolicy Bypass -File windows\compilar.ps1
powershell -ExecutionPolicy Bypass -File windows\empacotar.ps1
powershell -ExecutionPolicy Bypass -File ferramentas\testes.ps1
```

The check must say `RESULTADO: OK, iguais`. The zip goes to `release-1.1\BibleQuiz-Windows.zip` and the screenshots to
`release-1.1\_capturas\` (both outside git). The app keeps its data in `%LOCALAPPDATA%\BibleQuiz`.

## License

The code and the questions are under the [GNU GPL v3](LICENSE). The Bible verses come from a public domain text.
