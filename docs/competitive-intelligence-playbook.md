# CFG-Sync — Modul Competitive Intelligence (E-commerce)
## Playbook complet: supravegherea a 20 de concurenți direcți

> **Scop:** un modul de CI integrat în ERP care colectează, normalizează, stochează,
> alertează și raportează despre concurență, folosind **exclusiv date publice**.
>
> **Cadru legal & etic (obligatoriu pe toate dimensiunile):**
> - Doar surse publice. Se respectă ToS, `robots.txt`, rate limits și GDPR.
> - Fără acces autentificat neautorizat, fără date personale, fără evadare de securitate.
> - Se preferă API-uri oficiale / tool-uri licențiate în locul scraping-ului propriu.
> - Orice sursă cu risc legal/ToS este marcată explicit.
>
> **Presupuneri generale** (de calibrat cu datele reale): piața RO (opțional HU/BG),
> concurenți cu site propriu + prezență pe eMAG, ERP pe PostgreSQL, dashboards în Metabase/Power BI.

---

# Partea I — Harta de supraveghere (14 dimensiuni)

| # | Dimensiune | Răspuns de business | Frecvență | Efort/Risc |
|---|------------|--------------------|-----------|------------|
| 1 | Preț & Promoții | Sunt competitiv? Cine dictează prețul? | zilnic / real-time | mediu / mediu |
| 2 | Catalog & Sortiment | Ce gamă au? Ce lansează/retrag? | săptămânal | mediu / mediu |
| 3 | Stoc & Disponibilitate | Ce se vinde? Unde au rupturi? | zilnic | mediu / mediu |
| 4 | Merchandising & Conținut | Cum își prezintă produsele? | lunar | mic / mic |
| 5 | SEO & Vizibilitate | Pe ce keywords ne bat? | săptămânal | mic / mic |
| 6 | Publicitate plătită (Ads) | Unde investesc, cu ce mesaje? | săptămânal | mic / mic |
| 7 | Social & Influenceri | Cum cresc audiența? Cu cine? | săptămânal | mediu / mediu |
| 8 | Review-uri & Reputație | Ce reclamă clienții lor? | săptămânal | mediu / mediu |
| 9 | Trafic & Audiență | Cât de mari sunt? De unde vin? | lunar | mic / mic |
| 10 | Logistică & Livrare | Ne bat la livrare/retur? | lunar | mic / mic |
| 11 | Marketplace (eMAG) | Cum se poziționează pe canal? | zilnic | mediu / mediu |
| 12 | Email & CRM | Cum comunică, cât de des? | săptămânal | mic / mic |
| 13 | Tech Stack & Site | Ce platformă/tool-uri? Ce testează? | lunar | mic / mic |
| 14 | Corporate & Semnale | Se extind? Angajează? Cresc? | lunar | mic / mic |

### Prioritizare (Impact × Efort)
- **P1 (start imediat):** Preț & Promoții, Marketplace (eMAG), Ads (Meta/Google).
- **P2:** SEO, Stoc & Disponibilitate, Review-uri, Catalog.
- **P3:** Trafic, Email & CRM, Social.
- **P4:** Logistică, Merchandising, Tech Stack, Corporate.

### Top 5 Quick Wins (impact mare, efort/risc mic)
1. **Ads intelligence** via Meta Ad Library + Google Ads Transparency (gratuit, oficial, zero risc ToS).
2. **Monitorizare preț eMAG** (Dealavo/Price2Spy) — canal cu impact direct pe vânzări.
3. **Google Alerts + Feedly** pe cele 20 de branduri — semnale corporate/PR, ~30 min setup.
4. **SEO baseline** în Ahrefs/Semrush — cele 20 de domenii, keywords + trafic estimat.
5. **Change detection** (Visualping/Distill) pe paginile de preț/promoții și livrare.

### Arhitectură de referință
```
Surse publice (API / feed / scraping)
        │
   Colectori (conectori per dimensiune, cron/Airflow)
        │
   Normalizare + Matching (cheie de aur: EAN/GTIN, PNK pe eMAG, CUI corporate)
        │
   Stocare PostgreSQL (snapshot-uri append-only = time-series)
        │
   ├── Motor de alerte (praguri → Slack/email)
   └── Dashboards (Metabase / Power BI)
```
**Cheie transversală:** o singură tabelă `product_match` leagă produsele concurenților
(site + eMAG) de catalogul intern, ca toate firele să vorbească despre același produs.

---

# Partea II — Drill pe fiecare dimensiune

## 1. Preț & Promoții

**Business:** Sunt competitiv? Cine dictează prețul? Când și cât reduc concurenții?

### 1.1 Schema de date (per observație de preț)
| Câmp | Tip | Descriere |
|------|-----|-----------|
| competitor_id | FK | concurentul |
| source | enum | site / emag / google_shopping |
| source_url | text | URL-ul ofertei |
| competitor_sku | text | codul lor de produs |
| ean_gtin | text | cod de bare — cheia de matching |
| brand | text | brandul |
| list_price / sale_price | decimal | preț listă / preț curent |
| currency | char(3) | RON/EUR |
| discount_pct | decimal | (list-sale)/list |
| unit_price | decimal | preț/unitate (comparabilitate) |
| promo_flag / promo_label | bool/text | promoție + etichetă |
| coupon_code / coupon_value | text | cupon afișat |
| in_stock | bool | disponibil |
| buybox_won | bool | (marketplace) deține buy-box |
| shipping_cost | decimal | cost livrare afișat |
| captured_at | timestamp | momentul colectării |
| raw_snapshot | jsonb | payload brut (audit) |

### 1.2 Colectare per sursă
| Sursă | Metodă | Tool | API? |
|-------|--------|------|------|
| Site concurent | scraping JSON-LD/CSS | Apify / Zyte / custom | rar |
| eMAG | scraping structurat | Dealavo, Price2Spy | specializat RO |
| Google Shopping | feed/SERP | SerpApi, DataForSEO | da |
| Change în timp real | watcher | Visualping / Distill | da (webhook) |

### 1.3 Model de date ERP
```sql
competitor(id, name, website, country, emag_seller_id, active)
competitor_product(id, competitor_id, source, competitor_sku, ean_gtin,
  product_name, brand, category, source_url, matched_product_id,
  match_confidence, first_seen_at, last_seen_at)
price_observation(id, competitor_product_id, source, list_price, sale_price,
  currency, discount_pct, unit_price, promo_flag, promo_label, coupon_code,
  in_stock, buybox_won, seller_name, shipping_cost, captured_at, raw_snapshot)
  -- INDEX (competitor_product_id, captured_at)
product_match(our_product_id, competitor_product_id, match_method, confidence,
  verified_by, verified_at)
price_alert_rule(id, scope, condition_type, threshold, channel, active)
```

