# How to Use FreeAstroAPI

> **Website:** https://www.freeastroapi.com  
> **Base URL:** `https://astro-api-1qnc.onrender.com`

---

## 1. Get Your API Key

1. Go to https://www.freeastroapi.com/pricing and choose a plan
2. After payment, go to https://www.freeastroapi.com/dashboard
3. Copy your API key from the **API Key** section

---

## 2. Authentication

Every request must include your API key in the request **header**:

```
x-api-key: YOUR_API_KEY
```

No Bearer token, no OAuth — just a single header.

---

## 3. All Available Endpoints

### Western Astrology

| Endpoint | Description |
|---|---|
| `POST /api/v1/western/natal` | Tropical natal chart (planets, houses, aspects) |
| `POST /api/v1/western/simple-signs` | Sun, Moon, Ascendant, Midheaven only |
| `POST /api/v1/western/transits` | Current sky vs natal chart |
| `POST /api/v1/western/solar-return` | Annual birthday chart |
| `POST /api/v1/western/synastrycards` | Relationship compatibility |
| `POST /api/v1/western/daily-personal` | Daily personal horoscope |
| `POST /api/v1/western/couples-horoscope` | Daily relationship forecast |
| `GET  /api/v1/western/chart-svg` | SVG chart wheel visualization |

### Vedic Astrology

| Endpoint | Description |
|---|---|
| `POST /api/v1/vedic/chart` | Sidereal natal chart |
| `POST /api/v1/vedic/calculate` | All-in-one Vedic calculation |
| `POST /api/v1/vedic/dasha` | Vimshottari Dasha planetary periods |
| `POST /api/v1/vedic/yogas` | Yoga (planetary combination) detection |
| `POST /api/v1/vedic/strength` | Shadbala & Ashtakavarga strength |
| `POST /api/v1/vedic/vargas` | Divisional charts (D1, D9, D10...) |
| `POST /api/v1/vedic/panchang` | Daily almanac |
| `POST /api/v1/vedic/match` | Compatibility from birth data |
| `POST /api/v1/vedic/compatibility` | Kuta matching (manual Nakshatra input) |

### Chinese Astrology

| Endpoint | Description |
|---|---|
| `POST /api/v1/chinese/bazi` | BaZi Four Pillars of Destiny — full chart |
| `POST /api/v1/chinese/flow` | BaZi Flow — annual/monthly timing |
| `GET  /api/v1/chinese/today` | Today's current pillars |
| `GET  /api/v1/chinese/dictionary` | ID mappings for interactions and stars |

### Utilities (Free — no API key needed)

| Endpoint | Description |
|---|---|
| `GET  /api/v1/geo/search?q=Bangkok` | City autocomplete search |
| `POST /api/v1/utilities/moon-phase` | Moon phase data + SVG visual |

---

## 4. BaZi Endpoint — Full Reference

**URL:** `POST https://astro-api-1qnc.onrender.com/api/v1/chinese/bazi`

### Request Headers

```http
Content-Type: application/json
x-api-key: YOUR_API_KEY
```

### Request Body

```json
{
  "year": 1990,
  "month": 5,
  "day": 15,
  "hour": 10,
  "minute": 30,
  "lat": 13.7563,
  "lng": 100.5018,
  "city": "Bangkok",
  "sex": "M",
  "time_standard": "civil",
  "include_pinyin": true,
  "include_stars": true,
  "include_interactions": true,
  "include_professional": true
}
```

### Request Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `year` | number | ✅ | Birth year |
| `month` | number | ✅ | Birth month (1–12) |
| `day` | number | ✅ | Birth day (1–31) |
| `hour` | number | ✅ | Birth hour (0–23) |
| `minute` | number | ✅ | Birth minute (0–59) |
| `lat` | number | ✅ | Latitude (e.g. 13.7563) |
| `lng` | number | ✅ | Longitude (e.g. 100.5018) |
| `city` | string | ✅ | City name (for reference) |
| `sex` | string | ✅ | `"M"` or `"F"` |
| `time_standard` | string | optional | See below. Default: `"civil"` |
| `include_pinyin` | boolean | optional | Include romanization of Chinese chars |
| `include_stars` | boolean | optional | Include auspicious/inauspicious stars |
| `include_interactions` | boolean | optional | Include clashes, combos, harms, punishments |
| `include_professional` | boolean | optional | Include DM strength, structure, Yong Shen |

