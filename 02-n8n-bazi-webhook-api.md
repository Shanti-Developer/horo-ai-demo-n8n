# How to Use Our n8n BaZi Webhook API

> This is the wrapper API we built on top of FreeAstroAPI using n8n.  
> It calls FreeAstroAPI, feeds the result to an AI agent (Gemini 2.0 Flash), and returns a structured Thai-language analysis.

---

## Endpoint

```
POST https://n8n-dev.shantilink.com/webhook/freeastro-bazi
```

No API key required to call this webhook — the FreeAstroAPI key is handled server-side inside n8n.

---

## Pipeline (what happens inside)

```
Your Request (birth data)
  → n8n Webhook trigger
  → FreeAstroAPI /api/v1/chinese/bazi  (raw chart calculation)
  → AI Agent — Gemini 2.0 Flash via OpenRouter  (Thai analysis)
  → Build Response (Code node — parse + clean)
  → Response back to you
```

---

## Request

### Headers

```http
Content-Type: application/json
```

### Body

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

### Fields

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `year` | number | ✅ | — | Birth year |
| `month` | number | ✅ | — | 1–12 |
| `day` | number | ✅ | — | 1–31 |
| `hour` | number | ✅ | — | 0–23 (24hr) |
| `minute` | number | ✅ | — | 0–59 |
| `lat` | number | ✅ | — | Latitude decimal |
| `lng` | number | ✅ | — | Longitude decimal |
| `city` | string | ✅ | — | City name (label only) |
| `sex` | string | optional | `"M"` | `"M"` or `"F"` |
| `time_standard` | string | optional | `"civil"` | `civil` / `true_solar` / `true_solar_absolute` |
| `include_pinyin` | boolean | optional | `true` | Romanized Chinese pronunciation |
| `include_stars` | boolean | optional | `true` | Auspicious/inauspicious stars |
| `include_interactions` | boolean | optional | `true` | Clashes, combos, harms, punishments |
| `include_professional` | boolean | optional | `true` | DM strength, structure, Yong Shen |

---

## Response

```json
{
  "output": {
    "summary": {
      "day_master": "庚 (Geng) ธาตุโลหะหยาง",
      "chart_overview": "ดวงนี้มีธาตุโลหะเป็นธาตุหลัก...",
      "pillars": {
        "year":  "庚午 (โลหะหยาง - ม้า) ตรงกับมิตรสหาย...",
        "month": "辛巳 (โลหะหยิน - งู) เป็นตัวแทนเส้นทางอาชีพ...",
        "day":   "庚辰 (โลหะหยาง - มังกร) แสดงถึงตัวตนหลัก...",
        "hour":  "辛巳 (โลหะหยิน - งู) แสดงความมุ่งมั่น..."
      },
      "element_balance": "ธาตุโลหะเป็นธาตุเด่นสูงสุด...",
      "strengths": [
        "มุ่งมั่นและเด็ดเดี่ยวในเป้าหมาย",
        "มีความเป็นผู้นำ",
        "ปรับตัวได้ดี"
      ],
      "challenges": [
        "ความอ่อนแอของธาตุโลหะ",
        "ความเสี่ยงทางการเงิน"
      ],
      "notable_stars": "ดาวบริวารสำคัญ ได้แก่...",
      "interactions": "มีความสามัคคีในทิศใต้...",
      "luck_cycle_now": "กำลังอยู่ในรอบดวงชะตา甲申 (ช่วงอายุ 28-37)...",
      "professional_analysis": "ตัวคุณเป็นธาตุโลหะที่อ่อนแอ...",
      "overall_advice": "ควรเสริมสร้างความมั่นคง..."
    },
    "language": "th"
  }
}
```

### Response Fields

| Path | Type | Description |
|---|---|---|
| `output.summary.day_master` | string | Day Master stem, element, polarity (Thai) |
| `output.summary.chart_overview` | string | 2–3 sentence chart overview (Thai) |
| `output.summary.pillars.year` | string | Year pillar — Gan Zhi + Ten God + meaning (Thai) |
| `output.summary.pillars.month` | string | Month pillar (Thai) |
| `output.summary.pillars.day` | string | Day pillar (Thai) |
| `output.summary.pillars.hour` | string | Hour pillar (Thai) |
| `output.summary.element_balance` | string | Dominant elements and life impact (Thai) |
| `output.summary.strengths` | string[] | 3 key strengths (Thai) |
| `output.summary.challenges` | string[] | 2 key challenges (Thai) |
| `output.summary.notable_stars` | string | Key auspicious/inauspicious stars (Thai) |
| `output.summary.interactions` | string | Key clashes, combinations, punishments (Thai) |
| `output.summary.luck_cycle_now` | string | Current Da Yun 10-year period (Thai) |
| `output.summary.professional_analysis` | string | DM strength, structure, Yong Shen, career (Thai) |
| `output.summary.overall_advice` | string | 2–3 sentence life advice (Thai) |
| `output.language` | string | Always `"th"` |

---

## Quick Test (curl)

```bash
curl -X POST "https://n8n-dev.shantilink.com/webhook/freeastro-bazi" \
  -H "Content-Type: application/json" \
  -d '{
    "year": 1990,
    "month": 5,
    "day": 15,
    "hour": 10,
    "minute": 30,
    "lat": 13.7563,
    "lng": 100.5018,
    "city": "Bangkok",
    "sex": "M",
    "time_standard": "civil"
  }'
```

---

## JavaScript (fetch)

```js
const response = await fetch('https://n8n-dev.shantilink.com/webhook/freeastro-bazi', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    year: 1990, month: 5, day: 15,
    hour: 10, minute: 30,
    lat: 13.7563, lng: 100.5018,
    city: 'Bangkok', sex: 'M',
    time_standard: 'civil'
  })
});

const data = await response.json();
const summary = data.output.summary;

console.log(summary.day_master);       // "庚 (Geng) ธาตุโลหะหยาง"
console.log(summary.overall_advice);   // Thai life advice
console.log(summary.strengths);        // ["...", "...", "..."]
```

---

## Python (requests)

```python
import requests

payload = {
    "year": 1990, "month": 5, "day": 15,
    "hour": 10, "minute": 30,
    "lat": 13.7563, "lng": 100.5018,
    "city": "Bangkok", "sex": "M",
    "time_standard": "civil"
}

res = requests.post(
    "https://n8n-dev.shantilink.com/webhook/freeastro-bazi",
    json=payload
)

data = res.json()
summary = data["output"]["summary"]

print(summary["day_master"])
print(summary["overall_advice"])
```

---

## n8n Workflow Details

| Property | Value |
|---|---|
| Workflow ID | `6u9PTk5xGJxbIGJh` |
| Workflow name | FreeAstroAPI - BaZi Chart Backend |
| n8n instance | https://n8n-dev.shantilink.com |
| AI model | `google/gemini-2.0-flash-001` via OpenRouter |
| Credential | OpenRouter — "N8N Dev" |
| Nodes | 6 (Webhook → HTTP Request → AI Agent → Build Response → Respond to Webhook) |

---

## Error Cases

| Scenario | Response |
|---|---|
| Missing required fields | `400` from FreeAstroAPI, AI still attempts analysis |
| Invalid birth data | AI returns partial or empty summary fields |
| API timeout (Render cold start) | May take 10–15s on first request — retry once |
| AI parse failure | `{ "raw": "...", "parse_error": "..." }` inside `output` |