### 1.4 Normalizare & matching
1. **EAN/GTIN identic** → 100%. Cheia de aur.
2. Brand + Model/MPN → ~95%.
3. Fuzzy pe nume normalizat (`pg_trgm` / embeddings): ≥0.85 auto, 0.70–0.85 validare manuală.
4. Normalizare unitate (RON/litru, RON/kg). Valută în RON la curs zilnic + originalul.
> Produsele <0.85 confidence NU intră în alerte automate până nu sunt validate.

### 1.5 Alerte
| Alertă | Condiție |
|--------|----------|
| Undercut | concurent scade sub prețul nostru |
| Scădere bruscă | preț concurent −5% față de ieri |
| Promoție nouă | apare promo/cupon nou |
| Cei mai scumpi | prețul nostru > media top 3 |
| Oportunitate | concurent out-of-stock, noi avem stoc |
| Război de preț | ≥3 concurenți scad același produs în 24h |

### 1.6 KPI & vizualizări
Price Index (al nostru ÷ media concurenților), % produse unde suntem cei mai ieftini/scumpi,
heatmap poziționare pe categorii, evoluție preț per produs, promo calendar, nr. alerte undercut/săptămână.

### 1.7 Riscuri & mitigare
| Risc | Mitigare |
|------|----------|
| Blocare IP / rate limiting | rate limits blânde, proxy rotativ, preferă API |
| ToS scraping | tool-uri licențiate (Dealavo); scraping doar date publice |
| Structură pagină schimbată | JSON-LD + health-check + alertă la 0 rezultate |
| Matching greșit | prag confidence + validare manuală |
| Preț afișat ≠ preț la coș | marchează sursa; verificare la nivel de coș unde e critic |

### 1.8 Pași de implementare
1. Tabele + înregistrare concurenți. 2. Dealavo API pentru eMAG (quick win).
3. Matching v1 (EAN + brand/model). 4. Scraper site-uri neacoperite (Apify + JSON-LD).
5. Change detection → re-scrape. 6. Motor de alerte. 7. Dashboard Metabase.
8. Adaugă Google Shopping + rafinează pragurile.

---

## 2. Catalog & Sortiment

*Presupunere: fiecare concurent are `sitemap.xml` public și pagini produs indexabile.*

### 2.1 Schema de câmpuri
| Câmp | Tip | Descriere |
|---|---|---|
| competitor_id | INT | Cheie concurent |
| product_url | TEXT | URL canonic |
| sku_ext | VARCHAR | SKU/cod public |
| ean | VARCHAR(13) | Cod bare (matching) |
| title | TEXT | Denumire |
| brand | VARCHAR | Brand declarat |
| category_path | TEXT | Breadcrumb complet |
| in_stock | BOOL | Disponibilitate |
| first_seen / last_seen | DATE | Ciclu de viață (nou / retras) |
| is_marketplace | BOOL | eMAG vs site propriu |

### 2.2 Colectare per sursă
| Sursă | Metodă | Tool | API? |
|---|---|---|---|
| Site propriu | Sitemap parsing + scraping HTML/JSON-LD | Apify, Scrapy | Nu |
| eMAG (seller) | Scraping pagini seller + categorii | Apify actor | Nu oficial |
| Descoperire URL-uri | Indexare organică | Semrush, Ahrefs | Da |
| Verificare indexare | sitemap diff | `advertools` | Da (sitemap) |

### 2.3 Model de date ERP
```sql
ci_product_snapshot(id, competitor_id, product_url, sku_ext, ean, title, brand,
  category_path, in_stock, is_marketplace, snapshot_date,
  UNIQUE(competitor_id, product_url, snapshot_date))
ci_product_lifecycle(competitor_id, product_url, first_seen, last_seen, status) -- new/active/retired
ci_brand_map(raw_brand, brand_canonical)
```

### 2.4 Normalizare & matching
EAN = cheie primară; fallback brand+model normalizat (fuzzy `pg_trgm` >0.85). Normalizare brand via
`ci_brand_map`. Mapare `category_path` la taxonomie internă unică. Deduplicare produs listat site + eMAG.

### 2.5 Alerte
- Produs nou: `first_seen` în ultimele 7 zile și absent la restul → "first-mover".
- Retragere: `last_seen` > 14 zile → scos din gamă.
- Extindere gamă: +10% SKU-uri/categorie/lună.
- Brand nou introdus de ≥2 concurenți în 30 zile → semnal tendință.

### 2.6 KPI & vizualizări
Nr. SKU activ/concurent, breadth vs depth (bubble chart), rata produse noi/retrase, overlap sortiment
(Jaccard, heatmap), acoperire branduri (matrice), gap-uri (branduri la concurenți, absente la noi).

### 2.7 Riscuri & mitigare
| Risc | Mitigare |
|---|---|
| Anti-scraping | Rate-limit, rotire IP legală, cache |
| ToS eMAG | Doar date publice, fără login |
| robots.txt disallow | Respectă directivele |
| GDPR | Doar atribute produs, fără recenzii/nume |
| Schimbare structură site | Selectori versionați, monitor erori |

### 2.8 Pași de implementare
1. Inventar sitemap-uri + robots.txt. 2. Taxonomie internă + `ci_brand_map`. 3. Tabele + index EAN.
4. Actor Apify per concurent. 5. Snapshot zilnic. 6. Job lifecycle + matching. 7. Alerte. 8. Dashboard.

---

## 3. Stoc & Disponibilitate

*Presupuneri marcate (P).*

### 3.1 Schema de câmpuri
| Câmp | Tip | Descriere |
|---|---|---|
| competitor_id | int | ID concurent |
| product_url | text | URL canonic PDP |
| gtin/ean | text | Cod bare (dacă e expus) |
| stock_status | enum | in_stock / out_of_stock / limited / preorder |
| stock_qty | int | Cantitate afișată (rar; adesea ascunsă) (P) |
| low_stock_flag | bool | „Ultimele X bucăți" |
| delivery_estimate | text | „24h", „2-4 zile" |
| seller_name | text | eMAG: vânzător |
| captured_at | timestamptz | Moment colectare |

### 3.2 Colectare per sursă
| Sursă | Metodă | Tool | API? |
|---|---|---|---|
| Site propriu | Scraping PDP + feed dacă există | Apify / custom | Rar |
| eMAG | Scraping listing + PDP | custom cu rate-limit | Nu public |
| Modificări punctuale | Change-detection | Visualping, Distill | Da |

### 3.3 Model de date ERP
```sql
product_ext(id, competitor_id, product_url, sku_ext, gtin, title, brand,
  matched_internal_sku, UNIQUE(competitor_id, product_url))
stock_snapshot(id, product_ext_id, captured_at, stock_status, stock_qty,
  low_stock_flag, delivery_estimate, price, seller_name)
  -- INDEX (product_ext_id, captured_at DESC); append-only
```

