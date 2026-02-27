# How to Build a Web App with the BaZi AI API

> This guide walks you through building a frontend that calls our n8n BaZi webhook and displays the AI analysis. Reference implementation: `horo-ai-demo-n8n/index.html`

---

## Overview

```
User fills birth form
  → Frontend sends POST to n8n webhook
  → n8n returns AI-analysed BaZi summary (Thai)
  → Frontend renders structured result
```

---

## 1. The API Call

**Endpoint:** `POST https://n8n-dev.shantilink.com/webhook/freeastro-bazi`

### Minimum viable request

```js
const payload = {
  year:   1990,
  month:  5,
  day:    15,
  hour:   10,
  minute: 30,
  lat:    13.7563,
  lng:    100.5018,
  city:   "Bangkok",
  sex:    "M"
  // time_standard defaults to "civil"
};

const res  = await fetch('https://n8n-dev.shantilink.com/webhook/freeastro-bazi', {
  method:  'POST',
  headers: { 'Content-Type': 'application/json' },
  body:    JSON.stringify(payload)
});

const data = await res.json();
```

---

## 2. Reading the Response

The response shape is:

```
data
└── output
    └── summary
        ├── day_master          → string
        ├── chart_overview      → string
        ├── pillars
        │   ├── year            → string
        │   ├── month           → string
        │   ├── day             → string
        │   └── hour            → string
        ├── element_balance     → string
        ├── strengths           → string[]  (3 items)
        ├── challenges          → string[]  (2 items)
        ├── notable_stars       → string
        ├── interactions        → string
        ├── luck_cycle_now      → string
        ├── professional_analysis → string
        └── overall_advice      → string
```

### Accessing fields

```js
const summary = data.output.summary;

summary.day_master            // "庚 (Geng) ธาตุโลหะหยาง"
summary.chart_overview        // paragraph overview
summary.pillars.year          // year pillar description
summary.pillars.month         // month pillar description
summary.pillars.day           // day pillar description
summary.pillars.hour          // hour pillar description
summary.element_balance       // element balance analysis
summary.strengths             // ["strength 1", "strength 2", "strength 3"]
summary.challenges            // ["challenge 1", "challenge 2"]
summary.notable_stars         // key stars description
summary.interactions          // clashes & combos description
summary.luck_cycle_now        // current Da Yun period
summary.professional_analysis // career & life structure
summary.overall_advice        // final life advice
```

> **Defensive access:** Always use optional chaining `data?.output?.summary` to avoid crashes if the AI returns unexpected structure.

---

## 3. Input Form — Required Fields

Your form must collect:

| Field | Input Type | Validation |
|---|---|---|
| `year` | `number` | 1900–2100 |
| `month` | `number` | 1–12 |
| `day` | `number` | 1–31 |
| `hour` | `number` | 0–23 |
| `minute` | `number` | 0–59 |
| `lat` | `number` (decimal) | e.g. 13.7563 |
| `lng` | `number` (decimal) | e.g. 100.5018 |
| `city` | `text` | — |
| `sex` | `select` | `"M"` / `"F"` |
| `time_standard` | `select` | `civil` / `true_solar` / `true_solar_absolute` |

### Getting lat/lng from a city name

Use the free **City Search** endpoint (no API key needed):

```
GET https://astro-api-1qnc.onrender.com/api/v1/geo/search?q=Bangkok
```

Returns an array of city matches with `lat`, `lng`, `name`, `country`. Use this for an autocomplete city picker so the user doesn't have to enter coordinates manually.

```js
const cities = await fetch(
  `https://astro-api-1qnc.onrender.com/api/v1/geo/search?q=${encodeURIComponent(input)}`
).then(r => r.json());

// cities[0] = { name: "Bangkok", country: "TH", lat: 13.7563, lng: 100.5018 }
```

---

## 4. HTML Structure Pattern

```html
<!-- 1. Birth data form -->
<form id="bazi-form">
  <input type="number" id="year"   />
  <input type="number" id="month"  />
  <input type="number" id="day"    />
  <input type="number" id="hour"   />
  <input type="number" id="minute" />
  <input type="text"   id="city"   />
  <input type="hidden" id="lat"    />
  <input type="hidden" id="lng"    />
  <select id="sex">
    <option value="M">Male</option>
    <option value="F">Female</option>
  </select>
  <button type="button" onclick="callOracle()">Reveal Destiny</button>
</form>

<!-- 2. Loading state -->
<div id="loader" style="display:none">Loading...</div>

<!-- 3. Error display -->
<div id="error" style="display:none"></div>

