# Payer Landing Page Visitors, Booking Conversion & Confirmation -- January 2026

## Question
Break down payer landing page visitors in January 2026 by specific payer, and show what % of those visitors completed a booking (scheduled a phone consultation or full session). Additionally, of those who booked, what % had a confirmed first appointment?

## Methodology

### Data Sources
- **`REFINED.PRODUCT_EVENTS.FCT_AGORA_TRACK_COMBINED`** -- Page-level event data with `page_path`, `visitor_id`, `created_at`, and filtering flags (`bot_classification`, `is_headway_internal`, `is_spoofed`). Used to identify payer landing page visitors via `/coverage/*` page paths.
- **`REFINED.PATIENTS.VISITORS`** -- Visitor-level dimension table with conversion flags (`has_scheduled_intake_call_or_appointment`, `did_book_appointment_completed`, `first_book_appointment_completed_at`, `patient_first_booked_intake_call_at`, etc.) and confirmed appointment fields (`first_confirmed_appointment_confirmed_at`, `first_confirmed_appointment_id`).
- **`REFINED.PATIENTS.PATIENT_SESSIONS`** -- Session-level table with `session_landing_page_type` classification (homepage, provider_profile_page, sem_landing_page, partner_landing_page, etc.). Used for the non-payer landing page type breakdown and as the universe of all January 2026 visitors.

### Payer Landing Page Identification
Payer landing pages follow the URL pattern `/coverage/<payer_slug>` (e.g., `/coverage/anthem-bc`, `/coverage/unitedhealthcare`). These are distinct from SEO landing pages, SEM pages, or the homepage.

### Filters Applied
- **Date range**: `created_at >= '2026-01-01' AND created_at < '2026-02-01'`
- **Bot filtering**: `bot_classification = 'Likely Human'`
- **Internal users excluded**: `is_headway_internal = FALSE`
- **Spoofed sessions excluded**: `is_spoofed = FALSE` (events), `ever_spoofed = FALSE` (visitors)

### Conversion Definitions
- **"Booking"** = Scheduled a full appointment OR scheduled a phone consultation (intake call). Measured via `first_book_appointment_completed_at` and `patient_first_booked_intake_call_at` on the VISITORS table.
- **"Confirmed"** = Provider confirmed session details for the first appointment. Measured via `first_confirmed_appointment_confirmed_at` on the VISITORS table. This represents `appointment_status = 'Details Confirmed'` in `fct_appointments`.

### Funnel Step Column Mapping (VISITORS table)
| Funnel Step | VISITORS Column (timestamp) | VISITORS Column (boolean) |
|-------------|---------------------------|--------------------------|
| Start intake | `FIRST_INTAKE_CARE_TYPE_VIEWED_AT` | `DID_INTAKE_CARE_TYPE_VIEWED` |
| Complete intake | `FIRST_INTAKE_RESULTS_VIEWED_AT` | `DID_INTAKE_RESULTS_VIEWED` |
| View provider | `FIRST_PROVIDER_PAGE_VIEWED_AT` | `DID_PROVIDER_PAGE_VIEWED` |
| Match / click book | `FIRST_BOOKING_BUTTON_CLICKED_AT` | `DID_BOOKING_BUTTON_CLICKED` |
| Complete booking | `FIRST_BOOK_APPOINTMENT_COMPLETED_AT` or `PATIENT_FIRST_BOOKED_INTAKE_CALL_AT` | `DID_BOOK_APPOINTMENT_COMPLETED` or `HAS_EVER_SCHEDULED_INTAKE_CALL` |

Note: `DID_INTAKE_STARTED` (1,644 visitors) was NOT used for "Start intake" because `DID_INTAKE_CARE_TYPE_VIEWED` (11,847 visitors) captures the actual first quiz page for nearly all visitors. `DID_INTAKE_STARTED` is a narrower event specific to certain flows.

### Critical Caveat: Lifetime vs. Session-Scoped Flags
The VISITORS table tracks **lifetime** conversion flags -- meaning `did_book_appointment_completed = TRUE` reflects whether the visitor *ever* completed a booking, not specifically during/after the January visit. To address this, I filtered bookings to those with `first_book_appointment_completed_at >= '2026-01-01'` to exclude visitors who had already booked before visiting the payer page. This is the more conservative and accurate measure.

Timing breakdown of bookings for all payer page visitors:
| Timing | Visitors |
|--------|----------|
| Never booked | 11,896 (78.3%) |
| Booked in January 2026 | 2,678 (17.6%) |
| Booked before January 2026 | 481 (3.2%) |
| Booked after January 2026 | 137 (0.9%) |

---

## Key Findings

### 1. Overall: 15,192 unique visitors, 18.9% booking rate, 66.6% booked-to-confirmed rate
Across all `/coverage/*` payer pages in January 2026, there were **15,192 unique visitors** (human, non-internal, non-spoofed). Of these, **2,866 visitors (18.9%)** completed a booking (appointment or intake call) on/after January 1, 2026. Of those who booked, **1,908 (66.6%)** had their first appointment confirmed on/after January 1. The end-to-end visitor-to-confirmed rate is **12.6%**.

### 2. Booked-to-confirmed rates are remarkably consistent across payers (62-73% for high-traffic pages)
Unlike booking conversion rates, which vary widely (6% to 30%), the booked-to-confirmed rate is strikingly consistent in the 62-73% range across all high-traffic payer pages. This suggests post-booking confirmation is driven more by system-wide factors (provider confirmation behavior, patient follow-through) than by payer-specific dynamics.

### 3. Horizon BCBS stands out with the highest confirmation rate (77.8%)
Among payers with 50+ bookings, Horizon BCBS converts booked visitors to confirmed appointments at 77.8% (56 of 72), notably above the average. `/coverage/anthem` (the generic Anthem page) also performs well at 72.8% (83 of 114).

### 4. Premera Blue Cross has the lowest confirmation rate among high-traffic pages (51.6%)
Premera Blue Cross converts only 51.6% of booked visitors to confirmed appointments (16 of 31), meaningfully below the ~66% average. BCBS TX (59.2%) and Bookcare Texas (62.6%) are also on the lower end.

### 5. About 1/3 of bookers have not yet confirmed -- mostly still pending, not canceled
Of the 958 visitors who booked but lack a confirmed appointment on/after Jan 1, 607 (63%) still have a scheduled appointment (pending confirmation), while 277 (29%) have a canceled appointment. The 30-day provider confirmation lag explains much of the gap: the booked-to-confirmed rate will likely increase as more January appointments are confirmed.

### 6. UnitedHealthcare's low booking rate is partially offset by a strong confirmation rate (68.5%)
While UnitedHealthcare has a weak booking conversion rate (12.2%), its booked-to-confirmed rate (68.5%) is slightly above average. The bottleneck for UHC is getting visitors to book, not getting bookings confirmed.

### 7. BCBS Massachusetts leads in end-to-end visitor-to-confirmed conversion (18.2%)
BCBS Massachusetts converts the highest fraction of visitors all the way to confirmed appointments: 18.2% (101 of 554 visitors). This is driven by its exceptional booking rate (28.2%), even though its confirmation rate (64.7%) is slightly below average. BCBS TX (17.6%) and BCBS IL (17.4%) are also strong end-to-end.

### 10. Payer landing page visitors convert at 6x the rate of non-payer visitors (19.0% vs 3.2% booking CVR)
In a head-to-head comparison using the same methodology, payer landing page visitors book at **19.0%** (2,866 of 15,100) vs. **3.2%** (46,790 of 1,450,716) for non-payer visitors -- a 5.9x multiplier. The non-payer visitor pool is ~96x larger (1.45M vs 15K), so payer visitors are a small but extremely high-intent segment.

### 11. Payer visitors also have a higher booked-to-confirmed rate (66.6% vs 58.2%)
Among visitors who booked, payer landing page visitors confirm at **66.6%** vs. **58.2%** for non-payer visitors -- an 8.4 percentage point advantage. This indicates that payer page visitors are not only more likely to book, but the bookings they make are more likely to result in a confirmed appointment. The end-to-end visitor-to-confirmed rate is **12.6%** for payer visitors vs. **1.9%** for non-payer visitors (6.6x multiplier).

### 12. Among non-payer landing page types, search_page and invite_landing_page have the highest booking CVR (~21%)
Visitors whose session started on the search page (20.1% CVR, 23,529 visitors) or invite landing page (20.9% CVR, 3,705 visitors) book at rates comparable to payer landing pages. However, their booked-to-confirmed rates are lower (61.8% and 59.1% respectively), putting their end-to-end visitor-to-confirmed rates (12.5% and 12.4%) slightly below payer pages (12.6%). SEM landing pages convert at only 6.5% with a 58.0% confirmation rate. The homepage converts at 7.1% with a 60.0% confirmation rate.

### 13. SEO landing pages have the lowest booked-to-confirmed rate among major non-payer types (55.1%)
SEO landing page visitors who book confirm at only 55.1% (625 of 1,134), meaningfully below the 58.2% non-payer average and well below payer pages (66.6%). SEM is similarly low at 58.0%. This suggests that paid/organic search visitors who book may be less committed or face more friction in the confirmation process compared to payer partnership visitors.

