# Visual Assistant

Experimental voice-first workspace. Official A2UI v1 renderer, Gemini REST, browser speech recognition and speech synthesis, IndexedDB, Markdown export. No server.

## Run
npm install
npm run dev

## Deploy
Settings → Pages → Source → GitHub Actions. Run Deploy Pages workflow.

Enter a Gemini API key in the UI (memory only). Set a model available to your API project. This is a personal prototype: direct browser API calls expose the key to the browser environment; never ship a shared key or use sensitive data. Google receives prompts and context. Voice recognition may use browser vendor services. No continuous duplex Live API yet. Chart is a separate host visualization, not an A2UI catalog component. No cross-device sync or offline install manifest yet.