<!-- 4. Result container — filled by JS -->
<div id="result" style="display:none"></div>
```

---

## 5. JavaScript Pattern

```js
async function callOracle() {
  const loader = document.getElementById('loader');
  const result = document.getElementById('result');
  const error  = document.getElementById('error');

  // Show loader, hide previous result
  loader.style.display = 'block';
  result.style.display = 'none';
  error.style.display  = 'none';

  const payload = {
    year:          parseInt(document.getElementById('year').value),
    month:         parseInt(document.getElementById('month').value),
    day:           parseInt(document.getElementById('day').value),
    hour:          parseInt(document.getElementById('hour').value),
    minute:        parseInt(document.getElementById('minute').value),
    lat:           parseFloat(document.getElementById('lat').value),
    lng:           parseFloat(document.getElementById('lng').value),
    city:          document.getElementById('city').value,
    sex:           document.getElementById('sex').value,
    time_standard: 'civil',
    include_pinyin: true,
    include_stars: true,
    include_interactions: true,
    include_professional: true
  };

  try {
    const res  = await fetch('https://n8n-dev.shantilink.com/webhook/freeastro-bazi', {
      method:  'POST',
      headers: { 'Content-Type': 'application/json' },
      body:    JSON.stringify(payload)
    });

    if (!res.ok) throw new Error(`HTTP ${res.status}`);

    const data    = await res.json();
    const summary = data?.output?.summary;

    if (!summary) throw new Error('No summary returned from AI');

    renderResult(summary);

  } catch (err) {
    error.style.display  = 'block';
    error.textContent    = `Error: ${err.message}`;
  } finally {
    loader.style.display = 'none';
  }
}

function renderResult(s) {
  const result = document.getElementById('result');

  result.innerHTML = `
    <h2>${s.day_master}</h2>
    <p>${s.chart_overview}</p>

    <h3>Four Pillars</h3>
    <p><strong>Year:</strong>  ${s.pillars.year}</p>
    <p><strong>Month:</strong> ${s.pillars.month}</p>
    <p><strong>Day:</strong>   ${s.pillars.day}</p>
    <p><strong>Hour:</strong>  ${s.pillars.hour}</p>

    <h3>Element Balance</h3>
    <p>${s.element_balance}</p>

    <h3>Strengths</h3>
    <ul>${s.strengths.map(x => `<li>${x}</li>`).join('')}</ul>

    <h3>Challenges</h3>
    <ul>${s.challenges.map(x => `<li>${x}</li>`).join('')}</ul>

    <h3>Notable Stars</h3>
    <p>${s.notable_stars}</p>

    <h3>Interactions</h3>
    <p>${s.interactions}</p>

    <h3>Current Luck Cycle</h3>
    <p>${s.luck_cycle_now}</p>

    <h3>Professional Analysis</h3>
    <p>${s.professional_analysis}</p>

    <h3>Overall Advice</h3>
    <p>${s.overall_advice}</p>
  `;

  result.style.display = 'block';
  result.scrollIntoView({ behavior: 'smooth' });
}
```

---

## 6. UX Best Practices

**Loading state**
- The API takes 3–8 seconds (FreeAstroAPI + AI processing)
- Always show a visible spinner or loading message
- Disable the submit button while loading

**City autocomplete**
- Use the free `/api/v1/geo/search` endpoint to help users find their city + auto-fill lat/lng
- Never rely on city name alone for accuracy

**Error handling**
- Check `res.ok` before parsing JSON
- Check that `data?.output?.summary` exists before rendering
- Show a friendly retry message on failure

**Time standard**
- Default to `"civil"` — it matches the most popular BaZi apps
- Offer `"true_solar"` as an advanced option for power users
- Add a tooltip explaining what each option means

**Responsive design**
- The Four Pillars grid works well as `4-column` on desktop, `2-column` on tablet, `1-column` on mobile
- Keep the form single-column on mobile

---

## 7. Full Reference Implementation

See `horo-ai-demo-n8n/index.html` in this repo for the complete working example featuring:

- Celestial dark theme with AI-generated background
- Hand-crafted SVG Bagua logo (transparent, animated)
- Animated 3-ring SVG loader spinner
- Staggered fade-up result animations
- Four Pillars card grid
- Strength/challenge tag pills
- Five elements panel with Wu Xing diagram
- Oracle's Guidance advice box
- Fully responsive layout

---

## 8. React / Next.js Pattern

```jsx
import { useState } from 'react';

export default function BaziOracle() {
  const [loading, setLoading]   = useState(false);
  const [summary, setSummary]   = useState(null);
  const [error, setError]       = useState(null);
  const [form, setForm]         = useState({
    year: 1990, month: 5, day: 15,
    hour: 10, minute: 30,
    lat: 13.7563, lng: 100.5018,
    city: 'Bangkok', sex: 'M',
    time_standard: 'civil'
  });

  const handleSubmit = async () => {
    setLoading(true);
    setError(null);
    setSummary(null);

    try {
      const res  = await fetch('https://n8n-dev.shantilink.com/webhook/freeastro-bazi', {
        method:  'POST',
        headers: { 'Content-Type': 'application/json' },
        body:    JSON.stringify({ ...form, include_pinyin: true, include_stars: true,
                                           include_interactions: true, include_professional: true })
      });
      const data = await res.json();
      setSummary(data?.output?.summary);
    } catch (err) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div>
      {/* form fields bound to form state */}
      <button onClick={handleSubmit} disabled={loading}>
        {loading ? 'Consulting Oracle...' : 'Reveal Destiny'}
      </button>

      {error   && <p className="error">{error}</p>}
      {summary && (
        <div>
          <h2>{summary.day_master}</h2>
          <p>{summary.chart_overview}</p>
          {/* ... render all fields */}
        </div>
      )}
    </div>
  );
}
```
