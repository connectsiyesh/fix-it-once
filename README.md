# Fix It Once: Grievance Root-Cause Intelligence and Repeat-Complaint Prevention

**For judges (30-second read).** When the same problem keeps coming back to CM Helpline 181, closing each ticket is not enough. Fix It Once is an analytics layer that groups repeat complaints, finds the likely service-delivery root cause, and recommends one preventive fix to department officers. The goal is fewer repeat complaints, not just faster classification. On 140 synthetic complaints the tool shows how officers go from reading 140 tickets to seeing about 6 root causes and 3 priority fixes.

## What it does
1. Reads complaints in Hindi and English
2. Hides phone and Aadhaar numbers before analysis
3. Groups the same problem in the same area
4. Finds the root cause and suggests a preventive action
5. Shows numbers before vs after filtering, charts by cause, district and week

## How AI is used
- Gemini API (`api/analyse.js`) returns root cause, a Hindi/English summary and a preventive action
- A built-in keyword engine is the automatic backup if the API is unavailable
- The app was built by prompting AI coding tools

## Safety and governance
No automated action against complainants or officers. Private data is masked. Every answer shows the words behind it. Officers make the final decision.

## Pilot idea
1 department, 3 to 5 districts, 8 to 12 weeks, measured by repeat-complaint rate, time to spot an emerging issue, and action closure rate.

## Run
Open `index.html`. For live AI set `GEMINI_API_KEY` in Vercel environment variables. All data is synthetic. This is a prototype, not an official government website.

## Alignment with the problem statement
| Brief asks for | Where it is in the app |
|---|---|
| Detect recurring patterns | Repeat detection, district map, weekly trend, trend alerts |
| Identify service-delivery root causes | Root-cause cards with category path and explainable keywords |
| Recommend preventive interventions | One preventive fix per cause, officer decision and status tracking |
| Hindi/English NLP, taxonomy mapping | `lib/engine.js` classifier with department > category > cause |
| Duplicate / near-duplicate detection | `nearDup()` on every analysed complaint |
| Speech-to-text only where consented | Voice input stays disabled until the consent box is ticked |
| Explainable summaries, officer feedback loop | "Why flagged" text, Accept / Not right, Helpful buttons |
| Audit model outputs | Audit log table of every analysis with feedback |
| Success measures | Scorecard: F1, review acceptance, repeat rate, time to flag, closure rate |

## Testing
`npm test` runs 15 automated tests (Node built-in runner, no dependencies) covering masking, escaping, classification in Hindi/English, data and statistics integrity, trend alerts, near-duplicates, F1 and the API (method checks, validation, masking before the model call, key kept out of the URL, failure fallback, rate limit). GitHub Actions runs them on every push.

## Security
Output escaped before display, private data masked before analysis and again on the server, API key only in Vercel environment variables and sent in a header, input length limit, rate limit, 8-second timeout, strict JSON validation of model output, prompt-injection instruction in the model prompt, and security headers in `vercel.json` (CSP, frame, referrer, HSTS).

## Accessibility
Skip link, landmarks, ordered headings, labelled form fields, live region for results, text alternatives and data tables for charts, visible focus, 44px touch targets, high-contrast colours, reduced-motion support and content that works without JavaScript animation.