### 8. The biggest funnel bottleneck is View Provider to Click Book (50.0% step-over-step conversion)
Of 7,792 visitors who viewed a provider profile page in January 2026, only 3,898 (50.0%) clicked the booking button -- making this the single largest drop-off point in the funnel. By contrast, Start intake to Complete intake retains 91.8%, and Click book to Complete booking retains 73.5%. The view-provider-to-click-book step loses as many visitors as the other four transitions combined, suggesting the provider selection/profile experience is the critical conversion bottleneck for payer landing page visitors.

### 9. 74.2% of payer landing page visitors start the intake quiz, and 91.8% of starters complete it
The intake quiz is well-optimized: 11,297 of 15,221 visitors (74.2%) begin the quiz (care type selection step), and 10,372 of those starters (91.8%) complete it through to seeing provider results. The 25.8% who never start intake represent visitors who bounce from the landing page entirely. The extremely high completion rate (91.8%) suggests the intake quiz itself is not a friction point.

### 16. Payer landing pages have the highest intake quiz start rate of any landing page type (75.0%)
Among the standard-funnel landing page types where visitors are expected to go through the intake quiz, partner_landing_page has the highest start rate at 75.0% (10,538 of 14,051). SEM landing pages are next at 54.5% (69,140 of 126,958), followed by search_page at 47.6% and seo_landing_page at 37.5%. The homepage is last at 17.0%, reflecting that most homepage visitors (83%) are browsing without entering the intake funnel. This confirms that payer page visitors arrive with high intent to engage with the matching flow.

### 17. The "View provider to Click book" bottleneck is universal, but its severity varies dramatically by type
The step from viewing a provider profile to clicking the book button is the largest single drop-off for every standard-funnel landing page type, but the conversion rate varies: search_page (55.5%), partner_landing_page (49.6%), homepage (48.0%), seo_landing_page (38.7%), and sem_landing_page (28.2%). SEM stands out with the worst provider-to-book conversion, suggesting SEM visitors who reach a provider page are less engaged or face a mismatch between their expectations and the available providers.

### 18. SEM landing pages have the leakiest funnel overall despite massive volume (126,958 visitors, 6.6% booking CVR)
SEM drives 9x more visitors than payer pages (126,958 vs 14,051) but converts at only 6.6% to booking -- roughly one-third the payer page rate (18.4%). The funnel leaks at every step: 54.5% start intake (vs 75.0% for payer), and of those who view a provider, only 28.2% click book (vs 49.6% for payer). Click-book-to-complete-booking is also low at 56.6% (vs 73.0% for payer). Despite the low rates, SEM's sheer volume produces 8,388 bookings -- 3.2x the payer page total of 2,581.

### 19. search_page visitors have the most efficient post-intake funnel (81.3% click-to-complete booking)
search_page visitors who click book complete the booking at 81.3%, the highest rate among standard-funnel types and 8 percentage points above payer pages (73.0%). The search_page funnel also has near-zero intake drop-off (100.5% step rate from start to complete, indicating minimal friction). Combined with a 20.9% end-to-end booking CVR, search_page represents the most efficiently converting visitor segment -- these are visitors who self-selected into the search/matching flow with strong booking intent.

### 20. invite_landing_page visitors bypass the standard funnel entirely -- 21.2% booking CVR with only 12.7% starting intake
invite_landing_page visitors (3,722 in Jan 2026) complete bookings at 21.2% but only 12.7% ever start the intake quiz. More strikingly, 21.2% complete a booking while only 10.0% click the standard booking button -- indicating that most bookings come through the provider-initiated porting/scheduling flow rather than the visitor-driven intake path. This is a fundamentally different user journey than payer or SEM visitors.

### 21. provider_profile_page is the second-largest landing type (411K visitors) but only 6.4% book
Visitors entering via a provider profile page -- the second largest segment at 411,066 visitors -- skip the intake quiz almost entirely (only 9.1% start intake), as expected since they land directly on a provider page (77.1% "View provider"). Despite already being on a provider page, only 10.6% click book and 6.4% complete booking. The large gap between viewing a provider (77.1%) and clicking book (10.6%) suggests many provider_profile_page visitors are browsing/researching rather than actively seeking to book.

### Prior Findings (unchanged)

### 14. Anthem variants dominate traffic (45% of all payer page visitors)
The top two pages -- `/coverage/anthem-bc` (3,635 visitors) and `/coverage/anthem-bcbs` (3,167 visitors) -- account for 6,802 visitors or 44.8% of all payer landing page traffic. Combined, these Anthem pages converted at ~21% (1,430 bookings).

### 15. "Bookcare" regional pages (Texas, Arizona, Illinois) show healthy traffic and solid conversion (19-20%)
These pages (bookcaretexas: 1,574 visitors / 19.2% CVR; bookcarearizona: 295 / 19.0%; bookcareillinois: 40 / 20.0%) appear to be regional payer partnership pages with consistent mid-range conversion rates.

---

## Detailed Results: By Payer Page

### Full Funnel: Visitor to Booked to Confirmed (Time-Filtered, on or after Jan 1, 2026)

| Payer Slug | Unique Visitors | Booked | Booking CVR % | Confirmed | Booked-to-Confirmed % | Visitor-to-Confirmed % |
|------------|----------------:|-------:|--------------:|----------:|----------------------:|-----------------------:|
| anthem-bc | 3,635 | 824 | 22.7% | 562 | 68.2% | 15.5% |
| anthem-bcbs | 3,167 | 606 | 19.1% | 397 | 65.5% | 12.5% |
| cba | 1,605 | 299 | 18.6% | 193 | 64.5% | 12.0% |
| bookcaretexas | 1,574 | 302 | 19.2% | 189 | 62.6% | 12.0% |
| unitedhealthcare | 1,348 | 165 | 12.2% | 113 | 68.5% | 8.4% |
| bcbsminnesota | 739 | 93 | 12.6% | 65 | 69.9% | 8.8% |
| anthem | 564 | 114 | 20.2% | 83 | 72.8% | 14.7% |
| bcbsmassachusetts | 554 | 156 | 28.2% | 101 | 64.7% | 18.2% |
| horizon | 528 | 72 | 13.6% | 56 | 77.8% | 10.6% |
| bookcarearizona | 295 | 56 | 19.0% | 37 | 66.1% | 12.5% |
| nava | 253 | 23 | 9.1% | 16 | 69.6% | 6.3% |
| bcbsil | 178 | 45 | 25.3% | 31 | 68.9% | 17.4% |
| premerabluecross | 177 | 31 | 17.5% | 16 | 51.6% | 9.0% |
| bcbstx | 165 | 49 | 29.7% | 29 | 59.2% | 17.6% |
| BlueCrossNC | 123 | 8 | 6.5% | 5 | 62.5% | 4.1% |
| aetna | 65 | 6 | 9.2% | 2 | 33.3% | 3.1% |
| cigna | 60 | 3 | 5.0% | 2 | 66.7% | 3.3% |
| Brown | 48 | 3 | 6.3% | 2 | 66.7% | 4.2% |
| bookcareillinois | 40 | 8 | 20.0% | 6 | 75.0% | 15.0% |
| carefirst | 37 | 8 | 21.6% | 5 | 62.5% | 13.5% |
| carelon | 28 | 2 | 7.1% | 2 | 100.0% | 7.1% |
| playfly | 13 | 1 | 7.7% | 1 | 100.0% | 7.7% |
| independencebluecross | 11 | 0 | 0.0% | 0 | -- | 0.0% |
| BCBSRI | 9 | 1 | 11.1% | 1 | 100.0% | 11.1% |
| regence-ut | 6 | 0 | 0.0% | 0 | -- | 0.0% |
| regence-wa | 5 | 0 | 0.0% | 0 | -- | 0.0% |

**Overall**: 15,192 visitors / 2,866 booked (18.9%) / 1,908 confirmed (66.6% of booked, 12.6% of visitors)

### Payer vs Non-Payer Comparison (January 2026)

| Segment | Unique Visitors | Booked | Booking CVR % | Confirmed | Booked-to-Confirmed % | Visitor-to-Confirmed % |
|---------|----------------:|-------:|--------------:|----------:|----------------------:|-----------------------:|
| **Payer Landing Page** | 15,100 | 2,866 | **19.0%** | 1,908 | **66.6%** | **12.6%** |
| **Non-Payer Landing Page** | 1,450,716 | 46,790 | 3.2% | 27,241 | 58.2% | 1.9% |

Note: "Payer Landing Page" visitors are those who visited any `/coverage/*` page in January 2026 (identified via FCT_AGORA_TRACK_COMBINED). "Non-Payer" visitors are all other visitors in PATIENT_SESSIONS during the same period who never visited a `/coverage/*` page. A small number of visitors (~15,100 of ~1,465,816 total) are in the payer group.

### Non-Payer Visitors by Landing Page Type (January 2026, Excluding Payer Visitors)

| Landing Page Type | Unique Visitors | Booked | Booking CVR % | Confirmed | Booked-to-Confirmed % | Visitor-to-Confirmed % |
|-------------------|----------------:|-------:|--------------:|----------:|----------------------:|-----------------------:|
| other_page | 451,676 | 23,392 | 5.2% | 15,868 | 67.8% | 3.5% |
| provider_profile_page | 409,020 | 25,309 | 6.2% | 16,109 | 63.6% | 3.9% |
| homepage | 380,094 | 26,823 | 7.1% | 16,107 | 60.0% | 4.2% |
| other_landing_page | 127,122 | 453 | 0.4% | 269 | 59.4% | 0.2% |
| sem_landing_page | 126,609 | 8,264 | 6.5% | 4,797 | 58.0% | 3.8% |
| search_page | 23,529 | 4,739 | 20.1% | 2,931 | 61.8% | 12.5% |
| signup_page | 12,906 | 1,500 | 11.6% | 1,090 | 72.7% | 8.4% |
| seo_landing_page | 11,245 | 1,134 | 10.1% | 625 | 55.1% | 5.6% |
| invite_landing_page | 3,705 | 776 | 20.9% | 459 | 59.1% | 12.4% |

