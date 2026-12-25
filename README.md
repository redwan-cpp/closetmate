# ClosetMate

**A wardrobe app that knows your clothes, the weather and the occasion.**

Photograph what you own, and ClosetMate cleans up the picture, works out what the garment is and suggests outfits from your own closet. It understands South Asian, Middle Eastern, East Asian and Western clothing, not only Western basics.

Built as a junior design project in Computer Science and Engineering at North South University.

## What it does

| | |
|---|---|
| **Digital closet** | Take a photo, and the app removes the background and files the item by type, color and pattern. |
| **Outfit suggestions** | Combinations are scored on color harmony, weather and cultural fit for the occasion. |
| **AI stylist** | Ask for advice in a chat and get outfits from your own wardrobe. |
| **Skin tone matching** | Finds your tone and undertone from a photo and suggests colors that suit you. |
| **Wear history** | Keeps track of what you wore and when. |

## How it works

```mermaid
flowchart LR
    A[Photo from the app] --> B[Background removal]
    A --> D[Garment recognition]
    B --> E[(Wardrobe)]
    D --> E
    E --> F[Outfit rules and scoring]
    W[Live weather] --> F
    F --> G[Suggested outfits]
```

**Recognition** uses GPT-4o mini first. If that fails, shape analysis in OpenCV and Gemini take over.

**Recommendations** start from fixed rules about which garments go together. For example, a saree is a complete outfit, so it is never paired with trousers.

## Built with

| Part | Tools |
|---|---|
| Mobile app | React Native 0.81, Expo 54, TypeScript, NativeWind |
| Backend | Python, FastAPI, SQLAlchemy |
| Vision | GPT-4o mini, Gemini, OpenCV, rembg |
| Data | PostgreSQL, with Open-Meteo for weather |

## Quick start

You need Python 3.10+, Node.js 18+, a PostgreSQL database, the Expo Go app on your phone, and API keys for Gemini and OpenAI.

**Backend:**

```bash
cd closetmate-ai
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env    # then add your API keys and DATABASE_URL
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

**App**, in a second terminal:

```bash
cd closetmate
npm install
npx expo start
```

Scan the QR code with Expo Go. For Windows commands, connecting a phone and fixing common problems, see the [installation guide](INSTALL.md).

## Project layout

| Path | What it does |
|---|---|
| `closetmate/` | The mobile app |
| `closetmate-ai/routers/` | API endpoints |
| `closetmate-ai/services/` | Image processing, classification, weather and outfit logic |

**Known limit:** the Explore feed shows sample content for now.
