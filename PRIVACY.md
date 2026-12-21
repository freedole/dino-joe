# Privacy Policy - Dino Joe - Desktop Pet

Last updated: 2026-12-21. Applies to Dino Joe 1.x for Windows (GitHub zip, winget and Microsoft Store versions).

**Short version: Dino Joe has no account, no ads, no telemetry and no analytics. The author receives no data from the app. Everything is stored on your computer. The app goes online only for the optional features listed below.**

## 1. Data stored on your computer

All data stays in one folder on your computer:

- Zip / winget version: `%AppData%\DinoJoe\`
- Microsoft Store version: `%LocalAppData%\Packages\freedole.DinoJoe-DesktopPet_h68yqtpd7x4rm\LocalCache\Roaming\DinoJoe\`

| File | What it holds |
|---|---|
| `settings.ini` | language, pet name, gender, personality, look, enabled joke packs, menu options |
| `state.txt`, `needs.txt`, `life.txt` | pet state: size, talkativeness, hunger, energy and other needs, life stage (egg, baby, juvenile, adult) |
| `achievements.ini` | unlocked achievements and simple counters (days used, jokes told, meals) |
| `profiles.txt`, `liked.txt`, `blocked.txt` | saved joke-pack profiles, jokes you liked or hid |
| `packs\` | joke packs you imported or downloaded from the catalog |
| `ai.cfg` | AI settings: chosen provider, endpoint URL, model name and your API key (see section 3) |
| `personality.txt` | the AI personality text (the instructions sent to the AI provider), which you can edit |
| `logs\` | error logs: technical error messages and the pet's last state, used only if you choose to report a problem |

**AI chat messages (your prompts and the AI replies) are never written to disk.** They are kept in memory only while the app runs (the last 10 messages, for context) and are gone when you close the app or use *Settings > AI > Clear conversation*.

**Deleting your data:** uninstall the app (the Store version removes its folder automatically), or delete the folder above. *Settings > AI > AI settings...* lets you remove the API key or turn AI off at any time.

## 2. Network connections

Dino Joe works fully offline. It makes network requests only in these cases:

| Feature | When | Where it connects | What is sent |
|---|---|---|---|
| **AI chat** (optional, inactive until you set it up) | only after you connect an AI provider and write a message, or press *Test* | the provider you chose (see section 3) | the AI personality text, your message and the last 10 messages of the current chat, plus your API key for authentication |
| **Joke pack catalog** | only when you open *Jokes > Download packs...* and choose packs | `raw.githubusercontent.com/freedole/dino-joe-packs` (GitHub) | a standard HTTPS request for the catalog list and the packs you selected. No identifiers, no personal data |
| **Update check** (zip / winget version only) | at most once a day | `api.github.com/repos/freedole/dino-joe/releases/latest` (GitHub) | a standard HTTPS request for the latest version number. No identifiers, no personal data. The Store version does not check: the Store updates it |
| **My song / links** | only when you click them | opens the YouTube video or GitHub page in your web browser | handled by your browser, not by Dino Joe |

Like any HTTPS request, GitHub and the AI provider can see your IP address. Dino Joe sends **no** usage statistics, crash reports or telemetry to the author or anyone else. Error logs never leave your computer unless you attach them to a report yourself.

## 3. AI providers

The AI chat is optional and inactive until you set it up. It works only after you choose a provider and, for cloud providers, enter your own API key (which is your consent to send chat content to that provider).

- **Cloud providers:** Groq, Google Gemini, OpenAI, Anthropic Claude, OpenRouter, or a custom OpenAI-compatible endpoint you enter. Your messages go **directly from your computer to the provider you chose**, never through the author. The provider processes and may retain them under **its own privacy policy and terms**, which you accept with that provider when you create your API key.
- **Ollama (local):** runs on your own computer (`localhost` by default). No API key is needed and chat content does not leave your computer, unless you point Ollama to a remote address yourself.
- **What the AI receives:** the AI personality text (pet name, gender, personality style and language, editable in *Settings > AI > Edit AI persona*), your message and up to the last 10 messages of the current chat. It does not receive your files, other settings, pet state or any other data from your computer.
- **API key:** stored only in `ai.cfg` on your computer, **encrypted with Windows DPAPI** (tied to your Windows user account), and sent only to the provider it belongs to. It is never sent to the author. If a pre-configured `defaults.ini` contains a key, it is encrypted on first run and removed from that file.
- **Purpose:** only to show the AI reply in the chat window or the pet's speech bubble.
- **Turning it off:** *Settings > AI > AI settings...*: uncheck *AI enabled* or remove the key. The offline joke and chat mode keeps working without any network connection.

## 4. Children

Dino Joe does not knowingly collect data from anyone, including children. The optional AI chat uses third-party services that have their own age requirements.

## 5. Changes and contact

Changes to this policy are published in this file, with the date at the top. History: https://github.com/freedole/dino-joe/commits/main/PRIVACY.md

Contact: Đorđe Kaurinović - https://cyber-security.ba - issues: https://github.com/freedole/dino-joe/issues

---

## Politika privatnosti (SR, ukratko)

**Dino Joe nema nalog, reklame, telemetriju ni analitiku. Autor ne dobija nikakve podatke iz aplikacije.**

- **Lokalno se čuvaju:** podešavanja, stanje ljubimca, dostignuća, paketi fora, AI podešavanja i logovi grešaka, u folderu iz odjeljka 1. AI razgovor se **ne upisuje na disk**: drži se samo u memoriji dok program radi (zadnjih 10 poruka). Brisanje: deinstaliraj aplikaciju ili obriši folder.
- **Na internet ide samo:**
  - opcioni AI razgovor, direktno ka servisu koji sam izabereš, tvojim ključem;
  - katalog paketa fora (GitHub), kad ga otvoriš;
  - provjera nove verzije (GitHub), jednom dnevno, samo u zip/winget verziji.
- **AI ključ:** čuva se lokalno, enkriptovan preko Windows DPAPI, i šalje se samo izabranom servisu. Ollama radi lokalno i razgovor ne napušta računar.
- **Kontakt:** https://cyber-security.ba