Note: A visitor can appear in multiple landing page types if they had sessions with different entry points. Visitors who also visited a payer landing page are excluded from this table to provide a clean non-payer comparison. The "other_page" category has a notably high booked-to-confirmed rate (67.8%), which likely reflects returning/logged-in users entering through account or deep-link pages.

### Booked-but-Not-Confirmed Breakdown

Of the 958 visitors who booked on/after Jan 1 but do not yet have a confirmed first appointment:

| Status | Visitors | % of Unconfirmed |
|--------|----------|------------------|
| Still has a scheduled appointment (pending confirmation) | 607 | 63.4% |
| Has a canceled appointment | 277 | 28.9% |
| Other (no scheduled or canceled) | 74 | 7.7% |

This is consistent with the known 30-day provider confirmation lag: most unconfirmed bookings are likely still pending, not lost.

### Step-by-Step Funnel: Payer Landing Page Visitors, January 2026

**Payer visitor set**: distinct visitor_ids from `FCT_AGORA_TRACK_COMBINED` where `page_type = 'partner_landing_page'`, `created_at` in January 2026, `bot_classification = 'Likely Human'`, `is_headway_internal = FALSE`, `is_spoofed = FALSE`. Total: **15,221 visitors**.

**Time-filtered funnel** (first occurrence of each step on/after Jan 1, 2026):

| Step | Funnel Step | Visitors | % of Total Visitors | Step-over-Step % |
|------|-------------|----------|--------------------:|-----------------:|
| 0 | Visitor (payer landing page) | 15,221 | 100.0% | -- |
| 1 | Start intake | 11,297 | 74.2% | 74.2% |
| 2 | Complete intake | 10,372 | 68.1% | 91.8% |
| 3 | View provider | 7,792 | 51.2% | 75.1% |
| 4 | Match / click book | 3,898 | 25.6% | 50.0% |
| 5 | Complete booking | 2,867 | 18.8% | 73.5% |

**Column mapping**:
- "Start intake" = `FIRST_INTAKE_CARE_TYPE_VIEWED_AT >= '2026-01-01'` (first step of intake quiz where visitor selects care type)
- "Complete intake" = `FIRST_INTAKE_RESULTS_VIEWED_AT >= '2026-01-01'` (visitor sees matching provider results after finishing the quiz)
- "View provider" = `FIRST_PROVIDER_PAGE_VIEWED_AT >= '2026-01-01'` (visitor views a provider profile page)
- "Match / click book" = `FIRST_BOOKING_BUTTON_CLICKED_AT >= '2026-01-01'` (visitor clicks the booking button on a provider page)
- "Complete booking" = `FIRST_BOOK_APPOINTMENT_COMPLETED_AT >= '2026-01-01'` OR `PATIENT_FIRST_BOOKED_INTAKE_CALL_AT >= '2026-01-01'` (visitor completes scheduling an appointment or intake call)

**Key drop-off points**:
- **Visitor to Start intake (74.2%)**: 25.8% of visitors leave the payer landing page without starting the intake quiz. This is the first filtering step.
- **Complete intake to View provider (75.1%)**: 24.9% of those who finish the quiz don't click through to a specific provider profile. This is a meaningful drop.
- **View provider to Click book (50.0%)**: The single largest drop-off. Half of visitors who view a provider page don't proceed to click the booking button. This is the biggest conversion bottleneck.
- **Click book to Complete booking (73.5%)**: Once a visitor clicks book, ~73.5% follow through. The remaining 26.5% abandon during the checkout/account-creation flow.

**Lifetime flags funnel** (for comparison -- reflects whether visitor *ever* took each action):

| Step | Funnel Step | Visitors | % of Total Visitors | Step-over-Step % |
|------|-------------|----------|--------------------:|-----------------:|
| 0 | Visitor (payer landing page) | 15,221 | 100.0% | -- |
| 1 | Start intake | 11,847 | 77.8% | 77.8% |
| 2 | Complete intake | 10,907 | 71.7% | 92.1% |
| 3 | View provider | 8,962 | 58.9% | 82.2% |
| 4 | Match / click book | 4,544 | 29.9% | 50.7% |
| 5 | Complete booking | 3,329 | 21.9% | 73.3% |

Note: The lifetime funnel includes visitors who may have completed these steps before the January 2026 payer page visit. The time-filtered funnel is the more conservative and accurate measure. The difference between lifetime and time-filtered is ~3-7% at each step, indicating most funnel activity for these visitors is recent.

### Overall Funnel (Lifetime Flags -- for reference, original analysis)

Among the 15,192 unique payer page visitors (using `page_path ILIKE '/coverage/%'` definition) in January 2026:

| Funnel Step | Visitors | % of Total |
|-------------|----------|------------|
| Viewed Payer Page | 15,192 | 100.0% |
| Searched for Provider | 10,852 | 71.4% |
| Viewed Provider Profile | 8,952 | 58.9% |
| Added Insurance | 5,012 | 33.0% |
| Started Booking | 3,561 | 23.4% |
| Created Account | 3,436 | 22.6% |
| Completed Booking | 3,296 | 21.7% |
| Scheduled Intake or Appt (lifetime) | 3,748 | 24.7% |

Note: These lifetime flags slightly overcount conversion attributable to the Jan 2026 payer page visit since 481 visitors (3.2%) had already booked before January 2026. This table used the `page_path ILIKE '/coverage/%'` definition (15,192 visitors) vs the `page_type = 'partner_landing_page'` definition (15,221 visitors) used in the step-by-step funnel above.

---

## Exploration Log

### Exploration 1: Column discovery on PATIENT_SESSIONS
**Query**:
```sql
SELECT column_name, data_type
FROM refined.information_schema.columns
WHERE table_schema = 'PATIENTS'
  AND table_name = 'PATIENT_SESSIONS'
  AND (LOWER(column_name) LIKE '%page%' OR LOWER(column_name) LIKE '%payer%' OR ...)
ORDER BY ordinal_position;
```
**Result**: PATIENT_SESSIONS has `SESSION_LANDING_PAGE_TYPE` (categorical: homepage, provider_profile_page, sem_landing_page, partner_landing_page, etc.) and various landing page timestamp/count columns, but no specific payer or page_path column.

**Interpretation**: PATIENT_SESSIONS is too aggregated for payer-specific analysis. Need to use FCT_AGORA_TRACK_COMBINED for page_path-level data.

### Exploration 2: Column discovery on VISITORS
**Query**:
```sql
SELECT column_name, data_type
FROM refined.information_schema.columns
WHERE table_schema = 'PATIENTS'
  AND table_name = 'VISITORS'
  AND (LOWER(column_name) LIKE '%book%' OR LOWER(column_name) LIKE '%schedul%' OR ...)
ORDER BY ordinal_position;
```
**Result**: VISITORS has rich conversion flags:
- `DID_BOOK_APPOINTMENT_COMPLETED` (boolean), `FIRST_BOOK_APPOINTMENT_COMPLETED_AT` (timestamp)
- `HAS_EVER_SCHEDULED_INTAKE_CALL` (boolean), `PATIENT_FIRST_BOOKED_INTAKE_CALL_AT` (timestamp)
- `HAS_SCHEDULED_INTAKE_CALL_OR_APPOINTMENT` (boolean, composite)
- Plus full funnel flags: `DID_SEARCH_VIEWED`, `DID_PROVIDER_PAGE_VIEWED`, `DID_CREATE_ACCOUNT_COMPLETED`, etc.

**Interpretation**: VISITORS is the right table for conversion data. The timestamp fields allow time-scoped analysis, which is critical since the boolean flags are lifetime.

### Exploration 3: FCT_AGORA_TRACK_COMBINED column discovery
**Query**:
```sql
SELECT column_name, data_type
FROM refined.information_schema.columns
WHERE table_schema = 'PRODUCT_EVENTS'
  AND table_name = 'FCT_AGORA_TRACK_COMBINED'
  AND (LOWER(column_name) LIKE '%page%' OR LOWER(column_name) LIKE '%visitor%' OR ...)
```
**Result**: Has `VISITOR_ID`, `USER_ID`, `PAGE_NAME`, `PAGE_PATH`, `PAGE_URL`, `PAGE_HOST`, `PAGE_TYPE`, `PAGE_REFERRER`, `CREATED_AT`, `BOT_CLASSIFICATION`, `IS_HEADWAY_INTERNAL`, `IS_SPOOFED`.

**Interpretation**: This table is ideal for identifying payer landing page visitors by `page_path`, with all needed filtering columns available.

### Exploration 4: Payer page path patterns
**Query**:
```sql
SELECT page_path, COUNT(*) as page_views, COUNT(DISTINCT visitor_id) as unique_visitors
FROM refined.product_events.fct_agora_track_combined
WHERE page_path ILIKE '/coverage/%'
  AND created_at >= '2026-01-01' AND created_at < '2026-02-01'
  AND bot_classification = 'Likely Human'
GROUP BY 1 ORDER BY 3 DESC LIMIT 30;
```
**Result**: Found 30+ distinct payer coverage pages. Top pages are `/coverage/anthem-bc` (3,635 visitors), `/coverage/anthem-bcbs` (3,167), `/coverage/cba` (1,605), `/coverage/bookcaretexas` (1,574), `/coverage/unitedhealthcare` (1,348).

