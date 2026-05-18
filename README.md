# LiveKit SDK Example

Esempio di agente AI vocale con LiveKit Agents, Gemini Live API e VAD Silero.

L'agente:

- si collega a una room LiveKit;
- usa `gemini-2.5-flash-native-audio-preview-12-2025` come modello realtime;
- usa Silero per il voice activity detection;
- accetta input video dalla room;
- saluta l'utente quando entra nella sessione.

## Prerequisiti

- Python `>=3.14`
- `uv`
- Un progetto LiveKit con:
  - `LIVEKIT_URL`
  - `LIVEKIT_API_KEY`
  - `LIVEKIT_API_SECRET`
- Una chiave Google AI Studio/Gemini:
  - `GOOGLE_API_KEY`

## Installazione

Da PowerShell, entra nella cartella del progetto:

```powershell
cd "C:\Users\dani_\Desktop\Università\Stage\Agenti AI\LivekitSDKExample"
```

Installa o sincronizza le dipendenze:

```powershell
uv sync
```

## Creazione del file `.env`

Sempre da PowerShell, prima entra nella cartella del progetto:

```powershell
cd "C:\Users\dani_\Desktop\Università\Stage\Agenti AI\LivekitSDKExample"
```

Poi crea il file `.env`:

```powershell
@"
LIVEKIT_URL=wss://TUO-PROGETTO.livekit.cloud
LIVEKIT_API_KEY=la_tua_livekit_api_key
LIVEKIT_API_SECRET=la_tua_livekit_api_secret
GOOGLE_API_KEY=la_tua_google_api_key
"@ | Set-Content -Path .env
```

Se il file `.env` esiste gia, puoi aprirlo e modificare i valori:

```powershell
notepad .env
```

Esempio finale:

```env
LIVEKIT_URL=wss://example-project.livekit.cloud
LIVEKIT_API_KEY=APIxxxxxxxxxxxx
LIVEKIT_API_SECRET=xxxxxxxxxxxxxxxxxxxxxxxx
GOOGLE_API_KEY=AIza...
```

## Avvio dell'agente

Per avviare l'agente in modalita console:

```powershell
uv run python main.py console
```

Oppure usando direttamente l'ambiente virtuale:

```powershell
.\.venv\Scripts\python.exe main.py console
```

## File principali

- `main.py`: definisce agente, modello Gemini realtime, VAD Silero e sessione LiveKit.
- `pyproject.toml`: contiene le dipendenze del progetto.
- `.env`: contiene le chiavi e gli URL necessari. Non va condiviso o caricato su Git.

## Problemi comuni

### `ModuleNotFoundError: No module named 'livekit.plugins'`

Esegui:

```powershell
uv sync
```

Il progetto richiede i plugin LiveKit:

```toml
livekit-agents[google,silero]
```

### `generate_reply timed out waiting for generation_created event`

Controlla che:

- `GOOGLE_API_KEY` sia valida;
- il modello configurato in `main.py` sia disponibile;
- `LIVEKIT_URL`, `LIVEKIT_API_KEY` e `LIVEKIT_API_SECRET` siano corretti;
- l'agente sia avviato con `console` o collegato a una room LiveKit valida.
