# AI Commerce Brain™ — Algoritme Documentatie

> Volledig dynamisch pricing-systeem voor e-commerce dropshipping met 13 real-time factoren, AI samenvatting, prijselasticiteit, klantsegmentatie en demand forecasting.

---

## 📋 Inhoudsopgave

1. [Overzicht](#overzicht)
2. [Architectuur](#architectuur)
3. [De 13 Pricing Factoren](#de-13-pricing-factoren)
4. [AI Summary Generator](#ai-summary-generator)
5. [Prijselasticiteit Engine](#prijselasticiteit-engine)
6. [Klantsegmentatie](#klantsegmentatie)
7. [Demand Forecasting](#demand-forecasting)
8. [Black Friday Simulatie](#black-friday-simulatie)
9. [Prijsberekening & Combinatie](#prijsberekening--combinatie)
10. [API Endpoints](#api-endpoints)
11. [Formules & Wiskundige Modellen](#formules--wiskundige-modellen)

---

## Overzicht

AI Commerce Brain™ is een real-time dynamic pricing engine die draait als Flask-server (port 5001). Het systeem berekent voor elk product een optimale verkoopprijs op basis van:

- **13 prijsfactoren** (inkoopprijs, marge, concurrentie, vraag, voorraad, verzending, klantgedrag, timing, A/B test, flash sale, smart kortingen, weer & evenementen, conversie-optimizer)
- **AI Summary Generator** (natuurlijke taal-uitleg van alle prijsbeslissingen)
- **Prijselasticiteit** per product (hoe gevoelig is de vraag voor prijsveranderingen?)
- **Klantsegmentatie** (nieuwe bezoeker, terugkerend, high LTV, koopjesjager)
- **Demand forecasting** (morgen, 7-dag, 30-dag voorspelling + Black Friday simulatie)

### Tech Stack

| Component | Technologie |
|-----------|-------------|
| Backend | Python 3.13 + Flask |
| Frontend | Vanilla HTML/CSS/JS + Chart.js 4.4.7 |
| Data | In-memory (geen database nodig voor demo) |
| Fonts | Google Inter + Material Icons |
| Afbeeldingen | Pexels CDN |

---

## Architectuur

```
┌─────────────────────────────────────────────────┐
│                  Browser (Client)                │
│  ┌─────────┐  ┌──────────┐  ┌───────────────┐  │
│  │ Product  │  │ Tracking │  │  AI Commerce  │  │
│  │  Grid    │  │  Events  │  │  Brain™ Panel │  │
│  └────┬─────┘  └────┬─────┘  └───────┬───────┘  │
│       │              │                │          │
└───────┼──────────────┼────────────────┼──────────┘
        │              │                │
        ▼              ▼                ▼
┌─────────────────────────────────────────────────┐
│              Flask Server (Port 5001)            │
│                                                  │
│  ┌──────────┐  ┌────────────┐  ┌─────────────┐ │
│  │ Pricing  │  │  Behavior  │  │ Elasticity  │ │
│  │ Engine   │  │  Tracker   │  │   Engine    │ │
│  │(10 fact) │  │(per user)  │  │ (per prod)  │ │
│  └──────────┘  └────────────┘  └─────────────┘ │
│                                                  │
│  ┌──────────┐  ┌────────────┐  ┌─────────────┐ │
│  │ Segment  │  │  Forecast  │  │ Black Friday│ │
│  │ Classif. │  │  Engine    │  │ Simulator   │ │
│  └──────────┘  └────────────┘  └─────────────┘ │
└─────────────────────────────────────────────────┘
```

---

## De 10 Pricing Factoren

Elke factor produceert een **multiplier** (bijv. 1.08 = +8%, 0.95 = -5%) die samen vermenigvuldigd worden tot de finale prijs.

### Factor 1: Inkoopprijs Supplier

Simuleert fluctuerende inkoopkosten van Chinese leveranciers.

**Formule:**
```
current_cost = base_cost × season_factor × supply_noise × trend_factor
```

| Variabele | Beschrijving | Waarden |
|-----------|-------------|---------|
| `season_factor` | Seizoensgebonden prijsstijging | 1.0 (normaal), 1.05 (zomer), 1.15 (pre-holiday), 1.25 (CNY) |
| `supply_noise` | Willekeurige supply chain variatie | 0.92 – 1.10 (per week) |
| `trend_factor` | Trending items = duurder inkopen | 1 + trending_score × 0.08 |

**Multiplier:**
- Stijging >10%: `1 + change × 0.8`
- Stijging 0-10%: `1 + change × 0.5`
- Daling >5%: `1 + change × 0.4` (besparing deels doorgegeven)

### Factor 2: Marge-optimalisatie

Stuurt richting target marge van 55%.

| Marge situatie | Multiplier | Actie |
|----------------|-----------|-------|
| < 40% | 1.12 | Prijs verhogen — marge onhoudbaar |
| 40–50% | 1.05 | Lichte verhoging |
| 50–70% | 1.00 | In de sweet spot |
| 70–80% | 0.96 | Ruimte voor competitievere prijs |
| > 80% | 0.92 | Agressieve prijsverlaging mogelijk |

### Factor 3: Concurrentiemonitoring

Vergelijkt met 5 concurrenten: AliExpress, Amazon.nl, Bol.com, Coolblue, MediaMarkt.

**Concurrent prijsberekening:**
```
comp_price = supplier_cost × margin_vs_supplier × random(0.88, 1.15)
```

| Concurrent | Marge vs. Supplier |
|-----------|-------------------|
| AliExpress | 0.15× (goedkoopst — directe leverancier) |
| Amazon.nl | 1.8× |
| Bol.com | 2.0× |
| MediaMarkt | 2.2× |
| Coolblue | 2.5× (duurst) |

**Multiplier:**
- >15% boven markt: 0.90 (verlagen)
- 5-15% boven markt: 0.96
- 5-15% onder markt: 1.03
- >15% onder markt: 1.08 (marge verhogen)

### Factor 4: Vraag / Trending

Gebaseerd op een trending score per product (0.0 – 1.0).

| Score | Level | Multiplier |
|-------|-------|-----------|
| ≥ 0.80 | 🔥 Viral | 1.18 |
| 0.65–0.80 | 📈 Trending | 1.08 |
| 0.45–0.65 | 📊 Stabiel | 1.00 |
| 0.25–0.45 | 📉 Dalend | 0.95 |
| < 0.25 | ⬇️ Lage vraag | 0.88 |

### Factor 5: Supplier Voorraad (Schaarste)

Simuleert afnemende voorraad bij leverancier. Schaarste = hogere prijs.

| Voorraad | Multiplier | Label |
|----------|-----------|-------|
| ≤ 20 stuks | 1.25 | Bijna uitverkocht! |
| 21–50 stuks | 1.12 | Beperkte voorraad |
| 51–200 stuks | 1.04 | Normaal |
| > 200 stuks | 1.00 | Ruime voorraad |

### Factor 6: Verzendoptimalisatie

Weegt product gewicht mee en optimaliseert rond de gratis-verzending drempel (€30).

| Conditie | Multiplier |
|----------|-----------|
| Zwaar (>400g) | 1.04 |
| Licht (<50g) | 0.98 |
| Standaard | 1.00 |
| Nabij €30 drempel | ×0.98 extra (push naar gratis verzending) |

### Factor 7: Klantgedrag (Core Tracking)

De meest complexe factor — analyseert real-time gebruikersgedrag.

| Gedrag | Impact | Uitleg |
|--------|--------|--------|
| Product 5+ keer bekeken | +10% | Sterke koopintentie |
| Product 3-4 keer bekeken | +5% | Interest groeit |
| Product 2 keer bekeken | +2% | Herhaalde interesse |
| Frequente bezoeker (5+ sessies) | +6% | Hogere conversiekans |
| Terugkerende bezoeker | +3% | Bekendheid met product |
| Cart 3+ keer verlaten | -8% | Agressieve rescue-korting |
| Cart 1-2 keer verlaten | -4% | Win-back korting |
| 8+ prijschecks | -5% | Prijsjager gedetecteerd |
| 6+ views in categorie | +4% | Niche-interesse |
| Exit intent 2+ | -3% | Retentie-korting |

### Factor 8: Dag & Tijdstip

| Moment | Multiplier | Reden |
|--------|-----------|-------|
| Weekend (za/zo) | 1.04 | Meer impulsaankopen |
| Maandag | 1.02 | Post-weekend shopping |
| Avond/nacht (20:00–02:00) | 1.05 | Impuls-shoppers |
| Lunchpauze (12:00–14:00) | 0.98 | Vergelijkend browsen |
| Overig | 1.00 | Standaard |

### Factor 9: A/B Test

Elke bezoeker wordt op basis van user ID hash ingedeeld in groep A of B.

| Groep | Multiplier |
|-------|-----------|
| A (controle) | 1.00 |
| B (premium test) | 1.04 |

### Factor 10: Flash Sale / Urgentie

Per uur 12% kans op flash sale.

| Status | Multiplier |
|--------|-----------|
| Flash sale actief | 0.85 (-15%) |
| Geen flash sale | 1.00 |

### Factor 11: Smart Kortingen Engine 🏷️

Intelligent kortingenbeleid dat meerdere korting-triggers combineert tot max 30% totale discount.

| Trigger | Conditie | Korting |
|---------|----------|--------|
| Slow-mover clearance | trending < 0.35 | -12% |
| Stimuleringskorting | trending < 0.45 | -6% |
| Bundelvoordeel | base_price < €25 | -5% |
| Welkomstkorting | 0 orders, ≤2 bezoeken | -7% |
| Loyaliteitskorting | ≥3 orders | -6% |
| Happy Hour | di/wo 10-12, do 14-16 | -8% |
| Marge-korting | marge > 75% | -10% |
| Seizoensopruiming | jan, feb, aug | -9% |

**Formule:** `discount_mult = max(0.70, 1.0 - Σ active_discounts)`

Alle actieve kortingen worden opgeslagen als `active_discounts[]` met type, percentage en label.

### Factor 12: Weer & Evenementen 🌦️

Simuleert real-time weersinvloed en evenementen op koopgedrag.

| Weer | Impact | Reden |
|------|--------|-------|
| Regen/Storm/Sneeuw | +3% | Meer online shoppers |
| Regen + Smart Home/Gaming | +6% | Thuisblijvers willen entertainment |
| Zonnig + warm (>25°C) | -5% | Minder online shoppers |
| Zonnig + Audio | +5% | Buitenspeakers in trek |
| Koud (<5°C) | +2% | Gemak-aankopen |

**Evenementen:**

| Event | Impact |
|-------|--------|
| Tech Fair / Productlancering | +4% |
| Sportevenement | -3% |
| Schoolstart-seizoen | +5% |
| Valentijnsdag | +3% |

### Factor 13: Conversie-optimizer 🎯

Berekent conversiekans per bezoeker en past prijs aan om conversie te maximaliseren.

**Conversie-score opbouw (0.1 – 0.95):**

| Signaal | Impact op score |
|---------|----------------|
| Herhaalde productweergaven (≥3) | +0.15 |
| Eerdere aankopen (≥1) | +0.20 |
| Cart abandonment (≥2) | -0.15 |
| Lange sessietijd (>5 min) | +0.10 |
| Prijs boven concurrent | -0.10 |
| Prijs onder concurrent | +0.10 |

**Prijsbeslissing:**

| Conversie-score | Actie | Multiplier |
|-----------------|-------|-----------|
| < 0.30 | Agressieve stimulatie-korting | 0.92 (-8%) |
| < 0.45 | Lichte stimulatie | 0.96 (-4%) |
| > 0.80 | Premium pricing | 1.04 (+4%) |
| > 0.65 | Lichte optimalisatie | 1.02 (+2%) |
| Overig | Standaard | 1.00 |

---

## 🧠 AI Summary Generator

Na berekening van alle 13 factoren genereert het AI Commerce Brain™ een volledige samenvatting:

### Inhoud van `ai_summary`:

| Veld | Type | Beschrijving |
|------|------|-------------|
| `text` | string | Natuurlijke taal-uitleg van alle prijsbeslissingen |
| `price_direction` | "up" / "down" / "stable" | Richting van de prijsaanpassing |
| `up_factors` | array | Lijst van prijsverhogende factoren met percentages |
| `down_factors` | array | Lijst van prijsverlagende factoren met percentages |
| `neutral_count` | int | Aantal factoren zonder noemenswaardige impact |
| `net_adjustment` | float | Netto prijswijziging in % |
| `margin_health` | string | "excellent" (>60%) / "good" (>45%) / "warning" (>30%) / "critical" |

De samenvatting bevat ook:
- Grootste prijsverhogende en -verlagende factor
- Actieve kortingen met namen
- Marge-informatie (% en € per stuk)
- Concurrentiepositie en gemiddelde concurrentprijs
- Weersinformatie

---

## Prijselasticiteit Engine

### Concept

Prijselasticiteit meet hoe gevoelig de vraag is voor prijsveranderingen. Een score van **-1.8** betekent dat bij **10% prijsstijging** de vraag daalt met **18%**.

### Economisch Model

Constant elasticity demand functie:

```
Q(P) = Q₀ × (P / P₀)^ε
```

Waarbij:
- `Q(P)` = vraag bij prijs P
- `Q₀` = referentievraag (geschatte dagelijkse verkopen)
- `P₀` = referentieprijs (basis verkoopprijs)
- `ε` = elasticiteitscoëfficiënt (negatief, bijv. -1.8)

### Omzet & Winst

```
Revenue(P) = P × Q(P)
Profit(P)  = (P - C) × Q(P)
```

Waarbij `C` = totale kosten (inkoop + verzending).

### Optimale Prijzen

**Revenue-maximalisatie:**
```
P_revenue = P₀ × (-ε / (ε + 1))    [wanneer ε < -1]
```

**Winst-maximalisatie:**
```
P_profit = C × ε / (ε + 1)
```

### Elasticiteit per Categorie

| Categorie | Basis Elasticiteit | Range | Toelichting |
|-----------|-------------------|-------|-------------|
| Hoesjes | -2.2 | ±0.4 | Zeer elastisch — veel alternatieven |
| Accessoires | -1.9 | ±0.3 | Elastisch |
| Content | -1.6 | ±0.3 | Matig elastisch |
| Opladers | -1.5 | ±0.35 | Matig elastisch |
| Smart Home | -1.4 | ±0.3 | Matig-laag |
| Audio | -1.3 | ±0.3 | Merktrouw → minder elastisch |
| Gaming | -1.0 | ±0.25 | Enthusiasten = inelastisch |

### Aanpassingen

- **Trending producten**: elasticiteit verminderd met `trend × 15%` (mensen willen het meer)
- **Terugkerende klanten**: elasticiteit ×0.9 (minder prijsgevoelig)

### Output

Het systeem genereert een **prijs-winst curve** met 31 datapunten van 50% tot 220% van de basisprijs, met:
- Winst per dag op elk prijspunt
- Omzet per dag
- Verwachte vraag (stuks)
- Gemarkeerd optimaal punt (maximale winst)

---

## Klantsegmentatie

### Segment Classificatie

Het systeem scoort elke bezoeker op 4 segmenten en wijst het segment met de hoogste score toe:

#### 1. Nieuwe Bezoeker (`new_visitor`)
- **Multiplier:** +0%
- **Indicatoren:** ≤1 bezoek, 0 bestellingen
- **Strategie:** Aantrekkelijke instapprijzen, vertrouwenssignalen

#### 2. Terugkerende Klant (`returning`)
- **Multiplier:** +3%
- **Indicatoren:** Terugkerend (+5), ≥3 bezoeken (+3), ≥5 product views (+2)
- **Strategie:** Lichte premium pricing — klant kent het product

#### 3. Premium Klant / High LTV (`high_ltv`)
- **Multiplier:** +6%
- **Indicatoren:** ≥2 bestellingen (+8), ≥5 bezoeken + ≥1 order (+4), ≥300s op site (+2), terugkerend + besteld (+3)
- **Strategie:** Premium pricing, exclusieve aanbiedingen als retention

#### 4. Koopjesjager (`bargain_hunter`)
- **Multiplier:** -5%
- **Indicatoren:** ≥6 prijschecks (+5), ≥2 cart abandons (+4), ≥8 zoekopdrachten (+3), ≥10 checks + abandon (+3)
- **Strategie:** Coupon-trigger om conversie te forceren, anders verloren aan concurrent

### Scoring Systeem

```python
scores = {
    "new_visitor":    0,  # max ~10
    "returning":      0,  # max ~10
    "high_ltv":       0,  # max ~17
    "bargain_hunter": 0,  # max ~15
}
# Segment met hoogste score wint
active_segment = max(scores, key=scores.get)
```

---

## Demand Forecasting

### Basis Dagelijkse Vraag

```
base_daily = random(5, 30) × (0.5 + trending_score)
```

### Dag-van-de-week Patroon

| Dag | Multiplier |
|-----|-----------|
| Maandag | 0.85 |
| Dinsdag | 0.90 |
| Woensdag | 1.00 |
| Donderdag | 1.05 |
| Vrijdag | 1.15 |
| Zaterdag | 1.25 |
| Zondag | 1.10 |

### Seizoenspatronen per Categorie

Elke categorie heeft een eigen maandelijkse multiplier (1.0 = normaal). Voorbeelden:

**Smart Home:**
| Maand | Multiplier | Reden |
|-------|-----------|-------|
| Jul-Aug | 0.8 | Zomer — minste interesse |
| Nov | 1.7 | Black Friday seizoen |
| Dec | 1.9 | Kerst — piek |

**Hoesjes:**
| Maand | Multiplier | Reden |
|-------|-----------|-------|
| Sep | 1.5 | iPhone launch |
| Okt | 1.4 | Nabestelling |

### Forecast Formule

```
daily_sales = base_daily × day_of_week × month_seasonality × (1 + momentum) × noise
```

| Component | Beschrijving | Range |
|-----------|-------------|-------|
| `momentum` | Trending acceleratie | -0.10 tot +0.15 |
| `noise` | Dagelijkse variatie | 0.78 tot 1.25 |

### Viral Risk Detectie

| Trending Score | Label | Actie |
|---------------|-------|-------|
| ≥ 0.82 | ⚠️ Viral Risk | Voorraad ophogen, prijs verhogen |
| ≥ 0.70 | 📈 Acceleratie | Monitoring intensiveren |
| ≥ 0.50 | 📊 Stabiel | Standaard beleid |
| < 0.50 | 📉 Dalend | Korting overwegen |

---

## Black Friday Simulatie

Simuleert een volledige Black Friday week (ma-zo) met:

### Dagelijkse Multipliers

| Dag | Sales Multiplier | Korting |
|-----|-----------------|---------|
| Maandag (BF week) | 1.8× | -10% |
| Dinsdag | 2.0× | -12% |
| Woensdag | 2.5× | -15% |
| Donderdag (Thanksgiving) | 2.8× | -18% |
| **Vrijdag (BLACK FRIDAY)** | **4.5×** | **-30%** |
| Zaterdag | 3.2× | -25% |
| Zondag (pre-Cyber Monday) | 3.8× | -28% |

### Berekening per dag

```
bf_sales = base_daily × bf_multiplier × random(0.85, 1.2)
bf_price = base_price × (1 - discount_pct / 100)
bf_revenue = bf_sales × bf_price
bf_profit = bf_sales × (bf_price - supplier_cost)
```

---

## Prijsberekening & Combinatie

### Stap 1: Alle factoren vermenigvuldigen

```python
raw_price = base_price
for factor in all_10_factors:
    raw_price *= factor.multiplier
```

### Stap 2: Grenzen afdwingen

```python
min_price = supplier_cost × 1.20   # Minimum 20% boven inkoop
max_price = base_price × 2.50      # Maximaal 250% van basisprijs
final_price = max(min_price, min(max_price, raw_price))
```

### Stap 3: Psychologische afronding

```python
if final_price > 5:
    final_price = floor(final_price) + 0.95    # bijv. €29.95, €44.95
```

### Stap 4: Marge berekening

```python
total_margin = final_price - supplier_cost
margin_pct = (total_margin / final_price) × 100

# Nettowinst (na alle kosten):
net_profit = final_price
           - supplier_cost
           - shipping_cost
           - payment_fee (2.9% + €0.25)
           - marketing (15%)
```

### Stap 5: Urgentie signalen

Gegenereerd per product per 3-minuten-blok:
- **Viewers:** 3-28 (trending) of 1-8 (normaal)
- **Verkocht vandaag:** 2-15 (trending) of 0-5 (normaal)
- **In winkelwagen:** 1 tot viewers/2

---

## API Endpoints

| Endpoint | Method | Beschrijving |
|----------|--------|-------------|
| `GET /` | GET | Serveer de frontend HTML |
| `GET /api/products` | GET | Alle producten met real-time prijzen |
| `GET /api/products?category=Audio&q=bluetooth` | GET | Gefilterd op categorie en zoekterm |
| `GET /api/product/{pid}` | GET | Detail: pricing + history + elasticiteit + segment + forecast |
| `POST /api/track` | POST | Track gebruikersactie (page_view, product_click, etc.) |
| `POST /api/order` | POST | Plaats bestelling |
| `GET /api/user-profile` | GET | Huidige gebruikersprofiel |
| `GET /api/admin/all-users` | GET | Admin: alle gebruikersprofielen |

### Product Detail Response (voorbeeld)

```json
{
  "id": "EB-PRO",
  "name": "ANC Bluetooth Earbuds Pro",
  "pricing": {
    "base_price": 49.95,
    "final_price": 52.95,
    "supplier_cost": 12.34,
    "margin_pct": 76.7,
    "change_pct": 6.0,
    "factors": { /* 10 factoren met multipliers */ },
    "urgency": { "viewers_now": 14, "sold_today": 8 }
  },
  "elasticity": {
    "elasticity_score": -1.42,
    "optimal_profit_price": 38.50,
    "revenue_max_price": 44.20,
    "curve": [ /* 31 datapunten */ ]
  },
  "segment": {
    "segment": "returning",
    "label": "Terugkerende Klant",
    "multiplier": 1.03,
    "strategy": "Lichte prijsverhoging — klant kent het product."
  },
  "forecast": {
    "tomorrow": { "expected_sales": 18, "change_pct": 12.3 },
    "trending": { "score": 0.85, "viral_risk": true },
    "forecast_7d": [ /* 7 dagen */ ],
    "forecast_30d": [ /* 30 dagen */ ],
    "black_friday": {
      "total_sales": 245,
      "total_revenue": 8750,
      "vs_normal_week": 350
    }
  }
}
```

---

## Formules & Wiskundige Modellen

### Samenvatting van alle kernformules

| Model | Formule |
|-------|---------|
| Inkoopprijs | `C(t) = C₀ × season × supply_noise × (1 + trend × 0.08)` |
| Finale prijs | `P = clip(P₀ × Π(fᵢ), C×1.2, P₀×2.5)` |
| Elasticiteit | `Q(P) = Q₀ × (P/P₀)^ε` |
| Optimale winst | `P* = C × ε/(ε+1)` |
| Dagelijks forecast | `S(d) = B × DOW(d) × M(d) × (1+mom) × noise` |
| Black Friday | `S_bf(d) = B × bf_mult(d) × noise, P_bf = P₀ × (1 - disc%)` |
| Nettowinst | `π = P - C_supplier - C_ship - P×0.029 - 0.25 - P×0.15` |

### Variabelen Legenda

| Symbool | Betekenis |
|---------|-----------|
| `P₀` | Basis verkoopprijs |
| `C₀` | Basis inkoopprijs |
| `ε` | Elasticiteitscoëfficiënt |
| `Q₀` | Referentie dagelijkse vraag |
| `fᵢ` | Factor i multiplier |
| `B` | Basis dagelijkse verkopen |
| `DOW(d)` | Dag-van-de-week multiplier |
| `M(d)` | Maand seizoensmultiplier |

---

## Gedragstracking Events

| Event | Trigger | Impact |
|-------|---------|--------|
| `page_view` | Pagina laden | Sessie tellen, returning detectie |
| `product_click` | Product aanklikken | View count +1, categorie tracking |
| `price_check` | Producten laden | Prijsjager detectie |
| `add_to_cart` | Toevoegen aan winkelmand | Koopintentie signaal |
| `abandon_cart` | Item uit winkelmand | Rescue-korting trigger |
| `exit_intent` | Muis verlaat viewport | Retentie-korting |
| `scroll` | Pagina scrollen | Engagement meting |
| `time_update` | Elke 30 seconden | Sessieduur tracking |
| `search` | Zoekterm invoeren | Zoekopdrachten tellen |

---

## Product Catalogus

| ID | Product | Categorie | Inkoop | Basis | Trending |
|----|---------|-----------|--------|-------|----------|
| WC-MAG | MagSafe Draadloze Oplader 15W | Opladers | €6.80 | €29.95 | 0.70 |
| EB-PRO | ANC Bluetooth Earbuds Pro | Audio | €11.20 | €49.95 | 0.85 |
| SW-BND | Siliconen Smartwatch Band | Accessoires | €1.40 | €14.95 | 0.45 |
| LED-ST | RGB LED Strip 5m Smart WiFi | Smart Home | €4.50 | €24.95 | 0.72 |
| PH-CS | Transparant MagSafe Hoesje | Hoesjes | €1.80 | €19.95 | 0.68 |
| PB-20K | Powerbank 20.000mAh PD 65W | Opladers | €12.50 | €44.95 | 0.60 |
| CAM-HD | WiFi Beveiligingscamera 2K PTZ | Smart Home | €8.90 | €39.95 | 0.55 |
| KB-MEC | Mechanisch Gaming Toetsenbord | Gaming | €14.80 | €59.95 | 0.78 |
| SC-PR | Privacy Screenprotector Anti-Spy | Hoesjes | €0.95 | €12.95 | 0.50 |
| BT-SP | Mini Bluetooth Speaker Waterproof | Audio | €5.60 | €27.95 | 0.62 |
| DS-HUB | USB-C Hub 7-in-1 Docking Station | Accessoires | €7.30 | €34.95 | 0.58 |
| RNG-LT | Ring Light 10" met Statief | Content | €5.20 | €29.95 | 0.75 |

---

*AI Commerce Brain™ — Gebouwd als demonstratie van geavanceerde dynamic pricing algoritmen voor e-commerce dropshipping.*