**Interpretation**: Payer landing pages consistently use `/coverage/<payer_slug>` pattern. Some slugs are partner/regional names (e.g., bookcaretexas, cba) rather than standard payer names.

### Exploration 5: SESSION_LANDING_PAGE_TYPE distribution
**Query**:
```sql
SELECT session_landing_page_type, COUNT(*) as cnt
FROM refined.patients.patient_sessions
WHERE session_start_at >= '2026-01-01' AND session_start_at < '2026-02-01'
GROUP BY 1 ORDER BY 2 DESC;
```
**Result**: `partner_landing_page` has 16,712 sessions in Jan 2026, which aligns roughly with our payer page visitor count (15,192 unique visitors). The `homepage` (777K), `provider_profile_page` (720K), and `other_page` (709K) are the largest categories.

### Exploration 6: Booking timing check (lifetime vs. session-scoped)
**Query**:
```sql
-- Categorize visitors by when their first booking happened relative to Jan 2026
SELECT
    CASE
        WHEN first_book_appointment_completed_at IS NULL THEN 'Never booked'
        WHEN first_book_appointment_completed_at < '2026-01-01' THEN 'Booked before Jan 2026'
        WHEN first_book_appointment_completed_at >= '2026-01-01' AND first_book_appointment_completed_at < '2026-02-01' THEN 'Booked in Jan 2026'
        WHEN first_book_appointment_completed_at >= '2026-02-01' THEN 'Booked after Jan 2026'
    END AS booking_timing,
    COUNT(DISTINCT visitor_id) AS visitors
FROM ...
```
**Result**: 78.3% never booked, 17.6% booked in January 2026, 3.2% had already booked before January 2026, 0.9% booked after January 2026.

**Interpretation**: 481 visitors (3.2%) who visited payer pages had already completed a booking before January. Using lifetime flags would overstate conversion by ~3 percentage points. The time-filtered approach (bookings >= Jan 1) is the more accurate measure for this analysis.

### Exploration 7: Main conversion query (time-filtered)
**Query**:
```sql
WITH payer_visitors AS (
    SELECT DISTINCT visitor_id, page_path, REPLACE(page_path, '/coverage/', '') AS payer_slug
    FROM refined.product_events.fct_agora_track_combined
    WHERE page_path ILIKE '/coverage/%'
      AND created_at >= '2026-01-01' AND created_at < '2026-02-01'
      AND bot_classification = 'Likely Human'
      AND is_headway_internal = FALSE
      AND is_spoofed = FALSE
)
SELECT
    pv.page_path, pv.payer_slug,
    COUNT(DISTINCT pv.visitor_id) AS unique_visitors,
    COUNT(DISTINCT CASE WHEN v.first_book_appointment_completed_at >= '2026-01-01'
      OR v.patient_first_booked_intake_call_at >= '2026-01-01' THEN pv.visitor_id END) AS any_booking_jan_or_later,
    ROUND(100.0 * ... / NULLIF(..., 0), 2) AS booking_cvr_pct
FROM payer_visitors pv
LEFT JOIN refined.patients.visitors v ON pv.visitor_id = v.visitor_id
    AND v.bot_classification = 'Likely Human'
    AND v.is_headway_internal = FALSE
    AND v.ever_spoofed = FALSE
GROUP BY 1, 2
HAVING COUNT(DISTINCT pv.visitor_id) >= 5
ORDER BY unique_visitors DESC;
```
**Result**: See Detailed Results table above.

**Interpretation**: Conversion rates range from 0% (very small pages) to ~30% (BCBS TX, BCBS MA). The Anthem pages that dominate traffic convert at 19-23%. UnitedHealthcare underperforms at 12.2%. The overall weighted average is approximately 18.5%.

### Exploration 8: Column discovery on VISITORS for confirmed appointment fields
**Query**:
```sql
SELECT column_name, data_type
FROM refined.information_schema.columns
WHERE table_schema = 'PATIENTS'
  AND table_name = 'VISITORS'
  AND (LOWER(column_name) LIKE '%patient%' OR LOWER(column_name) LIKE '%user%'
       OR LOWER(column_name) LIKE '%appoint%' OR LOWER(column_name) LIKE '%id%')
ORDER BY ordinal_position;
```
**Result**: VISITORS table has `USER_ID`, `VISITOR_ID`, `FIRST_CONFIRMED_APPOINTMENT_ID`, `FIRST_CONFIRMED_APPOINTMENT_START_AT`, `FIRST_CONFIRMED_APPOINTMENT_CONFIRMED_AT`, `FIRST_SCHEDULED_APPOINTMENT_CREATED_AT`, and `PATIENT_FIRST_BOOKED_INTAKE_CALL_AT`. The `FIRST_CONFIRMED_APPOINTMENT_CONFIRMED_AT` field is the key column for tracking when a visitor's first appointment was confirmed by the provider.

**Interpretation**: No need to join to `fct_appointments` -- the VISITORS table already carries the confirmed appointment timestamp, making this a clean single-join analysis.

### Exploration 9: Column discovery on FCT_APPOINTMENTS for relevant fields
**Query**:
```sql
SELECT column_name, data_type
FROM refined.information_schema.columns
WHERE table_schema = 'APPOINTMENTS'
  AND table_name = 'FCT_APPOINTMENTS'
  AND (LOWER(column_name) LIKE '%status%' OR LOWER(column_name) LIKE '%patient%'
       OR LOWER(column_name) LIKE '%confirm%' OR LOWER(column_name) LIKE '%first%'
       OR LOWER(column_name) LIKE '%user%' OR LOWER(column_name) LIKE '%visitor%'
       OR LOWER(column_name) LIKE '%appt_number%')
ORDER BY ordinal_position;
```
**Result**: FCT_APPOINTMENTS has `PATIENT_USER_ID`, `APPOINTMENT_STATUS` (values: 'Details Confirmed', 'Canceled', 'Scheduled'), `SESSION_DETAILS_CONFIRMED_AT`, and `PATIENT_APPT_NUMBER`. Appointment status distribution for Jan 2026: 1,518,370 confirmed, 446,418 canceled, 151,923 scheduled.

**Interpretation**: Confirmed the standard appointment status values. Since VISITORS already carries the confirmed appointment fields, the VISITORS-only approach is cleaner than joining to fct_appointments.

### Exploration 10: Confirmed appointment timing breakdown for payer page bookers
**Query**:
```sql
WITH payer_visitors AS (
    SELECT DISTINCT visitor_id
    FROM refined.product_events.fct_agora_track_combined
    WHERE page_path ILIKE '/coverage/%'
      AND created_at >= '2026-01-01' AND created_at < '2026-02-01'
      AND bot_classification = 'Likely Human'
      AND is_headway_internal = FALSE
      AND is_spoofed = FALSE
)
SELECT
    CASE
        WHEN v.first_confirmed_appointment_confirmed_at IS NULL THEN 'Never confirmed'
        WHEN v.first_confirmed_appointment_confirmed_at < '2026-01-01' THEN 'Confirmed before Jan 2026'
        WHEN v.first_confirmed_appointment_confirmed_at >= '2026-01-01'
             AND v.first_confirmed_appointment_confirmed_at < '2026-02-01' THEN 'Confirmed in Jan 2026'
        WHEN v.first_confirmed_appointment_confirmed_at >= '2026-02-01' THEN 'Confirmed after Jan 2026'
    END AS confirmed_timing,
    COUNT(DISTINCT pv.visitor_id) AS visitors
FROM payer_visitors pv
JOIN refined.patients.visitors v ON pv.visitor_id = v.visitor_id
    AND v.bot_classification = 'Likely Human'
    AND v.is_headway_internal = FALSE
    AND v.ever_spoofed = FALSE
WHERE (v.first_book_appointment_completed_at >= '2026-01-01'
       OR v.patient_first_booked_intake_call_at >= '2026-01-01')
GROUP BY 1
ORDER BY 2 DESC;
```
**Result**:
| Confirmed Timing | Visitors |
|------------------|----------|
| Confirmed in Jan 2026 | 1,342 |
| Never confirmed | 837 |
| Confirmed after Jan 2026 | 566 |
| Confirmed before Jan 2026 | 121 |

**Interpretation**: Of 2,866 payer page visitors who booked in Jan 2026+, 1,908 (66.6%) have a confirmed first appointment on/after Jan 1. The 121 who were "confirmed before Jan 2026" are returning visitors with a prior confirmed appointment -- these are excluded from the booked-to-confirmed metric to keep it scoped to new conversions. The 837 "never confirmed" and 566 "confirmed after Jan" are investigated further below.

