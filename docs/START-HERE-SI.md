# ANJANA AI V12.0 — ආරම්භක මාර්ගෝපදේශය

මෙය V12.0 Stabilization Branch එක සඳහා වූ මාර්ගෝපදේශයයි. පවතින `main`, පැරණි feature සහ backup branches ආරක්ෂා කර ඇත. මෙම branch එක ස්වයංක්‍රීයව main වෙත merge කිරීමක් හෝ production deploy කිරීමක් සිදු නොවේ.

## 1. අවශ්‍යතා

- Node.js 20 හෝ ඉහළ අනුවාදයක් සහ npm
- Windows පරිගණකයක් හෝ Node.js සහාය ඇති hosting සේවාවක්
- Hybrid AI සඳහා Gemini සහ OpenAI ගිණුම්/API අවසර
- Local AI අවශ්‍ය නම් Ollama සහ `OLLAMA_MODEL` ලෙස තෝරාගත් model එක
- LiveAvatar භාවිතයට අදාළ ගිණුම, avatar ID සහ server-side API key

## 2. ස්ථාපනය

1. Repository එකේ `v12.0-stabilization` branch එක ලබාගන්න.
2. Project folder එකේ Terminal / PowerShell විවෘත කරන්න.
3. `npm install` ක්‍රියාත්මක කරන්න.
4. `.env.example` ගොනුව `.env` ලෙස පිටපත් කරන්න.
5. `.env` තුළ ඔබගේම API credentials සහ සැකසුම් ඇතුළත් කරන්න.
6. `npm test` ක්‍රියාත්මක කරන්න.
7. පරීක්ෂණ සමත් නම් `npm start` ක්‍රියාත්මක කරන්න.
8. Browser එකෙන් `http://localhost:3000` විවෘත කරන්න.

## 3. Hybrid AI සැකසුම

```env
AI_PROVIDER=hybrid
GEMINI_API_KEY=ඔබගේ_GEMINI_API_KEY
GEMINI_MODEL=ඔබගේ_ගිණුමට_අවසර_ඇති_GEMINI_MODEL
OPENAI_API_KEY=ඔබගේ_OPENAI_API_KEY
OPENAI_BASE_URL=https://api.openai.com/v1
OPENAI_MODEL=ඔබගේ_ගිණුමට_අවසර_ඇති_OPENAI_MODEL
OLLAMA_BASE_URL=http://127.0.0.1:11434
OLLAMA_MODEL=qwen2.5:3b
```

Hybrid අනුපිළිවෙළ Gemini → OpenAI → Ollama වේ. API key එකක් සකසා තිබීම පමණක් සාර්ථක සම්බන්ධතාවක් බව තහවුරු නොකරයි. Application diagnostics භාවිතයෙන් සැබෑ සම්බන්ධතාව පරීක්ෂා කරන්න.

## 4. Memory සහ Encryption

`BRAIN_ENCRYPTION_KEY` සඳහා දිගු, අහඹු රහස් අගයක් hosting environment එකේ සකසන්න. එම අගය GitHub වෙත commit නොකරන්න. එය නොමැති විට encrypted disk persistence ක්‍රියාත්මක නොවන අතර context එක process memory තුළ පමණක් පවතී. Encryption key එක ආරක්ෂිත ස්ථානයක backup කරගන්න; එය අහිමි වුවහොත් පෙර encrypted දත්ත කියවිය නොහැක.

## 5. LiveAvatar සහ Voice

`LIVEAVATAR_API_KEY`, ඔබගේ ගිණුමට අයත් `LIVEAVATAR_AVATAR_ID`, සහ අවශ්‍ය TTS credentials server environment එකේ පමණක් තබන්න. මුලින් sandbox/test සැකසුම භාවිත කරන්න. ගිණුම සහ avatar එක Live mode සඳහා අවසර ඇති බව තහවුරු කළ පසු පමණක් production mode සක්‍රිය කරන්න. භාවිතයට ගාස්තු හෝ credits වැය විය හැක.

## 6. Render / Hosting

- දැනට පවතින hosting service එක වෙනස් කිරීමට පෙර එහි settings සහ environment variables backup කරන්න.
- Build command: `npm install`
- Start command: `npm start`
- `DATA_DIR` සඳහා persistent storage අවශ්‍යද යන්න සහ encryption සැකසුම පරීක්ෂා කරන්න.
- API keys hosting environment secrets ලෙස පමණක් සකසන්න.
- Deploy කිරීමට පෙර tests සහ provider diagnostics සමත් විය යුතුය.
- මෙම stabilization branch එක production වෙත ස්වයංක්‍රීයව deploy නොකරන්න.

## 7. දැනට සම්පූර්ණ බව තහවුරු නොකළ කොටස්

Android native APK packaging, සැබෑ Android device validation, camera vision model processing, generative media, autonomous device/robot control සහ semantic long-term memory යන අංග වෙන වෙනම සංවර්ධනය කර පරීක්ෂා කළ යුතුය. UI එකක බොත්තමක් හෝ configuration එකක් තිබීම පමණින් feature එක සම්පූර්ණ බව අදහස් නොවේ.

## 8. ආරක්ෂක නීති

- API keys, passwords සහ tokens GitHub files, screenshots හෝ chat messages තුළ ඇතුළත් නොකරන්න.
- `main` branch එකට සෘජුව වෙනස්කම් නොකරන්න.
- වෙනස්කම් merge හෝ production deploy කිරීමට පෙර diff සහ test ප්‍රතිඵල පරීක්ෂා කරන්න.