### 3.4 Normalizare & matching
Curățare titlu; matching prioritar GTIN/EAN → brand+model → fuzzy (`pg_trgm` ≥0.85, sub prag = validare manuală).
Mapare `stock_status` la enum unificat; text livrare → zile numerice.

### 3.5 Alerte
- in_stock → out_of_stock (best-seller epuizat) → oportunitate.
- Reaprovizionare < 24h → cerere mare / lanț rapid.
- low_stock_flag ≥ 2 zile pe produs sub prețul nostru.
- OOS la ≥5 din 20 concurenți simultan → cerere de piață ridicată.

### 3.6 KPI & vizualizări
% in-stock/concurent, timp mediu reaprovizionare (boxplot), best-sellers estimați (OOS + restock rapid),
rată rupere stoc pe categorie (heatmap), trend disponibilitate 30 zile.

### 3.7 Riscuri & mitigare
| Risc | Mitigare |
|---|---|
| ToS scraping | Date publice, robots.txt, throttling, preferă feed/API |
| Blocare IP/captcha | Rate-limit, proxy rotativ legal, cadență scăzută |
| GDPR | Doar produs/stoc, fără date personale |
| stock_qty inexact | Marcat estimativ; best-seller pe semnale indirecte |

### 3.8 Pași de implementare
1. Inventar surse + robots.txt. 2. Tabele. 3. Pilot 3 concurenți + 1 categorie. 4. Normalizare + matching GTIN.
5. Snapshot la 6h (cron). 6. Alerte (Distill + SQL). 7. Dashboard. 8. Extindere la 20 + review lunar.

---

## 4. Merchandising & Conținut

*Presupuneri marcate [P].*

### 4.1 Schema de câmpuri
| Câmp | Tip | Descriere |
|---|---|---|
| product_url | text | URL canonic PDP |
| desc_length | int | Nr. caractere descriere |
| desc_has_specs_table | bool | Tabel specificații |
| bullet_count | int | Nr. USP-uri |
| image_count | int | Nr. imagini |
| has_video / has_360 | bool | Video / vizualizare 360° |
| bundle_flag | bool | Ofertă bundle |
| crosssell_count | int | Nr. produse similare/accesorii |
| breadcrumb_path / category_depth | text/int | Taxonomie |
| badges | json | „Reducere", „Nou", „Stoc limitat" |
| captured_at | timestamp | Moment extragere |

### 4.2 Colectare per sursă
| Sursă | Metodă | Tool | API? |
|---|---|---|---|
| eMAG | API seller (dacă ești seller) + scraping PDP | client custom + Scrapy/Playwright | API doar seller [P] |
| Site propriu | Feed public (Merchant/XML) sau scraping | Scrapy + Playwright | rar |
| Monitorizare schimbări | Change detection vizual | Hexowatch, Visualping | da |
| Analiză imagini/video | OCR + clasificare | Google Vision / Tesseract [P] | da |

### 4.3 Model de date ERP
```sql
ci_product(id, competitor_id, source, product_url, match_sku, title, category_path, category_depth)
ci_content_snapshot(id, product_id, captured_at, desc_length, bullet_count, image_count,
  has_video, has_360, bundle_flag, crosssell_count, badges, rating, review_count)
  -- INDEX (product_id, captured_at)
```

### 4.4 Normalizare & matching
Normalizare text (lowercase, diacritice, unități). Matching: EAN/GTIN → fuzzy brand+model+gramaj
(`pg_trgm` ≥0.85) → validare manuală 0.7–0.85. Taxonomie via `category_map`.

### 4.5 Alerte
- Concurent adaugă video/360 la un SKU unde noi n-avem.
- `image_count` ≥ 2× media noastră pe categorie.
- `desc_length` mediu concurent +30% față de snapshot anterior.
- Bundle nou pe SKU comun. Categorie nouă în breadcrumb.

### 4.6 KPI & vizualizări
Content richness score (imagini+video+bullets), % SKU cu video/360 (heatmap), adâncime taxonomie,
rată bundle & cross-sell (trend), gap de conținut (noi vs best-in-class).

### 4.7 Riscuri & mitigare
| Risc | Mitigare |
|---|---|
| ToS scraping | Date publice, rate-limit, feed-uri când există |
| robots.txt disallow | Respectă; sari peste path-uri interzise |
| GDPR (recenzii cu nume) | Doar agregate, fără PII |
| Anti-bot/IP ban | Proxy rotativ legal, throttling, Hexowatch |
| HTML instabil | Selectori versionați + alertă parsing fail |

### 4.8 Pași de implementare
1. Listă concurenți + URL-uri seed. 2. robots.txt/ToS. 3. Tabele. 4. Scrapere Scrapy/Playwright + client eMAG.
5. Hexowatch pe PDP prioritare. 6. Normalizare + matching. 7. Alerte + dashboard. 8. Pilot 2 săptămâni, calibrare.

---

## 5. SEO & Vizibilitate Organică

*Presupuneri marcate [P]. Nu scrapem SERP-ul Google direct (ToS) — folosim provideri cu date agregate.*

### 5.1 Schema de câmpuri
| Câmp | Tip | Descriere |
|---|---|---|
| domain | TEXT | Domeniu propriu (nu eMAG) |
| keyword | TEXT | Termen monitorizat |
| serp_position | SMALLINT | Poziție organică (1–100) |
| serp_url | TEXT | URL rankuit |
| search_volume | INT | Volum lunar estimat [P] |
| est_traffic | INT | Trafic organic estimat/kw [P] |
| domain_rating | SMALLINT | Autoritate domeniu (0–100) |
| backlinks_total / ref_domains | BIGINT/INT | Profil linkuri |
| new_content_url / content_pub_date | TEXT/DATE | Conținut nou (din sitemap) |
| snapshot_date | DATE | Data colectării |

### 5.2 Colectare per sursă
| Sursă | Metodă | Tool (API?) |
|---|---|---|
| Ranking, DR, backlinks | API | Ahrefs API, Semrush API, SISTRIX, DataForSEO (toate DA) |
| Poziții SERP la scară | API | DataForSEO SERP API |
| Conținut nou / blog | Feed | `/sitemap.xml`, RSS |
| Propriul site (baseline) | API | Google Search Console API (doar site proprii) |

### 5.3 Model de date ERP
```sql
seo_keyword(id, keyword, search_volume, intent)
seo_ranking(competitor_id, keyword_id, serp_position, serp_url, est_traffic, snapshot_date,
  PK(competitor_id, keyword_id, snapshot_date))
seo_authority(competitor_id, domain_rating, backlinks_total, ref_domains, traffic_total, snapshot_date)
seo_content(competitor_id, url, title, content_pub_date, detected_at)
```

### 5.4 Normalizare & matching
Domenii: lowercase, strip `www.`, canonicalizare. Keywords: lowercase, diacritice normalizate, dedup sinonime.
Matching concurenți pe `domain`. Păstrează `source` per rând (metodologii de volum diferite [P]).

