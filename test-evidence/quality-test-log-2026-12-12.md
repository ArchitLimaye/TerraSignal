# TerraSignal quality test log

**Run date:** 2026-12-12 (Asia/Calcutta)  
**Target:** Local TerraSignal web application  
**Test data:** Isolated temporary JSON store; no workspace records were used or changed.

## Automated checks

| Check | Result | Evidence |
|---|---|---|
| Python unit and acceptance suite | **Pass** | `python -m unittest discover -s tests -v` using the project Python 3.11.9 environment: 17 tests passed in 9.165 seconds. |
| Frontend JavaScript syntax | **Pass** | `node --check static/app.js` returned exit code 0. |
| Patch whitespace check | **Pass** | `git diff --check` returned exit code 0. |

The 17 automated tests cover page/assets and health response, event validation and editing, scene ownership, report extraction and unknown values, event/scene summary isolation, assessment correction, CSV/JSON export scoping, and scene/event deletion behavior.

## Browser walkthrough

| Area | Result | Notes |
|---|---|---|
| Landing page and navigation | **Pass** | `/landing` rendered with its title and workspace link; the CTA opened the event workspace. |
| Events and scenes | **Pass** | Created and edited a test event, created and edited a scene, opened the scene summary, and returned to the event overview. |
| Reports and review | **Pass** | Submitted a report; extraction produced three damage mentions, Dhemaji as location, and the reported quantities. Corrected the house quantity from 12 to 13 and saw the saved assessment. |
| Search | **Pass** | A no-match query showed the empty-results message; clearing the query restored the report list. |
| Dashboard charts | **Pass after CSS adjustment** | At 832px viewport width, chart panels now stack and bar tracks retain visible width. The donut legend stays within its panel. |
| Narrow viewport | **Pass with environment limit** | A 390px viewport was requested; the browser reported an effective 488px layout width. The document had no horizontal overflow and chart panels stacked. |
| Browser console | **Pass** | No console errors were reported during the walkthrough. |
| Exports and deletion | **Pass via automated tests** | CSV/JSON content and scope, scene deletion, and event deletion were covered by integration tests; destructive delete controls were not clicked in the browser walkthrough. |

## Findings

- **Fixed:** At narrower widths, chart bar tracks could collapse and the two-column chart layout squeezed the donut legend. The bar row now reserves track width, and chart panels switch to one column below 980px. Verified at 832px and at the effective narrow viewport reported above.
- **Nit — severity context:** In the sample report “Severe flooding in Dhemaji damaged 12 houses and two bridges; roads were affected,” the extracted severity appeared on two damage mentions. “Severe” may describe the flood rather than each asset’s damage. Reviewers can correct an assessment, but severity association should be tightened or confirmed with clearer wording.

## Coverage limits

This check used one browser and local test data. Cross-browser compatibility, screen-reader behavior, performance/load, and production hosting were not assessed. The narrow viewport tool reported 488 CSS pixels after a 390px request, so a true 390 CSS-pixel layout remains unverified.