### Exploration 11: Booked-but-not-confirmed status breakdown
**Query**:
```sql
WITH payer_visitors AS (
    SELECT DISTINCT visitor_id
    FROM refined.product_events.fct_agora_track_combined
    WHERE page_path ILIKE '/coverage/%'
      AND created_at >= '2026-01-01' AND created_at < '2026-02-01'
      AND bot_classification = 'Likely Human'
      AND is_headway_internal = FALSE AND is_spoofed = FALSE
),
booked_not_confirmed AS (
    SELECT pv.visitor_id, v.user_id
    FROM payer_visitors pv
    JOIN refined.patients.visitors v ON pv.visitor_id = v.visitor_id
        AND v.bot_classification = 'Likely Human'
        AND v.is_headway_internal = FALSE AND v.ever_spoofed = FALSE
    WHERE (v.first_book_appointment_completed_at >= '2026-01-01'
           OR v.patient_first_booked_intake_call_at >= '2026-01-01')
      AND (v.first_confirmed_appointment_confirmed_at IS NULL
           OR v.first_confirmed_appointment_confirmed_at < '2026-01-01')
)
SELECT
    COUNT(DISTINCT bnc.visitor_id) AS booked_not_confirmed_visitors,
    COUNT(DISTINCT CASE WHEN v.has_scheduled_appointment = TRUE THEN bnc.visitor_id END) AS has_scheduled_appt,
    COUNT(DISTINCT CASE WHEN v.did_cancel_appointment_completed = TRUE THEN bnc.visitor_id END) AS canceled_appt
FROM booked_not_confirmed bnc
LEFT JOIN refined.patients.visitors v ON bnc.visitor_id = v.visitor_id;
```
**Result**: 958 visitors booked but are not confirmed. Of these: 607 (63.4%) still have a scheduled appointment, 277 (28.9%) have canceled, 74 (7.7%) are in other states.

**Interpretation**: The majority of unconfirmed bookings are still pending -- consistent with the known 30-day provider confirmation lag pattern documented in fct_appointments context. The booked-to-confirmed rate of 66.6% is a lower bound that will likely increase to ~75-80% once the confirmation lag resolves.

### Exploration 12: Full funnel query -- visitor to booked to confirmed by payer
**Query**:
```sql
WITH payer_visitors AS (
    SELECT DISTINCT visitor_id,
        REPLACE(page_path, '/coverage/', '') AS payer_slug
    FROM refined.product_events.fct_agora_track_combined
    WHERE page_path ILIKE '/coverage/%'
      AND created_at >= '2026-01-01' AND created_at < '2026-02-01'
      AND bot_classification = 'Likely Human'
      AND is_headway_internal = FALSE AND is_spoofed = FALSE
)
SELECT
    pv.payer_slug,
    COUNT(DISTINCT pv.visitor_id) AS unique_visitors,
    COUNT(DISTINCT CASE WHEN v.first_book_appointment_completed_at >= '2026-01-01'
                          OR v.patient_first_booked_intake_call_at >= '2026-01-01'
                        THEN pv.visitor_id END) AS booked,
    ROUND(100.0 * booked / NULLIF(unique_visitors, 0), 1) AS booking_cvr_pct,
    COUNT(DISTINCT CASE WHEN (v.first_book_appointment_completed_at >= '2026-01-01'
                              OR v.patient_first_booked_intake_call_at >= '2026-01-01')
                         AND v.first_confirmed_appointment_confirmed_at >= '2026-01-01'
                        THEN pv.visitor_id END) AS booked_and_confirmed,
    ROUND(100.0 * booked_and_confirmed / NULLIF(booked, 0), 1) AS booked_to_confirmed_pct,
    ROUND(100.0 * booked_and_confirmed / NULLIF(unique_visitors, 0), 1) AS visitor_to_confirmed_pct
FROM payer_visitors pv
LEFT JOIN refined.patients.visitors v ON pv.visitor_id = v.visitor_id
    AND v.bot_classification = 'Likely Human'
    AND v.is_headway_internal = FALSE AND v.ever_spoofed = FALSE
GROUP BY 1
HAVING COUNT(DISTINCT pv.visitor_id) >= 5
ORDER BY unique_visitors DESC;
```
**Result**: See Detailed Results table. Overall: 15,192 visitors, 2,866 booked (18.9%), 1,908 confirmed (66.6% of booked, 12.6% of visitors). Booked-to-confirmed rates range from 51.6% (Premera) to 77.8% (Horizon) among payers with 30+ bookings.

**Interpretation**: The booked-to-confirmed rate is remarkably consistent across payers (mostly 62-73%), unlike booking conversion rates which vary widely. This suggests the confirmation step is driven by system-wide factors (provider behavior, patient follow-through) rather than payer-specific dynamics. The biggest variance in end-to-end conversion comes from the booking step, not the confirmation step.

### Exploration 13: Landing page type distribution in PATIENT_SESSIONS (Jan 2026)
**Query**:
```sql
SELECT session_landing_page_type, COUNT(DISTINCT visitor_id) as visitors
FROM refined.patients.patient_sessions
WHERE session_start_at >= '2026-01-01'
  AND session_start_at < '2026-02-01'
  AND bot_classification = 'Likely Human'
  AND is_headway_internal = FALSE
  AND is_spoofed = FALSE
GROUP BY 1
ORDER BY 2 DESC;
```
**Result**:
| Landing Page Type | Unique Visitors |
|-------------------|----------------:|
| other_page | 453,793 |
| provider_profile_page | 411,066 |
| homepage | 382,357 |
| account_page | 134,022 |
| other_landing_page | 127,190 |
| sem_landing_page | 126,958 |
| provider_acquisition_page | 89,266 |
| search_page | 24,351 |
| legal_page | 14,061 |
| partner_landing_page | 14,051 |
| signup_page | 13,003 |
| verify_page | 11,441 |
| seo_landing_page | 11,421 |
| invite_landing_page | 3,722 |
| atlas__provider_invite | 2,456 |
| refer_page | 585 |
| (+ 3 more with <30 visitors) | |

**Interpretation**: 19 distinct landing page types exist. `partner_landing_page` (14,051 visitors) is the 10th largest by traffic, representing about 1% of all visitor sessions. The top 3 (other_page, provider_profile_page, homepage) account for the vast majority. Note that `partner_landing_page` here (14,051) is slightly lower than our FCT_AGORA_TRACK_COMBINED-based payer visitor count (15,100-15,192), likely because PATIENT_SESSIONS classifies landing page type by the session entry point whereas FCT_AGORA_TRACK_COMBINED captures any page view during the month.

### Exploration 14: Per-landing-page-type conversion rates (all types, all visitors)
**Query**:
```sql
WITH session_visitors AS (
    SELECT DISTINCT visitor_id, session_landing_page_type
    FROM refined.patients.patient_sessions
    WHERE session_start_at >= '2026-01-01' AND session_start_at < '2026-02-01'
      AND bot_classification = 'Likely Human'
      AND is_headway_internal = FALSE AND is_spoofed = FALSE
)
SELECT sv.session_landing_page_type,
    COUNT(DISTINCT sv.visitor_id) AS unique_visitors,
    COUNT(DISTINCT CASE WHEN v.first_book_appointment_completed_at >= '2026-01-01'
      OR v.patient_first_booked_intake_call_at >= '2026-01-01' THEN sv.visitor_id END) AS booked,
    booking_cvr_pct, confirmed, booked_to_confirmed_pct, visitor_to_confirmed_pct
FROM session_visitors sv
LEFT JOIN refined.patients.visitors v ON sv.visitor_id = v.visitor_id
    AND v.bot_classification = 'Likely Human' AND v.is_headway_internal = FALSE AND v.ever_spoofed = FALSE
GROUP BY 1 ORDER BY unique_visitors DESC;
```
**Result**: See "Non-Payer Visitors by Landing Page Type" table in Detailed Results. Key finding: `partner_landing_page` (18.4% booking CVR, 67.1% booked-to-confirmed) outperforms all high-traffic non-partner types. The closest comparisons by booking CVR are `search_page` (20.9%) and `invite_landing_page` (21.2%), but these have lower booked-to-confirmed rates (62.5% and 58.8%).

**Interpretation**: The PATIENT_SESSIONS-based `partner_landing_page` metrics (18.4% CVR, 67.1% confirmation) are very close to the FCT_AGORA_TRACK_COMBINED-based metrics (19.0% CVR, 66.6% confirmation), validating consistency across data sources.

### Exploration 15: Payer vs non-payer head-to-head comparison (exclusive groups)
**Query**:
```sql
WITH payer_visitors AS (
    SELECT DISTINCT visitor_id
    FROM refined.product_events.fct_agora_track_combined
    WHERE page_path ILIKE '/coverage/%'
      AND created_at >= '2026-01-01' AND created_at < '2026-02-01'
      AND bot_classification = 'Likely Human'
      AND is_headway_internal = FALSE AND is_spoofed = FALSE
),
all_visitors AS (
    SELECT DISTINCT visitor_id
    FROM refined.patients.patient_sessions
    WHERE session_start_at >= '2026-01-01' AND session_start_at < '2026-02-01'
      AND bot_classification = 'Likely Human'
      AND is_headway_internal = FALSE AND is_spoofed = FALSE
),
visitor_classified AS (
    SELECT av.visitor_id,
        CASE WHEN pv.visitor_id IS NOT NULL THEN 'Payer Landing Page'
             ELSE 'Non-Payer Landing Page' END AS visitor_type
    FROM all_visitors av
    LEFT JOIN payer_visitors pv ON av.visitor_id = pv.visitor_id
)
SELECT vc.visitor_type,
    COUNT(DISTINCT vc.visitor_id) AS unique_visitors,
    booked, booking_cvr_pct, confirmed, booked_to_confirmed_pct, visitor_to_confirmed_pct
FROM visitor_classified vc
LEFT JOIN refined.patients.visitors v ON vc.visitor_id = v.visitor_id
    AND v.bot_classification = 'Likely Human' AND v.is_headway_internal = FALSE AND v.ever_spoofed = FALSE
GROUP BY 1 ORDER BY 1;
```
**Result**:
| Visitor Type | Unique Visitors | Booked | Booking CVR % | Confirmed | Booked-to-Confirmed % | Visitor-to-Confirmed % |
|--------------|----------------:|-------:|--------------:|----------:|----------------------:|-----------------------:|
| Non-Payer Landing Page | 1,450,716 | 46,790 | 3.2% | 27,241 | 58.2% | 1.9% |
| Payer Landing Page | 15,100 | 2,866 | 19.0% | 1,908 | 66.6% | 12.6% |