### 5.5 Alerte
- Concurent intră în top 3 pe keyword strategic. Scădere proprie ≥5 poziții (volum >500).
- `ref_domains` +10%/lună. ≥3 articole noi/săptămână pe blog. DR concurent depășește al nostru.

### 5.6 KPI & vizualizări
Share of Voice organic, trend poziție medie, heatmap keyword×concurent, evoluție DR & ref_domains, ritm conținut nou.

### 5.7 Riscuri & mitigare
| Risc | Mitigare |
|---|---|
| Scraping Google SERP | Doar API licențiate (DataForSEO/Ahrefs) |
| robots.txt | Verifică înainte de crawl sitemap |
| Estimări inexacte | Marchează [P], păstrează `source` |
| Rate limits API | Cache, batch nocturn, backoff |

### 5.8 Pași de implementare
1. Coș de keywords + 20 concurenți. 2. Provider API (DataForSEO cost-eficient [P]). 3. Tabele.
4. Job zilnic ranking + săptămânal authority. 5. Parser sitemap/RSS. 6. GSC baseline. 7. Alerte. 8. Dashboard.

---

## 6. Publicitate Plătită (Ads)

*Surse oficiale publice → risc legal scăzut prin design.*

### 6.1 Schema de câmpuri
| Câmp | Tip | Descriere |
|---|---|---|
| platform | ENUM | meta/google/tiktok |
| ad_id | VARCHAR | ID unic reclamă |
| creative_type | ENUM | image/video/carousel/search |
| headline / primary_text | TEXT | textele reclamei |
| cta | VARCHAR | Shop Now / Află mai mult |
| landing_url | TEXT | URL destinație (normalizat) |
| offer_type / offer_value | ENUM/DECIMAL | discount/bundle/free_shipping |
| first_seen / last_seen | DATE | start/final detectat |
| longevity_days | INT | last_seen − first_seen |
| keyword | VARCHAR | doar PPC search |
| est_cpc / est_budget | DECIMAL | estimat SpyFu/Adbeat |
| impressions_range | VARCHAR | din Meta (targeting UE) |

### 6.2 Colectare per sursă
| Sursă | Metodă | API | Tool |
|---|---|---|---|
| Meta Ad Library | API oficial (token) | Da, gratuit | Meta Ad Library API |
| Google Ads | export/scrape structurat | Nu (UI) | Google Ads Transparency Center |
| TikTok | UI/export | Parțial | TikTok Creative Center |
| PPC keywords + buget | API/export | Da | SpyFu, Adbeat |
| Cross-platform creative | export | Parțial | BigSpy |
> Toate oficiale/agregatori licențiați → **low-risk**. Bugetele sunt estimative, nu facturi reale.

### 6.3 Model de date ERP
```sql
ads_creative(ad_id, competitor_id, platform, creative_type, headline, primary_text, cta,
  landing_url, offer_type, offer_value, first_seen, last_seen, is_active, raw_json)
ads_ppc_keyword(id, competitor_id, keyword, est_cpc, est_budget, position, captured_at)
ads_snapshot_daily(snap_date, competitor_id, platform, active_ads, new_ads, killed_ads)
```

### 6.4 Normalizare & matching
URL: lowercase, elimină UTM, extrage domeniu+slug. Ofertă: regex pe text („-20%", „transport gratuit").
Matching creative între platforme: fuzzy headline (`pg_trgm` >0.7) + hash imagine (pHash). Legare la produs prin slug↔SKU.

### 6.5 Alerte
- >5 creative-uri noi/48h → campanie majoră. Reclamă activă >30 zile → winner validat.
- Ofertă „-X%" cu X ≥ pragul marjei. Concurent licitează pe keyword-ul nostru de brand. est_budget +40% MoM.

### 6.6 KPI & vizualizări
Share of Voice ads, longevitate medie creative (proxy performanță), heatmap ofertă×concurent×săptămână,
timeline campanii (Gantt), top keywords PPC disputate, mix canal (stacked bar).

### 6.7 Riscuri & mitigare
| Risc | Mitigare |
|---|---|
| Blocare scraping TikTok/Google | Preferă API/export oficial; rate-limit |
| Buget estimat inexact | Marcat „estimat", nu tratat ca fapt |
| Schimbare ToS agregatori | Doar planuri licențiate, fără date personale |
| Drift schema Meta API | `raw_json` + validare zilnică |

### 6.8 Pași de implementare
1. Token Meta Ad Library + test 3 concurenți. 2. Tabele + `pg_trgm`. 3. Ingestie zilnică Meta (ETL).
4. Google Transparency + TikTok (săptămânal). 5. SpyFu/Adbeat PPC. 6. Normalizare + matching. 7. Snapshot + alerte. 8. Dashboard.

---

## 7. Social Media & Influenceri

*Presupunere: profiluri publice IG/FB/TikTok/YouTube. Doar date agregate, fără PII de useri.*

### 7.1 Schema de câmpuri
| Câmp | Tip | Descriere |
|---|---|---|
| platform | ENUM | instagram/facebook/tiktok/youtube |
| handle | VARCHAR | @profil public |
| followers / following | BIGINT | abonați / urmăriți |
| posts_total / post_freq_7d | INT/DECIMAL | volum + frecvență |
| engagement_rate | DECIMAL | (likes+comments+shares)/followers |
| avg_likes / avg_comments | DECIMAL | medie ultimele 20 postări |
| top_hashtags | JSONB | listă + frecvență |
| influencer_handle / influencer_tier | VARCHAR/ENUM | partener + nano/micro/macro/mega |
| ugc_ratio | DECIMAL | % postări reshare useri |
| captured_at | TIMESTAMPTZ | momentul |

### 7.2 Colectare per sursă
| Sursă | Metodă | Tool (API?) |
|---|---|---|
| Instagram/FB public | Meta Graph API (Business/Public) | Meta Graph API (DA) |
| Cross-platform mentions | Social listening | Brandwatch, Talkwalker (DA) |
| Content viral/hashtag | API | BuzzSumo (DA) |
| Descoperire influenceri | API | HypeAuditor, Modash (DA) |
| YouTube | API oficial | YouTube Data API (DA) |
| TikTok public | profiluri publice | Modash/Talkwalker (parțial) |

### 7.3 Model de date ERP
```sql
social_profile(profile_id, competitor_id, platform, handle UNIQUE)
social_snapshot(snapshot_id, profile_id, followers, engagement_rate, post_freq_7d, captured_at,
  UNIQUE(profile_id, captured_at))
influencer_partnership(id, competitor_id, influencer_handle, tier, first_seen, last_seen)
hashtag_usage(id, profile_id, hashtag, freq, week)
```

### 7.4 Normalizare & matching
Handle-uri: lowercase, fără `@`. Engagement rate: formulă unică; normalizează prin z-score per platformă
(nu compara direct TikTok cu Instagram). Snapshot zilnic la aceeași oră (UTC).

