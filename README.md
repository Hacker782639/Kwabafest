# METAMIND — compact chat + Gemini repair

This update preserves the festival website's visual design and content. It only changes the chat panel sizing, shortens the chatbot copy, and repairs the Gemini request path.

## Android / Termux
1. Extract the ZIP.
2. Open the `metamind-mobile-fix` folder in Acode or Termux.
3. Copy `.env.example` to `.env` in this same folder.
4. Put your NEW Gemini API key after `GEMINI_API_KEY=`. Do not add quotes.
5. Keep `GEMINI_MODEL=gemini-3.5-flash`.
6. In Termux, enter this folder and run `npm start`.
7. Open `http://localhost:3000` in Chrome. Do not open `index.html` directly.
8. Visit `http://localhost:3000/api/health`; it should show `"configured":true` and `"model":"gemini-3.5-flash"`.

## What changed
- Mobile chat is now a compact floating panel (56vh, capped at 520px), not an 88vh full-screen sheet.
- Desktop remains a floating chat panel.
- Welcome and error messages are shorter.
- Uses Gemini 3.5 Flash (`gemini-3.5-flash`) by default.
- Removes custom temperature settings for better model compatibility.
- Improves conversation-history validation and streamed response handling.
- `/api/health` confirms whether the key was loaded; provider errors are mapped to short actionable messages.

A live Gemini response still requires a valid API key with Gemini API access and an internet connection. The key is not included in this ZIP.