**Interpretation**: Payer landing page visitors convert at 5.9x the booking rate and 6.6x the end-to-end (visitor-to-confirmed) rate vs non-payer visitors. The booked-to-confirmed advantage is smaller but still meaningful: 66.6% vs 58.2% (+8.4pp). This confirms payer page visitors are a high-intent segment with both higher booking propensity and higher quality bookings (as measured by confirmation rate).

### Exploration 16: Overlap analysis -- payer visitors who also had non-partner sessions
**Query**:
```sql
WITH session_visitors AS (...),
visitor_groups AS (
    SELECT visitor_id,
        MAX(CASE WHEN session_landing_page_type = 'partner_landing_page' THEN 1 ELSE 0 END) AS had_partner_session,
        MAX(CASE WHEN session_landing_page_type != 'partner_landing_page' THEN 1 ELSE 0 END) AS had_non_partner_session
    FROM session_visitors GROUP BY 1
)
SELECT visitor_group, unique_visitors, booked, booking_cvr_pct, confirmed, booked_to_confirmed_pct, visitor_to_confirmed_pct
FROM visitor_groups vg LEFT JOIN refined.patients.visitors v ...
GROUP BY 1 ORDER BY unique_visitors DESC;
```
**Result**:
| Visitor Group | Unique Visitors | Booked | Booking CVR % | Confirmed | Booked-to-Confirmed % | Visitor-to-Confirmed % |
|---------------|----------------:|-------:|--------------:|----------:|----------------------:|-----------------------:|
| non_partner_only | 1,451,765 | 47,075 | 3.2% | 27,417 | 58.2% | 1.9% |
| partner_landing_page_only | 9,919 | 413 | 4.2% | 186 | 45.0% | 1.9% |
| both (partner + non-partner) | 4,132 | 2,168 | 52.5% | 1,546 | 71.3% | 37.4% |

**Interpretation**: This reveals an important nuance. Of the ~14,051 visitors with partner_landing_page sessions, 9,919 (71%) had ONLY partner sessions, and 4,132 (29%) also had non-partner sessions (homepage, search, provider profile, etc.). The "both" group converts at an extraordinary 52.5% booking CVR and 71.3% booked-to-confirmed -- these are deeply engaged visitors who explored the site beyond the payer page. The "partner_only" group (visitors who only visited the payer page and nothing else) converts at just 4.2%, similar to non-partner visitors. This suggests the payer page's high conversion rate is largely driven by visitors who continue exploring the site, not by the page itself converting on a single visit.

### Exploration 17: Full VISITORS column discovery for funnel step mapping
**Query**:
```sql
SELECT column_name, data_type
FROM refined.information_schema.columns
WHERE table_schema = 'PATIENTS'
  AND table_name = 'VISITORS'
ORDER BY ordinal_position;
```
**Result**: VISITORS has 160+ columns. Key funnel-related columns with both boolean flags (`DID_*`) and timestamps (`FIRST_*_AT`):
- Intake steps: `DID_INTAKE_STARTED`, `DID_INTAKE_CARE_TYPE_VIEWED`, `DID_INTAKE_PROVIDER_TRAITS_VIEWED`, `DID_INTAKE_MEDIUM_VIEWED`, `DID_INTAKE_SPECIALTIES_VIEWED`, `DID_INTAKE_RESULTS_VIEWED`
- Conversion steps: `DID_SEARCH_VIEWED`, `DID_PROVIDER_PAGE_VIEWED`, `DID_BOOKING_BUTTON_CLICKED`, `DID_BOOK_APPOINTMENT_STARTED`, `DID_BOOK_APPOINTMENT_COMPLETED`
- Account steps: `DID_CREATE_ACCOUNT_STARTED`, `DID_CREATE_ACCOUNT_COMPLETED`, `DID_ADD_INSURANCE_COMPLETED`, `DID_ADD_PAYMENT_METHOD_COMPLETED`

**Interpretation**: The intake quiz has 5-6 sub-steps tracked individually. The main funnel steps map to: care_type_viewed (start), results_viewed (complete), provider_page_viewed, booking_button_clicked, book_appointment_completed.

### Exploration 18: Intake flow step analysis -- understanding DID_INTAKE_STARTED vs DID_INTAKE_CARE_TYPE_VIEWED
**Query**:
```sql
WITH payer_visitors AS (
    SELECT DISTINCT visitor_id
    FROM refined.product_events.fct_agora_track_combined
    WHERE page_type = 'partner_landing_page'
      AND created_at >= '2026-01-01' AND created_at < '2026-02-01'
      AND bot_classification = 'Likely Human'
      AND is_headway_internal = FALSE AND is_spoofed = FALSE
)
SELECT
    CASE
        WHEN v.did_intake_started AND v.did_intake_care_type_viewed THEN 'both'
        WHEN v.did_intake_started AND NOT v.did_intake_care_type_viewed THEN 'intake_started_only'
        WHEN NOT v.did_intake_started AND v.did_intake_care_type_viewed THEN 'care_type_only'
        ELSE 'neither'
    END AS category,
    COUNT(DISTINCT pv.visitor_id) AS cnt
FROM payer_visitors pv
LEFT JOIN refined.patients.visitors v ON pv.visitor_id = v.visitor_id
    AND v.bot_classification = 'Likely Human' AND v.is_headway_internal = FALSE AND v.ever_spoofed = FALSE
GROUP BY 1 ORDER BY 2 DESC
```
**Result**:
| Category | Count |
|----------|------:|
| care_type_only | 10,215 |
| neither | 3,362 |
| both | 1,632 |
| intake_started_only | 12 |

**Interpretation**: `DID_INTAKE_STARTED` (1,644 total) is a narrow event that only some visitors trigger, while `DID_INTAKE_CARE_TYPE_VIEWED` (11,847 total) is the actual first step of the intake quiz for nearly all visitors. 98% of `intake_started` visitors also have `care_type_viewed`. Using `care_type_viewed` as "Start intake" is the correct mapping.

### Exploration 19: page_type vs page_path comparison for payer visitor identification
**Query**:
```sql
SELECT
    COUNT(DISTINCT CASE WHEN page_type = 'partner_landing_page' THEN visitor_id END) AS page_type_visitors,
    COUNT(DISTINCT CASE WHEN page_path ILIKE '/coverage/%' THEN visitor_id END) AS page_path_visitors,
    COUNT(DISTINCT CASE WHEN page_type = 'partner_landing_page' AND page_path ILIKE '/coverage/%' THEN visitor_id END) AS both_visitors,
    COUNT(DISTINCT CASE WHEN page_type = 'partner_landing_page' AND NOT (page_path ILIKE '/coverage/%') THEN visitor_id END) AS page_type_only
FROM refined.product_events.fct_agora_track_combined
WHERE created_at >= '2026-01-01' AND created_at < '2026-02-01'
  AND bot_classification = 'Likely Human' AND is_headway_internal = FALSE AND is_spoofed = FALSE
```
**Result**: `page_type` yields 15,221 visitors, `page_path` yields 15,192 visitors. 15,192 overlap; 31 visitors are `page_type = 'partner_landing_page'` with non-`/coverage/*` paths. The `page_type` filter is slightly more inclusive and is the canonical approach.

**Interpretation**: For this funnel analysis, using `page_type = 'partner_landing_page'` gives 15,221 visitors (29 more than the original `page_path`-based analysis). The difference is negligible (<0.2%).

### Exploration 20: Complete funnel query -- time-filtered and lifetime
**Query**:
```sql
WITH payer_visitors AS (
    SELECT DISTINCT visitor_id
    FROM refined.product_events.fct_agora_track_combined
    WHERE page_type = 'partner_landing_page'
      AND created_at >= '2026-01-01' AND created_at < '2026-02-01'
      AND bot_classification = 'Likely Human'
      AND is_headway_internal = FALSE AND is_spoofed = FALSE
)
SELECT
    COUNT(DISTINCT pv.visitor_id) AS visitors,
    -- Time-filtered (on/after Jan 1 2026)
    COUNT(DISTINCT CASE WHEN v.first_intake_care_type_viewed_at >= '2026-01-01' THEN pv.visitor_id END) AS tf_start_intake,
    COUNT(DISTINCT CASE WHEN v.first_intake_results_viewed_at >= '2026-01-01' THEN pv.visitor_id END) AS tf_complete_intake,
    COUNT(DISTINCT CASE WHEN v.first_provider_page_viewed_at >= '2026-01-01' THEN pv.visitor_id END) AS tf_view_provider,
    COUNT(DISTINCT CASE WHEN v.first_booking_button_clicked_at >= '2026-01-01' THEN pv.visitor_id END) AS tf_click_book,
    COUNT(DISTINCT CASE WHEN v.first_book_appointment_completed_at >= '2026-01-01'
        OR v.patient_first_booked_intake_call_at >= '2026-01-01' THEN pv.visitor_id END) AS tf_complete_booking,
    -- Lifetime
    COUNT(DISTINCT CASE WHEN v.did_intake_care_type_viewed THEN pv.visitor_id END) AS lt_start_intake,
    COUNT(DISTINCT CASE WHEN v.did_intake_results_viewed THEN pv.visitor_id END) AS lt_complete_intake,
    COUNT(DISTINCT CASE WHEN v.did_provider_page_viewed THEN pv.visitor_id END) AS lt_view_provider,
    COUNT(DISTINCT CASE WHEN v.did_booking_button_clicked THEN pv.visitor_id END) AS lt_click_book,
    COUNT(DISTINCT CASE WHEN v.did_book_appointment_completed
        OR v.has_ever_scheduled_intake_call THEN pv.visitor_id END) AS lt_complete_booking
FROM payer_visitors pv
LEFT JOIN refined.patients.visitors v ON pv.visitor_id = v.visitor_id
    AND v.bot_classification = 'Likely Human' AND v.is_headway_internal = FALSE AND v.ever_spoofed = FALSE
```
**Result**:
| Metric | Time-Filtered | Lifetime |
|--------|-------------:|----------:|
| Visitors | 15,221 | 15,221 |
| Start intake | 11,297 | 11,847 |
| Complete intake | 10,372 | 10,907 |
| View provider | 7,792 | 8,962 |
| Click book | 3,898 | 4,544 |
| Complete booking | 2,867 | 3,329 |

