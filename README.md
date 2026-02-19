# Payer Landing Page Analysis — January 2026

Analysis of visitor traffic, booking conversion, and funnel performance for Headway's payer landing pages (`/coverage/*`) in January 2026.

---

## Questions Answered

1. How many visitors did payer landing pages receive in January 2026?
2. For each payer, what % of visitors ultimately booked (scheduled a phone consultation or full session)?
3. Of those who booked, what % had a confirmed first appointment (booked-to-confirmed)?
4. How does the payer landing page funnel compare to other landing page types?

---

## Key Findings

### Traffic & Conversion by Payer

| Payer | Visitors | Booking CVR | Booked→Confirmed | Visitor→Confirmed |
|---|---:|---:|---:|---:|
| anthem-bc | 3,635 | 22.7% | 68.2% | 15.5% |
| anthem-bcbs | 3,167 | 19.1% | 65.5% | 12.5% |
| cba | 1,605 | 18.6% | 64.5% | 12.0% |
| bookcaretexas | 1,574 | 19.2% | 62.6% | 12.0% |
| unitedhealthcare | 1,348 | 12.2% | 68.5% | 8.4% |
| bcbsminnesota | 739 | 12.6% | 69.9% | 8.8% |
| anthem | 564 | 20.2% | 72.8% | 14.7% |
| bcbsmassachusetts | 554 | 28.2% | 64.7% | 18.2% |
| horizon | 528 | 13.6% | 77.8% | 10.6% |
| bookcarearizona | 295 | 19.0% | 66.1% | 12.5% |
| bcbsil | 178 | 25.3% | 68.9% | 17.4% |
| bcbstx | 165 | 29.7% | 59.2% | 17.6% |
| **Total** | **~15,200** | **18.9%** | **66.6%** | **12.6%** |

### Highlights
- **Anthem variants dominate traffic** — anthem-bc + anthem-bcbs = ~45% of all payer page visitors
- **BCBS MA, BCBS TX, BCBS IL are top converters** (25–30% booking CVR)
- **UnitedHealthcare underperforms** at 12.2% booking CVR despite being 5th in traffic
- **Booked-to-confirmed rates are consistent** (62–73%) across all high-traffic payers — the confirmation step is driven by system-wide factors, not payer-specific dynamics
- **The primary lever is getting visitors to book**, not getting bookings confirmed

---

### Payer vs. Non-Payer Comparison

| Segment | Visitors | Booking CVR | Booked→Confirmed | Visitor→Confirmed |
|---|---:|---:|---:|---:|
| **Payer landing pages** | 15,100 | **19.0%** | **66.6%** | **12.6%** |
| Non-payer landing pages | 1,450,716 | 3.2% | 58.2% | 1.9% |

Payer visitors convert end-to-end at **6.6x** the rate of non-payer visitors.

---

### Step-by-Step Funnel (Payer Landing Pages)

| Step | Visitors | % of Total | Step-over-Step |
|---|---:|---:|---:|
| Visitor | 15,221 | 100% | — |
| Start intake | 11,297 | 74.2% | 74.2% |
| Complete intake | 10,372 | 68.1% | 91.8% |
| View provider | 7,792 | 51.2% | 75.1% |
| Match / click book | 3,898 | 25.6% | **50.0%** |
| Complete booking | 2,867 | 18.8% | 73.5% |

**Biggest bottleneck: provider → click book (50%)** — half of visitors who view a provider profile don't proceed to click book.

---

### Funnel Comparison Across Landing Page Types

| Landing Page | Visitors | Intake Start | Complete Intake | View Provider | Click Book | Booking CVR |
|---|---:|---:|---:|---:|---:|---:|
| **partner_landing_page** | 14,051 | 75.0% | 91.6% | 74.0% | 49.6% | **18.4%** |
| search_page | 24,351 | 47.6% | 100.5% | 96.5% | 55.5% | 20.9% |
| seo_landing_page | 11,421 | 37.5% | 94.1% | 95.8% | 38.7% | 10.6% |
| homepage | 382,357 | 17.0% | 93.0% | 111.3% | 48.0% | 7.4% |
| sem_landing_page | 126,958 | 54.5% | 92.5% | 82.2% | 28.2% | 6.6% |

- Payer pages have the **highest intake start rate** (75%) of any landing page type — visitors arrive with high intent
- The **view provider → click book drop-off is universal** but worst on SEM (28.2%) and best on search (55.5%)

---

## Methodology

**Data sources (all Snowflake / Headway data warehouse):**
- `REFINED.PRODUCT_EVENTS.FCT_AGORA_TRACK_COMBINED` — page-level events used to identify payer landing page visitors via `page_path ILIKE '/coverage/%'`
- `REFINED.PATIENTS.VISITORS` — visitor-level table with conversion flags and funnel step timestamps
- `REFINED.PATIENTS.PATIENT_SESSIONS` — session-level table used for landing page type segmentation

**Filters applied:**
- `bot_classification = 'Likely Human'`
- `is_headway_internal = FALSE`
- `is_spoofed = FALSE` / `ever_spoofed = FALSE`
- Date range: Jan 1 – Jan 31, 2026

**Conversion definitions:**
- **Booking**: `first_book_appointment_completed_at >= '2026-01-01'` OR `patient_first_booked_intake_call_at >= '2026-01-01'`
- **Confirmed**: `first_confirmed_appointment_confirmed_at >= '2026-01-01'` (provider confirmed appointment details)
- All metrics are time-scoped to on/after Jan 1 to avoid counting prior-period conversions

**Funnel step column mapping (VISITORS table):**

| Step | Column |
|---|---|
| Start intake | `FIRST_INTAKE_CARE_TYPE_VIEWED_AT` |
| Complete intake | `FIRST_INTAKE_RESULTS_VIEWED_AT` |
| View provider | `FIRST_PROVIDER_PAGE_VIEWED_AT` |
| Click book | `FIRST_BOOKING_BUTTON_CLICKED_AT` |
| Complete booking | `FIRST_BOOK_APPOINTMENT_COMPLETED_AT` or `PATIENT_FIRST_BOOKED_INTAKE_CALL_AT` |

**Caveats:**
- Booked-to-confirmed (66.6%) is a lower bound due to the ~30-day provider confirmation lag; the true rate will likely settle at ~75–80%
- Visitor counts at the payer level are not mutually exclusive (a visitor who hit both `/coverage/anthem-bc` and `/coverage/unitedhealthcare` appears in both rows)
- The overlap analysis shows 71% of payer page visitors *only* visited payer pages and converted at just 4.2% — the 19% aggregate rate is driven by the 29% who continued exploring the site

---

## Files

- [`analysis.md`](./analysis.md) — Full exploration log with all SQL queries, intermediate results, and detailed findings
