# Storm Track API

API em FastAPI com previsão do tempo, dados marítimos (Open-Meteo), geocoding (Nominatim) e fase da lua (astral).
O `current` da previsão inclui temperatura, sensação térmica (`apparent_temperature`), código do tempo e vento.
Front: https://storm-tracker-view.vercel.app/

## Rodar local

Requer Python 3.12 (a mesma versão do Dockerfile). Não precisa de chave de API nem de conta GCP.

```bash
python -m venv .venv
source .venv/bin/activate      # Windows (PowerShell): .venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Crie um arquivo `.env` na raiz:

```env
OPEN_METEO_BASE_URL=https://api.open-meteo.com/v1
OPEN_METEO_MARINE_URL=https://marine-api.open-meteo.com/v1
NOMINATIM_URL=https://nominatim.openstreetmap.org/search
NOMINATIM_USER_AGENT=storm-track-app
```

Opcionais: `CORS_ORIGINS` (lista JSON, padrão `["*"]`) e `RATE_LIMIT_DEFAULT` (padrão `30/minute`).

```bash
uvicorn app.main:app --reload --port 8000
```

Documentação interativa: http://localhost:8000/docs

Para conferir se está funcionando: http://localhost:8000/weather/forecast?lat=-26.30&lon=-48.85 (Joinville).

Se aparecer `No module named 'uvicorn'`, use `python -m uvicorn app.main:app --reload --port 8000`.

## Rotas

| Rota | Parâmetros |
|---|---|
| `GET /health` | |
| `GET /weather/geocode` | `name` |
| `GET /weather/forecast` | `lat`, `lon` |
| `GET /weather/marine` | `lat`, `lon` |
| `GET /weather/moon-phase` | `target_date` (opcional, YYYY-MM-DD) |

## Testes

```bash
python -m unittest
```

## Deploy

Push na `main` publica no Cloud Run (`storm-track-api`, `southamerica-east1`) via GitHub Actions. Requer o secret `GCP_SA_KEY`.