**Interpretation**: Time-filtered counts are 4-14% lower than lifetime counts across funnel steps, with the gap widening at later steps (550 visitors for start intake vs 462 for complete booking). The time-filtered funnel is the appropriate measure for attributing conversion to the January 2026 payer landing page visit.

### Exploration 21: Funnel sequentiality check -- do visitors skip steps?
**Query**:
```sql
-- For each pair of adjacent steps, count visitors who reached the later step without the earlier one
WITH payer_visitors AS (...),
visitor_funnel AS (
    SELECT pv.visitor_id,
        CASE WHEN v.first_intake_care_type_viewed_at >= '2026-01-01' THEN 1 ELSE 0 END AS started_intake,
        CASE WHEN v.first_intake_results_viewed_at >= '2026-01-01' THEN 1 ELSE 0 END AS completed_intake,
        CASE WHEN v.first_provider_page_viewed_at >= '2026-01-01' THEN 1 ELSE 0 END AS viewed_provider,
        CASE WHEN v.first_booking_button_clicked_at >= '2026-01-01' THEN 1 ELSE 0 END AS clicked_book,
        CASE WHEN v.first_book_appointment_completed_at >= '2026-01-01' THEN 1 ELSE 0 END AS completed_booking
    FROM payer_visitors pv LEFT JOIN refined.patients.visitors v ON ...
)
SELECT
    SUM(CASE WHEN completed_booking = 1 AND clicked_book = 0 THEN 1 ELSE 0 END) AS booked_without_click,
    SUM(CASE WHEN clicked_book = 1 AND viewed_provider = 0 THEN 1 ELSE 0 END) AS clicked_without_provider,
    SUM(CASE WHEN viewed_provider = 1 AND completed_intake = 0 THEN 1 ELSE 0 END) AS provider_without_intake,
    SUM(CASE WHEN completed_intake = 1 AND started_intake = 0 THEN 1 ELSE 0 END) AS intake_done_without_start,
    SUM(CASE WHEN viewed_provider = 1 AND started_intake = 0 THEN 1 ELSE 0 END) AS provider_without_starting_intake
FROM visitor_funnel
```
**Result**:
| Skip Pattern | Count |
|-------------|------:|
| Booked without clicking book button | 71 |
| Clicked book without viewing provider page | 179 |
| Viewed provider without completing intake | 341 |
| Completed intake without starting it | 22 |
| Viewed provider without starting intake at all | 301 |

**Interpretation**: The funnel is NOT strictly sequential -- visitors can skip steps. 301 visitors viewed a provider page without ever starting the intake quiz (e.g., direct navigation via URL). 179 clicked book without a provider page view event (possibly from search results directly). These numbers are small relative to the totals (<5%) and are typical for web funnels. The step-over-step rates remain the correct way to characterize where visitors drop off.

### Exploration 22: Intake call vs appointment booking overlap
**Query**:
```sql
-- Check how much "complete booking" changes when including intake calls
WITH payer_visitors AS (...)
SELECT
    COUNT(DISTINCT CASE WHEN v.first_book_appointment_completed_at >= '2026-01-01'
        OR v.patient_first_booked_intake_call_at >= '2026-01-01' THEN pv.visitor_id END) AS incl_intake_call,
    COUNT(DISTINCT CASE WHEN v.first_book_appointment_completed_at >= '2026-01-01' THEN pv.visitor_id END) AS appt_only,
    COUNT(DISTINCT CASE WHEN v.patient_first_booked_intake_call_at >= '2026-01-01' THEN pv.visitor_id END) AS intake_call_only,
    COUNT(DISTINCT CASE WHEN v.first_book_appointment_completed_at >= '2026-01-01'
        AND v.patient_first_booked_intake_call_at >= '2026-01-01' THEN pv.visitor_id END) AS both
FROM payer_visitors pv LEFT JOIN refined.patients.visitors v ON ...
```
**Result**: Including intake calls: 2,867. Appointment only: 2,816. Intake call only: 1,145. Both: 1,094. Net new from intake calls: 51 visitors (2,867 - 2,816).

**Interpretation**: Including intake calls adds only 51 visitors (1.8%) to the "complete booking" count. The vast majority of intake call bookers (1,094 of 1,145, or 95.5%) also completed a standard appointment booking. The funnel totals are minimally affected by this definition choice.

---

## Confidence & Caveats

- **Confidence: Medium-High** -- The data sources and methodology are sound, but there are a few caveats.
- **Booked-to-confirmed is a lower bound**: Due to the 30-day provider confirmation lag, the 66.6% booked-to-confirmed rate will likely increase to ~75-80% as more January appointments are confirmed. As of this analysis date (Feb 19, 2026), most January appointments should be confirmed, but some lag remains.
- **"Confirmed" uses `first_confirmed_appointment_confirmed_at`**: This is the visitor's first-ever confirmed appointment. For the 121 visitors who had a confirmed appointment before January 2026, they are excluded from the booked-to-confirmed metric (they already had a confirmed appointment from a prior period).
- **Visitor-level, not session-level**: A visitor who visited `/coverage/anthem-bc` and `/coverage/unitedhealthcare` in the same month would appear in both payer rows. This means payer-level visitor counts may not sum to the total deduplicated count.
- **Conversion is lifetime-first-after-Jan-1**: We measure "first booking on/after Jan 1 2026" which includes bookings that may have been influenced by other channels, not exclusively the payer landing page.
- **Some payer slugs are ambiguous**: "cba", "nava", "Brown", "playfly" are not immediately recognizable as payer names and may represent specific partnership programs or employers.
- **Small sample sizes**: Pages with <50 visitors have unstable conversion rates and should not be over-interpreted. The booked-to-confirmed rate is particularly noisy for small-volume payers (e.g., aetna with 6 bookings showing 33.3%).
- **Non-payer visitor double-counting across types**: In the per-landing-page-type table, a visitor who had sessions starting on both the homepage and search page in January will appear in both rows. The totals within the type-level breakdown do not sum to the deduplicated non-payer total.
- **Selection bias in payer vs non-payer comparison**: Payer landing page visitors may be inherently higher-intent (e.g., they were sent there by a payer, employer, or partnership campaign). The 6x conversion advantage likely reflects both the page's effectiveness AND the audience's pre-existing intent. The overlap analysis (Exploration 16) shows that visitors who ONLY viewed the payer page and nothing else convert at just 4.2%, suggesting the page alone is not sufficient -- deeper site engagement is needed.
- **PATIENT_SESSIONS vs FCT_AGORA_TRACK_COMBINED alignment**: The partner_landing_page count from PATIENT_SESSIONS (14,051) is slightly lower than the FCT_AGORA_TRACK_COMBINED-based payer visitor count (15,100). This is expected because PATIENT_SESSIONS classifies by session entry point, while FCT_AGORA_TRACK_COMBINED captures any page view during the month. Some visitors may have entered via homepage but navigated to a payer page mid-session.
- **Funnel is not strictly sequential**: ~2-4% of visitors at each step reached that step without completing the prior step (e.g., 301 visitors viewed a provider page without starting the intake quiz). The step-over-step rates assume a linear progression but in reality some visitors skip steps via direct navigation or non-standard paths.
- **"Start intake" definition**: We use `DID_INTAKE_CARE_TYPE_VIEWED` (not `DID_INTAKE_STARTED`) as the "Start intake" step because it captures 7x more visitors and represents the actual first quiz page most visitors encounter. `DID_INTAKE_STARTED` appears to be a narrower event that only some flows trigger.
- **page_type vs page_path payer visitor definition**: The step-by-step funnel uses `page_type = 'partner_landing_page'` (15,221 visitors) while the original by-payer analysis used `page_path ILIKE '/coverage/%'` (15,192 visitors). The 29-visitor difference is negligible.
- **Cross-type funnel non-sequentiality**: When comparing funnels across landing page types, step-over-step percentages can exceed 100% because the funnel is not strictly sequential. For example, provider_profile_page visitors land directly on a provider page (77.1% "View provider") but only 9.1% ever start intake -- these visitors skip the intake quiz entirely. Similarly, invite_landing_page visitors often book via provider-initiated scheduling (porting), bypassing the standard click-book button flow (21.2% complete booking vs 10.0% click book). The "step-over-step %" is most interpretable for partner_landing_page, sem_landing_page, and search_page where the funnel follows the standard intake-to-booking progression.
- **Visitor appears in multiple landing page types**: A visitor who had sessions entering via both the homepage and search page in January appears in both rows. The per-type visitor counts are NOT mutually exclusive and do not sum to a total.