### 7.5 Alerte
- Followers ±10% în 7 zile → boost/campanie. Engagement <1% (macro) sau spike >2× → viral/followeri falși.
- post_freq_7d 0 → >5 → lansare campanie. Influencer nou macro/mega → parteneriat major. Hashtag nou în top 3 la 3+ concurenți.

### 7.6 KPI & vizualizări
Share of Voice, engagement rate mediu, frecvență postare, parteneriate active, viteză creștere followers;
linie followers, heatmap hashtag×concurent, scatter engagement vs followers, timeline campanii.

### 7.7 Riscuri & mitigare
| Risc | Mitigare |
|---|---|
| Scraping contra ToS | Prioritizează API oficial; doar pagini publice |
| GDPR (PII useri) | Doar agregate, fără comentarii cu nume |
| Blocare IP / rate-limit | Backoff, API cu chei valide |
| Metrici gonflate (bot) | Cross-check authenticity score (HypeAuditor) |

### 7.8 Pași de implementare
1. Maparea handle-urilor. 2. Chei: Meta Graph, YouTube, 1 tool paid. 3. Tabele + conectori ETL.
4. Backfill + snapshot zilnic. 5. Normalizare + alerte. 6. Dashboard. 7. Review ToS/GDPR lunar.

---

## 8. Review-uri & Reputație

*Agregat, fără date personale ale recenzenților.*

### 8.1 Schema de câmpuri
| Câmp | Tip | Descriere |
|---|---|---|
| source | ENUM | trustpilot / google_business / emag / site_produs |
| rating_avg | DECIMAL(2,1) | Rating mediu |
| reviews_total / reviews_new_30d | INT | Volum + viteză |
| rating_distrib | JSONB | {1★..5★} agregat |
| sentiment_score | DECIMAL(3,2) | -1..+1 (NLP pe text agregat) |
| themes_top | JSONB | Teme recurente + pondere |
| complaints_rate | DECIMAL | % teme negative (livrare, retur, calitate) |
| response_rate / response_time_h | DECIMAL/INT | Reactivitate comerciant |
| snapshot_date | DATE | Data colectării |

### 8.2 Colectare per sursă
| Sursă | Metodă | Tool | API |
|---|---|---|---|
| Trustpilot | API oficial | Trustpilot API | Da |
| Google Business | Places API | Places API | Da (agregate) |
| eMAG produs | Feed public paginat | scraper dedicat | Nu (public) |
| Site propriu produs | Scraping structurat | Scrapy/Playwright | Nu |
| Menționări web | Brand monitoring | Mention, Google Alerts | Da |
| Sentiment | NLP pe text agregat | model sentiment RO | — |

### 8.3 Model de date ERP
```sql
fact_reputation_snapshot(id, competitor_id, source, rating_avg, reviews_total, reviews_new_30d,
  sentiment_score, complaints_rate, response_rate, response_time_h, snapshot_date,
  UNIQUE(competitor_id, source, snapshot_date))
dim_theme(id, theme, polarity)          -- livrare, pret, calitate...
fact_theme_weight(snapshot_id, theme_id, weight)
```

### 8.4 Normalizare & matching
Scalare rating 1–5. Matching concurent↔sursă prin `dim_competitor_source` (CUI, domeniu, seller_id eMAG),
fuzzy pe denumire. Teme normalizate la taxonomie fixă. Sentiment RO cu lexic normalizat pentru diacritice.

### 8.5 Alerte
- Rating scade ≥0.3 într-o lună. Viteză review-uri >2× media proprie 90 zile (campanie).
- complaints_rate >15% pe „livrare"/„calitate". sentiment_score < -0.2 două snapshot-uri. Menționare negativă nouă.

### 8.6 KPI & vizualizări
Rating mediu, sentiment net, volum/viteză, response_rate, complaints_rate; trend rating multi-concurent,
share of voice review-uri, heatmap teme×concurent, benchmark propriu vs mediană piață.

### 8.7 Riscuri & mitigare
| Risc | Mitigare |
|---|---|
| Blocare scraping eMAG | Preferă API; rate-limit, doar agregate publice |
| Date personale recenzenți | Doar agregate, fără nume/text atribuit |
| Ban IP | Rotire, cadență redusă, robots.txt |
| Rating fals/manipulat | Marchează spike-uri, verifică viteză |

### 8.8 Pași de implementare
1. `dim_competitor_source`. 2. Trustpilot + Google Places API. 3. Scraper agregat eMAG/site.
4. Mention + Google Alerts. 5. NLP sentiment + teme. 6. Snapshot zilnic. 7. Alerte. 8. Dashboard + benchmark.

---

## 9. Trafic & Audiență

> **Presupunere-cheie:** toate valorile sunt **ESTIMĂRI third-party** (marja ±15–40%, mai mare sub 50k vizite/lună).
> Folosim datele pentru *trend și ranking relativ*, nu cifre absolute.

### 9.1 Schema de câmpuri
| Câmp | Tip | Descriere |
|---|---|---|
| domain | TEXT | domeniul măsurat |
| period_month | DATE | luna de referință |
| visits_total / unique_visitors | BIGINT | vizite / vizitatori unici est. |
| pages_per_visit / avg_visit_duration_s / bounce_rate | NUMERIC/INT | engagement |
| share_direct/organic/paid/social/referral/mail | NUMERIC | split canale (%) |
| share_ro / top_geo_json | NUMERIC/JSONB | geografie |
| paid_keywords_cnt | INT | nr. cuvinte paid |
| audience_overlap_json | JSONB | overlap cu ceilalți 19 |
| data_source / confidence | TEXT/NUMERIC | sursă + scor 0–1 |

### 9.2 Colectare per sursă
| Sursă | Metodă | Tool (API?) |
|---|---|---|
| Vizite, canale, engagement, geo | REST pull lunar | SimilarWeb API (DA) |
| Paid/organic keywords, trend | API/export | Semrush .Trends (DA) |
| Cotă trafic rețea/țară | JSON public | Cloudflare Radar API (DA, gratuit) |
| Audience overlap | endpoint dedicat | SimilarWeb (DA) |

### 9.3 Model de date ERP
```sql
fact_traffic(id, competitor_id, period_month, visits_total, unique_visitors, bounce_rate,
  pages_per_visit, avg_visit_duration_s, data_source, confidence, ingested_at,
  UNIQUE(competitor_id, period_month, data_source))
fact_traffic_channel(fact_id, channel, share_pct)
fact_audience_overlap(competitor_id, peer_id, period_month, overlap_pct)
```

### 9.4 Normalizare & matching
Domeniu canonic (lowercase, strip www). O singură sursă autoritară/lună (SimilarWeb > Semrush) pentru evitarea
dublei numărători; restul pentru cross-check. Canale re-scalate la 100%. Ferestre glisante 3 luni pentru netezire.

