# Teacher Talks 2026 — Results at a Glance
🔗 Live dashboard: [https://YOUR-USERNAME.github.io/teacher-talks-2026/**](https://rmitpathways.github.io/Teacher-Talks/)

Results from Teacher Talks 2026, RMIT Vietnam's professional learning series for English language teachers, run by the School of English & University Pathways (SEUP).

| Event | Date |
|---|---|
| Danang | 3 October 2026 |
| Ho Chi Minh City | 10 October 2026 |
| Hanoi | 11 October 2026 |

## What's on the dashboard

| Section | Shows |
|---|---|
| Highlights | Attendees, registrations, show-up rate, workshops, satisfaction, NPS |
| Participation | Registered vs attended, attendance by campus, how people heard, new vs returning |
| Programme | Sessions by campus, internal vs external presenters, ELT vs EMI |
| Feedback | Satisfaction by question and campus, NPS, improvement themes |
| Institutions | Institution types, breadth, top institutions, 2025 vs 2026 |
| Reach | Website traffic, Facebook results and audience |
| 2027 priorities | Recommendations from the post-event report |

## Data sources

- Teacher Talks 2026 post-event report
- Participant survey (261 responses)
- Registration form (958 entries, incl. HCMC waitlist)
- Website analytics, 1 June – 15 November 2026
- Facebook page insights, 1 June – 25 October 2026
- 2025 Teacher Talks event dashboard, for comparisons

All files hold totals and counts only. They contain no names, emails or survey comments.

**Notes on the data**
- 2026 institution figures come from registrations. 2025 figures come from survey responses, so compare rankings, not counts.
- Affiliations were entered as free text and have been cleaned and grouped. Branches of the same institution are combined.
- 2025 had no "independent teacher" option.

## Files

```
index.html      the page (charts drawn with d3, loaded from a CDN)
data/           the CSV files behind every chart and number
```

## Update the dashboard

| To change | Do this |
|---|---|
| A number | Edit the matching CSV in `data/` and commit. The site updates in a minute or two. |
| Colours or fonts | Edit the "Theme" block at the top of `index.html`. `--chart-1` … `--chart-5` are the chart colours. |

The design follows the RMIT brand guidelines (February 2022): RMIT Red and Blue, Museo for headings, Helvetica Neue for body text. The brand fonts show only on computers that have them installed. Other computers show Arial.

## Preview on your own computer

Opening `index.html` by double-clicking won't load the data, because browsers block that. Either use the live link above, or run `python3 -m http.server` in this folder and open http://localhost:8000.

---
Contact: SEUP, RMIT University Vietnam
