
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

This section describes how the server identifies candidate POIs (Points of Interest) for a given user-uploaded photo cluster and performs semantic matching using textual embeddings.



###  📍 Step 1: Candidate POI Retrieval (PostGIS)

The server first retrieves a list of POIs within a fixed radius of the cluster's GPS center.

**Query Example (500m radius):**
```sql
SELECT *, ST_Distance(geom::geography, ST_MakePoint(:lng, :lat)::geography) AS dist
FROM poi
WHERE ST_DWithin(geom::geography, ST_MakePoint(:lng, :lat)::geography, 500);
```

- `:lng, :lat`: The center coordinates of the photo cluster.
- `geom`: PostGIS geometry field storing each POI's location.

---

###  🧠 Step 2: Semantic Similarity via Embedding

The user’s input is embedded using Sentence-BERT (SBERT). This includes:

| Input Element        | Description |
|----------------------|-------------|
| 🏷 Image Tags         | Extracted via CLIP from user photos (e.g., “sunset”, “palace”, “cafe”) |
| 🎤 Voice Transcript (optional) | Transcribed by Whisper if available |
| 🧩 Concatenation      | Tags and text are merged into a single string before embedding |

**Example:**  
`"palace, tradition, blue roof. The place felt grand and historic."`

---

### POI Text Embedding

Each POI in the database stores precomputed metadata, such as:

- `poi.name`: Name of the POI
- `poi.description`: Natural language description
- `poi.tags`: Stored OSM key-value tags (e.g., `tourism=viewpoint`)

These fields are concatenated and embedded during database construction:

**Example:**  
`"Gyeongbokgung Palace. Historic site from the Joseon dynasty. tourism=attraction, building=palace"`

---

### Cosine Similarity Calculation

The cosine similarity between the user's embedding and each candidate POI's embedding is computed.

---

###  🧮 Step 3: Final Scoring & Top-N Selection

Each candidate POI is scored based on:

```
score = (cosine_similarity × 0.7) + (proximity_score × 0.3)
```

- **Cosine Similarity**: Between user input and POI metadata
- **Proximity Score**: Inversely scaled by distance (e.g., closer = higher score)

The top N POIs are returned for user selection.

---

## ✅ Output Example

```json
[
  {
    "poi_id": "poi_04592",
    "name": "Gyeongbokgung Palace",
    "distance_m": 180,
    "similarity": 0.88,
    "tags": {
      "tourism": "attraction",
      "building": "palace",
      "historic": "yes"
    }
  },
  {
    "poi_id": "poi_04593",
    "name": "Hanok Village Entrance",
    "distance_m": 210,
    "similarity": 0.82,
    "tags": {
      "building": "traditional",
      "shop": "souvenir"
    }
  }
]
```

---

## 💡 Notes

- POI embeddings are **precomputed** and stored in a FAISS index for efficient retrieval.
- New POIs can be periodically re-embedded as the DB grows or descriptions are updated.
- This method supports multilingual queries and natural descriptions.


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