### 9.5 Alerte
- Vizite ±25% MoM → campanie/sezonalitate. Share paid +10pp MoM → creștere PPC.
- Share organic −15% în 2 luni → posibil penalty (oportunitate). Overlap audience >40% → concurent prioritar.

### 9.6 KPI & vizualizări
Share of traffic (bară stivuită), trend vizite 12 luni, mix canale (heatmap), hartă RO + top geo,
matrice overlap audience, tabel „movers" MoM cu semnal confidence.

### 9.7 Riscuri & mitigare
| Risc | Mitigare |
|---|---|
| Date estimate, nu exacte | Etichetă „EST ±%", trend relativ, `confidence` |
| ToS/rate-limit API | Doar API oficiale, throttling |
| Domenii mici = zgomot | Prag min. vizite, netezire 3 luni |
| Divergență surse | Sursă autoritară + cross-check, log discrepanțe |

### 9.8 Pași de implementare
1. Chei SimilarWeb/Semrush/Cloudflare. 2. Schema + 20 domenii. 3. ETL lunar + normalizare.
4. Istoric + confidence. 5. SQL views KPI. 6. Alerte. 7. Dashboard. 8. Backfill 12 luni + cross-source.

---

## 10. Logistică & Livrare

*Presupunere: cei 20 au pagini publice „Livrare"/„Retur" + profil de vânzător eMAG.*

### 10.1 Schema de câmpuri
| Câmp | Tip | Descriere |
|---|---|---|
| source | enum | site_propriu / emag |
| shipping_cost | numeric(6,2) | Cost transport standard (RON) |
| free_ship_threshold | numeric(8,2) | Prag transport gratuit; NULL=inexistent |
| delivery_time_min/max | int | Zile lucrătoare estimate |
| couriers[] | text[] | FAN, Sameday, Cargus, DPD |
| locker_option / same_day / cod_available | bool | easybox / ziua curentă / ramburs |
| return_days | int | Zile drept retur (legal min. 14) |
| return_cost_bearer | enum | client / comerciant |
| warranty_months | int | Garanție declarată |
| captured_at | timestamptz | Marcaj temporal |

### 10.2 Colectare per sursă
| Sursă | Metodă | Tool | API? |
|---|---|---|---|
| Site – pagini livrare/retur | change detection + scraping | Visualping/Distill + Python | Nu (public) |
| Checkout public | scraping pas coș fără finalizare | Playwright | Nu |
| eMAG marketplace | scraping fișă vânzător + verificare manuală | custom | Nu oficial |

### 10.3 Model de date ERP
```sql
ci_logistics_snapshot(id, competitor_id, source, shipping_cost, free_ship_threshold,
  delivery_time_min, delivery_time_max, locker_option, same_day, cod_available,
  return_days, return_cost_bearer, warranty_months, raw_html_hash, captured_at)
ci_courier(snapshot_id, courier_name)
-- append-only pentru trend; INDEX (competitor_id, captured_at DESC)
```

