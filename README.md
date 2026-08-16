# AgroShield

**PS-07 — Cyclone & Flood-Resilient Smart Agriculture Advisory System**
Team Room 118 · Craft N Code 2026

IMD warns the district. AgroShield is the last mile that tells an individual
farm plot what to do, when to do it, and in what order — delivered by voice, so
a farmer with a feature phone and no reading ability still gets it.

---

## Run it

```bash
npm install
npm run dev
```

Opens on `http://localhost:5173`.

---

## What actually works in this prototype

This is not a clickable mockup. The scoring maths, the advisory generation and
the dispatch routing all execute in the browser.

### Farm Risk Score engine
The formula from the pitch deck is implemented exactly, in `riskScore()`:

```
risk_raw = alert_tier × 25
         + rainfall_72h_mm × 0.15
         + peak_gust_kmph × 0.30
         + soil_moisture_pct × 0.20
         + drainage_index × 10

farm_risk_score = min(round(risk_raw × crop_stage_factor / 2, 1), 100)
```

Crop stage factors: sowing `0.4`, vegetative `0.6`, flowering `0.8`,
harvest-ready `1.0`. A harvest-ready plot loses far more to the same storm than
a just-sown one, which is why the hazard score is scaled rather than used raw.

Open the **Risk engine** tab to watch every term recompute as you move the IMD
sliders. The full arithmetic is printed line by line.

### Severity bands drive the channel
| Score | Band | Delivery |
|---|---|---|
| 80–100 | SEVERE | IVR call + SMS + officer flag |
| 60–79 | HIGH | IVR call |
| 35–59 | MODERATE | SMS only |
| 0–34 | LOW | App digest |

This is the point of scoring at all: it decides who gets a phone call first
when a block officer has 1,200 farms and four hours.

### Rule-based advisory generation
`RULES.pre` and `RULES.post` are predicate-matched against the plot. A
harvest-ready plot gets "cut within 24 hours"; a plot at 63% soil moisture gets
"open the field drain now"; a banana plot gets "stake and tie". Flip the
header toggle to `POST-DISASTER` and the post-cyclone playbook replaces the
preparation one — drain, urea spray, re-sow, photo-log for the insurance claim.

Every advisory step exists in English and Odia and is generated in whichever
language the plot's profile specifies.

### Control room
Live queue ranked by risk, per-plot approve or bulk dispatch, an SVG hotspot map
where cluster radius tracks severity, and a delivery log that simulates the
retry path when an IVR call goes unanswered.

### Farmer view
The app screen, the editable farm profile, and — more importantly — the SMS body
and the IVR keypress menu, which is what most of the real user base will
actually receive.

---

## Feature coverage against the deck

| Deck feature | Status |
|---|---|
| Hyperlocal farm risk scoring | Implemented |
| IMD + farm profile data fusion | Implemented (IMD feed simulated) |
| Pre-disaster action playbook | Implemented |
| Post-disaster recovery steps | Implemented |
| Odia IVR voice advisory | Script + keypress menu generated; telephony stubbed |
| SMS fallback & retry queue | Simulated in the delivery log |
| Officer verification dashboard | Implemented |
| Damage log for insurance claims | Advisory step only, no upload yet |

---

## Not built yet

Honest list, because judges ask:

- **No real IMD API call.** The warning feed is driven by sliders. Production
  needs a scheduled poller against the IMD public warning endpoint.
- **No telephony.** Twilio and VAPI are stubbed. The IVR script is generated
  correctly, but nothing dials out.
- **No persistence.** All state is in React memory and resets on reload. A real
  build needs MongoDB behind an Express API.
- **No auth.** The officer dashboard has no login or role check.
- **Map is illustrative SVG,** not Leaflet with real coordinates, and hotspot
  radius is a severity proxy rather than actual DBSCAN clustering.
- **Odia strings are hand-written** for the demo set. They should be reviewed by
  a native speaker before any field pilot, and the ones shown here are a starting
  point, not verified copy.

---

## Structure

```
src/
  AgroShieldPrototype.jsx   the whole prototype: engine, rules, all three views
  main.jsx                  mount point
```

Single file on purpose — it's easier to read end to end during a demo than a
tree of components, and the logic worth showing is all in the top 150 lines.
