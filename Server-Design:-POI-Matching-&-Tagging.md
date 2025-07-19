
# 📡 Server Design: POI Matching & OSM Tagging

> This document outlines the backend logic for matching Points of Interest (POIs) from user-generated travel data and tagging them with OSM metadata for intelligent search and recommendations.

---

## 1. 🎯 Overview

The server is responsible for two main functionalities:

1. **POI Matching:** Recommending candidate POIs based on user-provided metadata (location, image tags, optional voice memo).
2. **OSM Tagging & Storage:** Generating appropriate OSM tags for the selected POI using GPT API and storing enriched metadata in the POI database.

✅ **Note:** The system does **not** transfer actual photos to the server. Only metadata (GPS, tags, etc.) is transmitted.  
✅ GPT API is called from the server only **after** the user confirms the POI.  
✅ POI matching and recommendation are based on a **custom OSM-based POI DB** (PostgreSQL + PostGIS).

---

## 2. 🔁 End-to-End Flow (5 Steps)

1. **User Device → Metadata Extraction**
   - Extract GPS, image tags (via CLIP), and optionally voice memo (via Whisper).
   - Send `[center GPS + image tags + (optional) voice text]` to the server.

2. **Server → Candidate POI Search**
   - PostGIS query retrieves POIs within 500m of the provided location.
   - Textual metadata (tags + voice) is embedded and compared via cosine similarity.
   - Top-N POIs are returned based on score = similarity × 0.7 + proximity × 0.3

3. **User → POI Selection**
   - User selects the most appropriate POI from recommended list.

4. **Server → GPT API for Tagging**
   - Send the confirmed POI info (name, GPS, user tags, voice, photo description) to GPT.
   - GPT returns OSM-compliant key-value tags.

5. **Server → POI DB Update**
   - Save all metadata: POI name, location, tags, image references, description, user input, etc.

---

## 3. 📦 System Diagram

```
[User Device]
   |
   |-- Metadata (GPS, Tags, Voice) -->
   |
[Server]
   ├─▶ POI Search (PostGIS)
   ├─▶ Similarity Ranking (SBERT)
   └─▶ Return Top-N Candidates
         ↓
      [User Selection]
         ↓
[Server]
   ├─▶ GPT API (OSM Tagging)
   └─▶ DB Save (POI + Tags)
```

---

## 4. 🧠 Candidate POI Search (SQL + Embedding)

```sql
-- Step 1: Spatial query for POIs within 500 meters
SELECT *, ST_Distance(geom::geography, ST_MakePoint(:lng, :lat)::geography) AS dist
FROM poi
WHERE ST_DWithin(geom::geography, ST_MakePoint(:lng, :lat)::geography, 500);
```

- **Step 2:** Combine user’s image tags + voice text into a single text blob.
- **Step 3:** Embed using Sentence-BERT, compare with POI description embeddings using cosine similarity.

---

## 5. 🏷 GPT-based OSM Tagging

- **Model:** `gpt-3.5-turbo-1106` (cost-effective) or `gpt-4`
- **Input:**
  - POI name + GPS
  - User’s image tag list
  - Voice memo (optional)
  - Representative photo description (optional)
- **Output:**
  - OSM-style tags (e.g., `tourism=viewpoint`, `natural=cliff`)
- **Example:**
```json
{
  "poi_id": "poi_12345",
  "name": "Dongbaek Viewpoint",
  "location": [35.156, 129.152],
  "photo_ids": ["img_301", "img_302"],
  "tags": {
    "tourism": "viewpoint",
    "natural": "cliff"
  },
  "description": "A scenic cliffside viewpoint overlooking the East Sea.",
  "user_inputs": {
    "image_tags": ["viewpoint", "ocean", "sunset", "cliff"],
    "audio_text": "The sea breeze was refreshing and the sunset was beautiful."
  }
}
```

---

## 6. 🧰 Tech Stack

| Area              | Technology                      |
|-------------------|----------------------------------|
| Image Tagging     | CLIP (on-device)                |
| Voice Recognition | Whisper (on-device)             |
| Embedding         | Sentence-BERT + FAISS           |
| GPT Tagging       | OpenAI GPT-3.5/4 (server-side)  |
| POI Search        | PostgreSQL + PostGIS            |
| DB Storage        | JSON-based POI objects          |

---

## 7. 💡 Why Use OSM Tags?

- OSM tags allow **structured metadata** to describe locations.
- Enables:
  - 📌 **Search**: e.g., `tourism=viewpoint` in Seoul
  - 🧭 **Filtering**: only places tagged as `natural=beach`, `leisure=trail`
  - 🔍 **Q&A**: “Show me places with traditional architecture” → `building=traditional`
  - 💬 **Recommendations**: based on user tag affinity (e.g., “You often visit `cafe` + `historic` places”)

---

## ✅ Summary

- 💾 No photo transfer, only metadata used
- 📍 Smart POI recommendation based on spatial & semantic similarity
- 🧠 GPT auto-tagging enriches DB with searchable, structured content
- 🧭 Scalable foundation for map-based discovery and travel curation