### 10.4 Normalizare & matching
Curieri: dicționar canonic. Preț: extrage numeric, elimină „RON/lei". Prag gratuit normalizat
(„gratuită peste 200 lei" → 200.00). Matching produs pentru comparabilitate prag (EAN, fallback fuzzy).

### 10.5 Alerte
- Prag transport gratuit scade ≥15% sau sub media pieței. Same-day/locker nou introdus.
- Cost transport sub media −1 RON. Retur devine gratuit. Timp livrare max scade ≥1 zi.

### 10.6 KPI & vizualizări
Prag gratuit median piață, % concurenți cu same-day/locker, cost transport mediu, zile livrare medii,
% retur gratuit; heatmap concurent×curier, boxplot prag, trend cost, scatter cost vs timp livrare.

### 10.7 Riscuri & mitigare
| Risc | Mitigare |
|---|---|
| Anti-bot | rate-limit, user-agent onest, cache, verificare manuală |
| ToS eMAG | doar date publice, fără automatizare agresivă |
| GDPR | zero date personale; doar politici/prețuri |
| HTML schimbat | `raw_html_hash`, validare, alertă parsing fail |

### 10.8 Pași de implementare
1. Inventar URL-uri livrare/retur + profil eMAG. 2. Tabele. 3. Visualping/Distill pe pagini.
4. Scraping Playwright + normalizare. 5. Snapshot zilnic/săptămânal. 6. Verificare manuală lunară eMAG.
7. Dashboard + alerte. 8. Review trimestrial ToS.

---

## 11. Marketplace (eMAG)

**Business:** cum se poziționează pe canalul unde suntem și noi (buy-box, ranking, seller rating, fulfillment).

### 11.1 Schema de date
**A. Nivel ofertă (per produs, per moment):**
| Câmp | Descriere |
|------|-----------|
| emag_pnk | codul intern eMAG (cheie stabilă) |
| ean_gtin | cheie de matching |
| price / price_before | preț curent / preț tăiat |
| buybox_won / buybox_price | deține buy-box / prețul câștigător |
| nr_sellers / seller_name | câți vând același PNK / vânzătorul acestei oferte |
| is_emag_fulfillment / genius_eligible | FBE / Genius |
| in_stock / stock_level_hint | disponibilitate |
| est_ranking_in_category | poziția în listing |
| nr_reviews / rating | context |
| badges | „Top vânzător", „Reducere", „Nou" |
| captured_at | momentul |

**B. Nivel seller (periodic):** seller_rating, nr_seller_reviews, pct_positive, nr_products_listed,
top_categories, is_genius_seller, fbe_active, handling_time.

### 11.2 Colectare per sursă
| Ce | Metodă | Tool | Notă |
|----|--------|------|------|
| Preț + buy-box + seller pe PNK | scraping structurat | Dealavo (API), Price2Spy | Dealavo dă direct buy-box & seller |
| Ranking în categorie | scraping listing paginat | Apify | parsează ordinea ofertelor |
| Profil seller | scraping pagină vânzător | custom | pagina publică |
| Schimbări (buy-box, preț) | watcher + re-scrape | Visualping/Distill → webhook | PNK critice |
> eMAG nu are API public de competitive data → Dealavo (externalizează riscul ToS) sau scraping public.

### 11.3 Model de date ERP
```sql
emag_offer_observation(id, competitor_id, emag_pnk, ean_gtin, matched_product_id,
  product_name, brand, category, emag_offer_url, price, price_before, buybox_won,
  buybox_price, nr_sellers, seller_name, is_emag_fulfillment, genius_eligible,
  in_stock, stock_level_hint, est_ranking_in_category, nr_reviews, rating, badges,
  captured_at, raw_snapshot)
  -- INDEX (emag_pnk, captured_at), (competitor_id, captured_at)
emag_seller_snapshot(id, competitor_id, seller_rating, nr_seller_reviews, pct_positive,
  nr_products_listed, top_categories, is_genius_seller, fbe_active, handling_time, captured_at)
```

### 11.4 Normalizare & matching
PNK = cheie de aur pe eMAG (mai stabilă decât EAN pentru matching intern). buybox_won per (PNK, seller),
buybox_price = prețul câștigător global. Tabel de aliasuri seller → competitor_id. Compară „la paritate de livrare" (FBE vs propriu).

### 11.5 Alerte
- Pierdut buy-box. Concurent nou intră pe PNK-ul nostru. Undercut pe buy-box. Ranking scade >X poziții.
- Concurent out-of-stock (oportunitate). Seller nou agresiv. Concurent trece pe FBE.

### 11.6 KPI & vizualizări
Buy-box win rate (KPI central), share of offers, ranking tracker, seller scorecard, heatmap PNK×concurent, review velocity.

### 11.7 Riscuri & mitigare
| Risc | Mitigare |
|---|---|
| eMAG ToS scraping | Dealavo își asumă colectarea; scraping propriu blând, doar public |
| Anti-bot eMAG | rate limits mici, proxy rezidențial, colectare noaptea |
| Buy-box volatil | frecvență mai mare pe PNK critice (orar) |
| GDPR (feedback selleri) | doar agregate, fără nume/text |

### 11.8 Pași de implementare
1. Identifică PNK-urile relevante (prin EAN). 2. Dealavo API preț + buy-box + seller. 3. Scraper seller (săptămânal).
4. Scraper ranking (zilnic). 5. Alerte buy-box/undercut (prioritate 1). 6. Dashboard. 7. Frecvență diferențiată. 8. Leagă de firul Preț.

---

## 12. Email & CRM Marketing

*Colectat legal prin abonare cu adrese proprii de monitorizare (cont propriu) + surse publice.*

### 12.1 Schema de câmpuri
| Câmp | Tip | Descriere |
|---|---|---|
| email_id | uuid | ID unic mesaj |
| received_at | timestamptz | Data/ora recepție |
| from_name / from_addr | text | Sender vizibil + adresă |
| subject / preheader | text | Subiect + preview |
| campaign_type | enum | newsletter/promo/flow |
| flow_type | enum | welcome/abandoned_cart/win-back/browse/post-purchase |
| offer_type / discount_value / promo_code | enum/numeric/text | ofertă |
| cta_count / product_count | int | butoane / produse featured |
| has_countdown | bool | urgență/timer |
| esp_detected | text | ESP (din headere: Klaviyo, Mailchimp) |
| word_count / image_ratio | int/numeric | copy vs imagine |

### 12.2 Colectare per sursă
| Sursă | Metodă | Tool | API? |
|---|---|---|---|
| Newsletter propriu | IMAP parsing mailbox dedicat | Python `imaplib` + `mailparser` | Da (IMAP) |
| Frecvență/subiecte agregat | Arhive publice | Milled, MailCharts | Parțial |
| Monitoring inbox | SaaS | Owletter | Da (limitat) |
| ESP detection | Analiză headere/DKIM | Custom | — |
> Recomandat: **mailbox propriu + parser IMAP** ca sursă primară (control, legal); MailCharts/Milled pentru benchmark.

### 12.3 Model de date ERP
```sql
competitor_email(email_id, competitor_id, received_at, from_addr, subject, preheader,
  campaign_type, flow_type, offer_type, discount_value, promo_code, esp_detected,
  html_raw, word_count, ingested_at)
  -- INDEX (competitor_id, received_at)
email_flow_event(id, competitor_id, flow_type, trigger_action, step_no, delay_hours)
-- MATERIALIZED VIEW mv_email_frequency: count(*) per competitor_id, săptămână
```

### 12.4 Normalizare & matching
`competitor_id` prin mapare domeniu sender → brand. Ofertă: regex (`(\d{1,3})\s?%`, `\d+\s?lei`).
Dedup hash `(competitor_id, subject_normalized, date)`. Clasificare `flow_type` prin declanșator (cont propriu de test).

### 12.5 Alerte
- >5 emailuri/săptămână (agresivitate). Discount ≥30% (reacție preț). Cod promo nou → alertă în 15 min.
- Flow win-back lansat (churn în piață). Scădere >50% frecvență 2 săptămâni (pivot buget).

### 12.6 KPI & vizualizări
Heatmap frecvență (zi×oră), trend adâncime discount medie (%), share of voice inbox, distribuție offer_type,
mix flow-uri, tabel „cod promo activ".

### 12.7 Riscuri & mitigare
| Risc | Mitigare |
|---|---|
| ToS scraping | Preferă API + mailbox propriu |
| Date personale în header | Doar conținut brand, nu PII |
| Detectare cont test | Adrese reale, comportament natural |
| Tracking pixel | Strip pixeli, nu deschide remote |

### 12.8 Pași de implementare
1. Mailbox dedicat + adrese persona. 2. Abonare la 20 + trigger flow-uri (coș, browse). 3. Parser IMAP → tabele.
4. Regex ofertă + ESP detection. 5. MailCharts/Milled benchmark. 6. Views + alerte. 7. Dashboard. 8. Review lunar.

---

## 13. Tech Stack & Modificări Site

*Din cod public al paginii, headere HTTP și API-uri comerciale legale.*

### 13.1 Schema de câmpuri
| Câmp | Tip | Descriere |
|---|---|---|
| ecom_platform / platform_version | text | Magento, Shopify, PrestaShop, WooCommerce, custom |
| payment_providers | text[] | Stripe, PayU, Netopia, ramburs |
| analytics_tags | text[] | GA4, GTM, Facebook Pixel, Hotjar |
| chat_tool / ab_testing_tool | text | Zendesk/Intercom / Optimizely/VWO |
| cdn_hosting | text | Cloudflare, AWS, OVH |
| marketing_tech | text[] | Klaviyo, Mailchimp, connector eMAG |
| pagespeed_mobile | int | Scor 0-100 |
| lcp_ms / cls / inp | numeric | Core Web Vitals |
| tech_hash | text | amprentă stack (detectare schimbări) |
| detected_at | timestamptz | Data scanării |

### 13.2 Colectare per sursă
| Sursă | Metodă | Tool (API?) |
|---|---|---|
| Stack tehnologic | API | BuiltWith (DA), Wappalyzer (DA) |
| Amprentă cod sursă | Query snippet | PublicWWW (DA) |
| Viteză / CWV | API | Google PageSpeed Insights (DA, gratuit) |
| Istoric tehnologic | Dataset | HTTP Archive (BigQuery public) |
| Headere HTTP | Scraping ușor | `curl -I`, respectând robots.txt |
| Redesign | Snapshot | Wayback Machine + diff screenshot (Playwright) |

### 13.3 Model de date ERP
```sql
ci_tech_snapshot(id, competitor_id, ecom_platform, payment_providers, analytics_tags,
  chat_tool, ab_testing_tool, cdn_hosting, marketing_tech, pagespeed_mobile,
  lcp_ms, cls, inp, tech_hash, source, detected_at)
ci_tech_change(id, competitor_id, field, old_value, new_value, changed_at) -- diff pe tech_hash
```

### 13.4 Normalizare & matching
Dicționar canonicalizare (`"GA4" | "gtag" → GA4`). Domenii → competitor_id. `tech_hash = md5(sortat(platform+payments+analytics))`;
diferență → rând în `ci_tech_change`. Prioritate surse: BuiltWith > Wappalyzer > scraping manual.

### 13.5 Alerte
- Schimbare `ecom_platform` (migrare majoră). Provider de plată nou (ex. BNPL). `pagespeed_mobile` −15 puncte.
- Apariție tool A/B testing. LCP mobil >4000 ms la concurent = oportunitate.

### 13.6 KPI & vizualizări
Heatmap concurent×tehnologie, trend Core Web Vitals, timeline schimbări stack, share platforme e-commerce RO, leaderboard viteză.

### 13.7 Riscuri & mitigare
| Risc | Mitigare |
|---|---|
| Blocare IP | Preferă API; rate-limit, User-Agent onest |
| ToS scraping | Respectă robots.txt; doar date publice |
| Cost API | Scanare săptămânală, nu zilnică |
| Detectări false | Confirmare din 2 surse înainte de alertă |

### 13.8 Pași de implementare
1. Mapare domenii → concurenți. 2. PageSpeed Insights API (gratuit, quick win). 3. BuiltWith + Wappalyzer.
4. Calcul `tech_hash` + diff. 5. Cron săptămânal. 6. Alerte + dashboard. 7. Backfill HTTP Archive.

---

## 14. Corporate & Semnale de Piață

*Surse publice și legale. LinkedIn: doar consultare manuală/API oficial — scraping interzis de ToS.*

### 14.1 Schema de câmpuri
| Câmp | Tip | Descriere |
|---|---|---|
| cui | VARCHAR | CUI/CIF (ancoră RO) |
| signal_type | ENUM | hiring, funding, warehouse, store, acquisition, pr, financials |
| signal_date | DATE | Data evenimentului |
| role_title / role_dept / role_seniority | TEXT/ENUM | „Head of Marketplace" → semnal direcție |
| location | TEXT+geo | Oraș/județ (depozit/magazin) |
| funding_amount / investor | NUMERIC/TEXT | Rundă + investitor |
| revenue / net_profit / employees | NUMERIC | Bilanț anual ONRC/MF |
| yoy_revenue_pct | NUMERIC | Creștere calculată |
| source_url / confidence | TEXT/ENUM | Trasabilitate + high/med/low |

### 14.2 Colectare per sursă
| Sursă | Metodă | Tool | API |
|---|---|---|---|
| Bilanțuri financiare | Descărcare/parsare | Min. Finanțelor, Termene.ro, ListaFirme, RisCo | comercial |
| Finanțări | Feed/API | Crunchbase, Owler | Da (Enterprise) |
| Angajări/roluri | Scraping pagini carieră proprii | Playwright/Scrapy + eJobs/BestJobs | limitat |
| Depozite/magazine noi | Monitorizare + Maps | Google Alerts, Places API | Da (Places) |
| Știri/PR | RSS + alerte | Feedly, Google Alerts | Da |
| LinkedIn (roluri) | **NU scraping** — consultare manuală | — | ToS restrictiv |

### 14.3 Model de date ERP
```sql
ci_signal(id, competitor_id, signal_type, signal_date, payload JSONB,
  source_url, source_name, confidence, ingested_at)
  -- INDEX (signal_type, signal_date)
ci_financials(competitor_id, fiscal_year, revenue, net_profit, employees, source,
  PK(competitor_id, fiscal_year))
```
`payload JSONB` absoarbe schema variabilă (rol, sumă, locație) fără explozie de coloane.

### 14.4 Normalizare & matching
Ancoră unică: **CUI**. Normalizare nume (strip „SRL/SA", fuzzy `pg_trgm` >0.85). Monedă: conversie EUR/RON
la cursul BNR din `signal_date`. Dedup știri: hash titlu+dată. Roluri → taxonomie internă departamente.

### 14.5 Alerte
- C-level sau ≥3 roluri într-un departament / 30 zile → „pivot strategic". Finanțare ≥1M EUR → high.
- Depozit/magazin nou → expansiune. YoY >+30% sau profit negativ 2 ani. Achiziție/fuziune → escaladare imediată.

### 14.6 KPI & vizualizări
Heatmap „intensitate angajări" (concurent×departament), timeline evenimente (Gantt), bare revenue/profit/angajați,
hartă RO puncte logistice, scor „momentum" (funcție ponderată semnale ultimele 90 zile).

### 14.7 Riscuri & mitigare
| Risc | Mitigare |
|---|---|
| LinkedIn scraping | Interzis; doar consultare manuală/API oficial |
| Rate-limiting carieră | Delay, user-agent onest, robots.txt |
| Date personale angajați | Doar rol agregat, nu persoane |
| Bilanțuri neactualizate | Marcat `confidence`, refresh anual |
| ToS Crunchbase/Termene | Licență comercială validă |

### 14.8 Pași de implementare
1. `ci_competitor` + CUI-uri. 2. Ingestie bilanțuri (backfill 3 ani). 3. Google Alerts + Feedly.
4. Scraper pagini carieră (cron zilnic). 5. Crunchbase/Owler API. 6. Normalizare + dedup. 7. Alerte. 8. Dashboard + review trimestrial.

---

# Partea III — Recomandări de implementare la nivel de modul

1. **Începe cu P1 + quick wins** (Preț, eMAG, Ads) — impact direct pe vânzări, risc mic.
2. **O singură tabelă de matching** (`product_match`, cheie EAN/PNK) leagă toate firele — construiește-o devreme.
3. **Snapshot-uri append-only** peste tot → ai istoric și trend, nu doar starea curentă.
4. **Externalizează riscul ToS** unde se poate (Dealavo pentru eMAG, tool-uri licențiate pentru SEO/ads).
5. **Guvernanță de date:** confidence < prag → validare manuală, nu alerte automate.
6. **Un strat comun de conectori** (interfață unică: `collect() → normalize() → upsert()`) ca fiecare
   dimensiune să fie un plugin, nu cod duplicat.
7. **Alerting centralizat** (o singură tabelă `alert_rule` + un singur dispatcher pe Slack/email).
8. **Dashboards în Metabase** (gratuit, direct pe PostgreSQL) pentru start rapid.

> Următorul pas tehnic natural: transformarea acestui playbook în schema SQL consolidată +
> un conector-schelet (interfața `collect/normalize/upsert`) în repo-ul CFG-Sync.
