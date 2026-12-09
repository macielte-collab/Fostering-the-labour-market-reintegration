# Course Hub: Fostering the labour market reintegration of returning migrant workers and former refugees

Participant Course Hub for the ITCILO online course, 2027 edition.
Static site, no build step, no external scripts: `index.html` (the hub) and `simulation.html` (the simulation *Two Hundred Thousand Doors*).

Status: **skeleton draft**, built on the proposed 2027 course outline (2 November 2026). Every item still to be supplied is shown on the page as a highlighted placeholder.

This repository duplicates `CharlesCrevier/Fostering-the-labour-market-reintegration` (2026 participant dashboard, commit 264aacc, copied as a snapshot without its commit history). The 2026 files are kept in the history; `assets/resource-persons/` is from 2026 and is not used by the 2027 hub.

## Deployment

GitHub Pages deploys through GitHub Actions (`.github/workflows/deploy-pages.yml`) on every push to `main`.
Live at `https://macielte-collab.github.io/Fostering-the-labour-market-reintegration/`.
The hub is public. The Zoom room should use a waiting room or a passcode; the meeting ID is not shown on the page.

## Filling the placeholders

All settings are at the top of the script in `index.html`:

| Constant | What to add |
|---|---|
| `ACTIVITY_CODE` | 2027 activity code (2026 was A9719042) |
| `EDITION_DATES`, `WEEK_DATES` | course dates and the dates of each week |
| `ZOOM_URL` | one Zoom link used for every webinar |
| `FEEDBACK_URL` | eCampus Feedback activity URL (also used in the footer) |
| `sessions[].d` | the 2027 date of each webinar (`YYYY-MM-DD`); `k` is only the week and day label used until then |
| `sessions[].people` | resource persons, once confirmed (currently "Resource person to be confirmed") |
| `readings` | weekly essential readings; Weeks 2 to 4 point to the dossiers until the list is final |
| `COHORT`, `COUNTRY_GEO` | participant tallies per ILO region (never one record per person) and map positions |
| `SHOW_PLACEHOLDERS` | set to `false` once every placeholder is filled |

Webinar times are Turin time. The page works out summer or winter time for each date (in 2027 the clocks change on 31 October), and the `.ics` calendar files use `Europe/Rome`, so they convert to each participant's time zone.

## Design decisions

- Tabs: Overview (six weeks, ILO strands, lens card, requirements), Timetable, Pangea Studio (the group work), Participants, Simulation, Resources, Survey.
- Palette derived from the course illustration (deep teal, terracotta doormat, ochre wall, sage). Tokens are defined once in `:root`; text meets WCAG AA, and the bright terracotta and ochre are used as fills only.
- ITCILO logo in the sidebar, blue on white.
- Speakers are not published in this draft: every session lists "Resource person to be confirmed".
- Participants tab shows aggregate figures only: country, gender, ILO region and type of institution.
- Course requirements follow the 2027 outline (forum 30, quiz 30, group work 20, final assignment 20); to be confirmed, since the generic ITCILO online structure differs.

## The simulation

`simulation.html` contains the scene data as JSON in `<script id="scene">`. The same JSON generates the Word storyboard, so the two always match. To edit the scenario, change the JSON and regenerate both.

- Set in Pangea, the country of the course group exercise. The learner heads Pangea's new National Reintegration Unit.
- Three decisions, each rehearsing one of the course's core debates and feeding a Pangea studio deliverable: mainstream or dedicated services (Week 3, Studio 3); skills, enterprise or staying (Week 4, Studio 4); protection and evidence after a budget cut, with returning refugees (Weeks 5 and 6, Studios 5 and 6).
- Four indicators that pull against each other: decent work outcomes, equity and inclusion, delivery capacity, and budget and political support.
- One gated option in Decision 3 (extending social protection floor guarantees and reporting the returnee and resident gap), available only if mainstream services were built in Decision 1.
- Nothing is collected or sent; the page only keeps an optional resume in the learner's own browser.

### Facilitating with a group

Ask participants to complete it individually in Week 3, after Pangea Studio 2, and to bring their copied takeaways to their studio group. Use debrief question 1 to open the Week 3 coordination mapping, and return to questions 3, 4 and 5 in the Week 4, 5 and 6 forums.

### Validation status

Pending technical validation. The instrument readings and practice notes listed in the storyboard (section 9) should be confirmed by ILO technical colleagues before the simulation is promoted.

## Tests run before publishing

Every tab at 1400 px and 390 px in two time zones (no errors other than the hero image before upload, no horizontal overflow); all 21 playable paths reach an ending; the gated option locks and unlocks as designed; no fixed strategy maximizes all four indicators, and the strongest, middle and weakest strategies end in three different endings; calendar files parsed with `Europe/Rome` start times (tested with sample dates).