### Time Standard Options

| Value | Description | Use When |
|---|---|---|
| `civil` | Raw local clock time | Modern births, matching apps like BaZi-Calculator |
| `true_solar` | Longitude-adjusted solar time | Large countries (China, USA, Thailand) |
| `true_solar_absolute` | Pure astronomical sundial time | Maximum technical precision |

> **Tip:** Use `true_solar` for most cases in large countries. Use `civil` to match popular BaZi apps.

### Response Fields

```json
{
  "day_master": {
    "stem": "庚",
    "pinyin": "gēng",
    "info": { "name": "Geng", "element": "Metal", "polarity": "Yang" }
  },
  "pillars": [
    {
      "label": "year",
      "gan": "庚", "zhi": "午",
      "gan_zhi": "庚午",
      "gan_pinyin": "gēng", "zhi_pinyin": "wǔ",
      "ten_gods": { "stem": "Friend", "hidden": [...] },
      "life_stage": { "name": "Bath", "chinese": "沐浴" },
      "nayin": "路旁土",
      "hidden_stems": ["丁", "己"],
      "interpretation": "..."
    }
    // + month, day, hour pillars
  ],
  "stars": [
    { "name": "Tian Yi Nobleman", "name_zh": "天乙贵人", "pillar": "day", "description": "..." }
  ],
  "interactions": [
    { "type": "Branch Clash", "pillars": ["month", "hour"], "branches": ["巳", "亥"], "interpretation": "..." }
  ],
  "xun_kong": { "day_pillar_void": ["辰", "巳"] },
  "professional": {
    "dm_strength": "Weak",
    "dm_strength_score": 0.38,
    "structure": "7 Killings Structure",
    "yong_shen_candidates": ["Earth", "Metal"],
    "interpretation": "..."
  },
  "luck_cycle": {
    "start_age_years": 4,
    "pillars": [
      { "start_age": 4, "start_year": 1994, "end_age": 14, "gan_zhi": "壬午" }
    ]
  },
  "elements": {
    "points": { "Wood": 10, "Fire": 75, "Earth": 20, "Metal": 45, "Water": 5 }
  },
  "metadata": { "engine_version": "1.3.0", "ruleset": "Standard Traditional" }
}
```

---

## 5. Timezone & LMT Notes

- **Always send `lat` + `lng`** — city names alone are ambiguous
- For pre-standardization births (before 1883 in USA, 1880 in UK, 1906 in India), the API automatically uses **Local Mean Time (LMT)** instead of standard timezone
- A 1-hour timezone error shifts the Ascendant ~15° — potentially the wrong Rising Sign

---

## 6. Quick Start (curl)

```bash
curl -X POST "https://astro-api-1qnc.onrender.com/api/v1/chinese/bazi" \
  -H "Content-Type: application/json" \
  -H "x-api-key: YOUR_API_KEY" \
  -d '{
    "year": 1990, "month": 5, "day": 15,
    "hour": 10, "minute": 30,
    "lat": 13.7563, "lng": 100.5018,
    "city": "Bangkok", "sex": "M",
    "time_standard": "civil",
    "include_pinyin": true,
    "include_stars": true,
    "include_interactions": true,
    "include_professional": true
  }'
```

---

## 7. Rate Limits & Errors

Rate limit headers are returned on every response:

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 99
X-RateLimit-Reset: 1709000000
```

| HTTP Status | Meaning |
|---|---|
| `200` | Success |
| `400` | Bad request — check your JSON fields |
| `401` | Invalid or missing `x-api-key` |
| `429` | Rate limit exceeded |
| `500` | Server error — retry after a moment |