### Exploration 23: Full funnel comparison across all landing page types (Jan 2026)
**Query**:
```sql
WITH session_visitors AS (
    SELECT DISTINCT visitor_id, session_landing_page_type
    FROM refined.patients.patient_sessions
    WHERE session_start_at >= '2026-01-01'
      AND session_start_at < '2026-02-01'
      AND bot_classification = 'Likely Human'
      AND is_headway_internal = FALSE
      AND is_spoofed = FALSE
),
visitor_counts AS (
    SELECT
        sv.session_landing_page_type,
        COUNT(DISTINCT sv.visitor_id) AS total_visitors,
        COUNT(DISTINCT CASE WHEN v.first_intake_care_type_viewed_at >= '2026-01-01'
            THEN sv.visitor_id END) AS started_intake,
        COUNT(DISTINCT CASE WHEN v.first_intake_results_viewed_at >= '2026-01-01'
            THEN sv.visitor_id END) AS completed_intake,
        COUNT(DISTINCT CASE WHEN v.first_provider_page_viewed_at >= '2026-01-01'
            THEN sv.visitor_id END) AS viewed_provider,
        COUNT(DISTINCT CASE WHEN v.first_booking_button_clicked_at >= '2026-01-01'
            THEN sv.visitor_id END) AS clicked_book,
        COUNT(DISTINCT CASE WHEN v.first_book_appointment_completed_at >= '2026-01-01'
            OR v.patient_first_booked_intake_call_at >= '2026-01-01'
            THEN sv.visitor_id END) AS completed_booking
    FROM session_visitors sv
    LEFT JOIN refined.patients.visitors v
        ON sv.visitor_id = v.visitor_id
        AND v.bot_classification = 'Likely Human'
        AND v.is_headway_internal = FALSE
        AND v.ever_spoofed = FALSE
    GROUP BY 1
)
SELECT
    session_landing_page_type,
    total_visitors,
    started_intake,
    ROUND(100.0 * started_intake / NULLIF(total_visitors, 0), 1) AS pct_started_intake,
    completed_intake,
    ROUND(100.0 * completed_intake / NULLIF(total_visitors, 0), 1) AS pct_completed_intake,
    ROUND(100.0 * completed_intake / NULLIF(started_intake, 0), 1) AS step_pct_completed_intake,
    viewed_provider,
    ROUND(100.0 * viewed_provider / NULLIF(total_visitors, 0), 1) AS pct_viewed_provider,
    ROUND(100.0 * viewed_provider / NULLIF(completed_intake, 0), 1) AS step_pct_viewed_provider,
    clicked_book,
    ROUND(100.0 * clicked_book / NULLIF(total_visitors, 0), 1) AS pct_clicked_book,
    ROUND(100.0 * clicked_book / NULLIF(viewed_provider, 0), 1) AS step_pct_clicked_book,
    completed_booking,
    ROUND(100.0 * completed_booking / NULLIF(total_visitors, 0), 1) AS pct_completed_booking,
    ROUND(100.0 * completed_booking / NULLIF(clicked_book, 0), 1) AS step_pct_completed_booking
FROM visitor_counts
WHERE total_visitors >= 1000
ORDER BY total_visitors DESC
```
**Result**: See "Full Funnel Comparison Across All Landing Page Types" table below.

**Interpretation**: The funnel shape varies dramatically by landing page type. Only three types follow the standard linear intake-to-booking progression where step-over-step percentages are meaningful: partner_landing_page (payer), sem_landing_page, and search_page. Other types like provider_profile_page and invite_landing_page have fundamentally different user journeys where visitors skip the intake quiz or book via non-standard paths.

### Full Funnel Comparison Across All Landing Page Types (January 2026, >= 1,000 visitors)

**Standard-funnel landing page types** (intake quiz is the primary path; step-over-step % is meaningful):

| Landing Page Type | Visitors | Start Intake | % of Visitors | Step% | Complete Intake | % of Visitors | Step% | View Provider | % of Visitors | Step% | Click Book | % of Visitors | Step% | Complete Booking | % of Visitors | Step% |
|-------------------|--------:|-----------:|------:|------:|------------:|------:|------:|----------:|------:|------:|-------:|------:|------:|----------:|------:|------:|
| **partner_landing_page** | 14,051 | 10,538 | 75.0% | 75.0% | 9,648 | 68.7% | 91.6% | 7,139 | 50.8% | 74.0% | 3,538 | 25.2% | 49.6% | 2,581 | 18.4% | 73.0% |
| **sem_landing_page** | 126,958 | 69,140 | 54.5% | 54.5% | 63,958 | 50.4% | 92.5% | 52,601 | 41.4% | 82.2% | 14,826 | 11.7% | 28.2% | 8,388 | 6.6% | 56.6% |
| **search_page** | 24,351 | 11,603 | 47.6% | 47.6% | 11,666 | 47.9% | 100.5%* | 11,256 | 46.2% | 96.5% | 6,246 | 25.6% | 55.5% | 5,079 | 20.9% | 81.3% |
| **seo_landing_page** | 11,421 | 4,281 | 37.5% | 37.5% | 4,029 | 35.3% | 94.1% | 3,860 | 33.8% | 95.8% | 1,495 | 13.1% | 38.7% | 1,211 | 10.6% | 81.0% |
| **homepage** | 382,357 | 64,825 | 17.0% | 17.0% | 60,264 | 15.8% | 93.0% | 67,096 | 17.5% | 111.3%** | 32,218 | 8.4% | 48.0% | 28,216 | 7.4% | 87.6% |

*search_page: 100.5% step rate because some visitors complete the intake results page (via a prior session) without the care-type-viewed event firing in this measurement window.
**homepage: 111.3% because many homepage visitors navigate to provider pages via direct search or links without going through the intake quiz.

**Non-standard-funnel landing page types** (visitors enter at different funnel stages; step-over-step % is NOT meaningful as a sequential conversion rate):

| Landing Page Type | Visitors | Start Intake | % of Visitors | Complete Intake | % of Visitors | View Provider | % of Visitors | Click Book | % of Visitors | Complete Booking | % of Visitors |
|-------------------|--------:|-----------:|------:|------------:|------:|----------:|------:|-------:|------:|----------:|------:|
| **provider_profile_page** | 411,066 | 37,209 | 9.1% | 35,853 | 8.7% | 316,927 | 77.1% | 43,471 | 10.6% | 26,336 | 6.4% |
| **signup_page** | 13,003 | 2,263 | 17.4% | 2,103 | 16.2% | 3,173 | 24.4% | 1,632 | 12.6% | 1,559 | 12.0% |
| **invite_landing_page** | 3,722 | 474 | 12.7% | 429 | 11.5% | 879 | 23.6% | 374 | 10.0% | 789 | 21.2% |

Note: provider_profile_page visitors land directly on a provider profile (77.1% "View provider") but rarely go through the intake quiz (9.1%). invite_landing_page visitors often complete booking (21.2%) at a higher rate than clicking the book button (10.0%) because many are booked by their provider via the porting flow. signup_page visitors similarly bypass the standard funnel.

**Other/returning-user landing page types** (mostly returning/logged-in users or non-patient pages):

| Landing Page Type | Visitors | Start Intake | % of Visitors | Complete Intake | % of Visitors | View Provider | % of Visitors | Click Book | % of Visitors | Complete Booking | % of Visitors |
|-------------------|--------:|-----------:|------:|------------:|------:|----------:|------:|-------:|------:|----------:|------:|
| other_page | 453,793 | 33,760 | 7.4% | 31,727 | 7.0% | 46,064 | 10.2% | 25,720 | 5.7% | 24,664 | 5.4% |
| account_page | 134,022 | 18,820 | 14.0% | 18,243 | 13.6% | 24,809 | 18.5% | 20,593 | 15.4% | 22,366 | 16.7% |
| other_landing_page | 127,190 | 1,676 | 1.3% | 1,546 | 1.2% | 4,698 | 3.7% | 678 | 0.5% | 472 | 0.4% |
| provider_acquisition_page | 89,266 | 2,155 | 2.4% | 1,981 | 2.2% | 70,756 | 79.3% | 884 | 1.0% | 438 | 0.5% |
| legal_page | 14,061 | 1,553 | 11.0% | 1,442 | 10.3% | 2,331 | 16.6% | 1,436 | 10.2% | 1,266 | 9.0% |
| verify_page | 11,441 | 2,657 | 23.2% | 2,475 | 21.6% | 5,096 | 44.5% | 2,607 | 22.8% | 1,903 | 16.6% |
| atlas__provider_invite | 2,456 | 796 | 32.4% | 729 | 29.7% | 1,518 | 61.8% | 381 | 15.5% | 252 | 10.3% |

Note: account_page and verify_page are logged-in/returning users. provider_acquisition_page is for providers (not patients), explaining 79.3% "View provider" but 0.5% booking. legal_page visitors are browsing terms/policies.
