# Decentralized-sentiment

This repo now includes a lightweight HTML chat UI that connects directly to a local Ollama server.

## Run locally

1. Start Ollama:

   ```bash
   ollama serve
   ```

2. Pull at least one model:

   ```bash
   ollama pull llama3.2:3b
   ```

3. Serve this directory and open the UI:

   ```bash
   python -m http.server 8000
   ```

4. Open `http://localhost:8000` in your browser and start chatting.

## Notes

- The UI calls Ollama HTTP endpoints directly:
  - `GET /api/tags`
  - `POST /api/chat` (streaming)
- If your Ollama instance runs on another host/port, update the URL field in the header.
