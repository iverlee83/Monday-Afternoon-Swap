# Monday Afternoon Swap

Suggests reciprocal cover swaps when a teacher is away on a Monday afternoon,
for the St. Hilary's School (Primary) afternoon duty arrangement.

**Live app:** https://iverlee83.github.io/Monday-Afternoon-Swap/

## What it does

Tell it who is away and on which Monday. It finds teachers who are eligible to
cover that duty, and pairs each one with a **later** duty of theirs that the
absent teacher can take in return — so both teachers' duty totals end unchanged.

Every candidate is checked against the same rules used to build the schedule:

- must be on that campus that Monday
- must not teach the subject whose meeting runs that afternoon
- must not already hold a duty in the same slot
- Chinese / G.S.H teachers are barred from the English, Maths and Science House Challenges
- only Chinese / G.S.H teachers may take the Chinese and G.S.H House Challenges

Candidates are ranked by how natural the pairing is — the class's homeroom
teacher first, then a subject teacher of that class, and last a teacher who does
not teach the class at all (a fallback). Both halves of the swap are scored
together, so a tidy cover paired with a poor repayment ranks below a pairing
that is reasonable at both ends.

## Files to upload

| File | Required | Why |
|---|---|---|
| Afternoon Arrangement Duty workbook | yes | the schedule itself, with the `Mon (TP)` / `Mon (MK)` / `Mon (DH)` tabs |
| Teaching Roster | yes | the duty file does not record who teaches which subject, so the rules cannot be checked without it |
| Cross-campus teachers | no | without it, everyone counts as being at their roster campus |

## Privacy

The page runs entirely in your browser. Nothing you upload is sent anywhere —
there is no server, no analytics and no network request after the page loads.
This published copy contains **no staffing data**; the roster is read from your
own file each time.

## Credits

Built for St. Hilary's School (Primary). Spreadsheet reading uses
[SheetJS](https://sheetjs.com) (Apache-2.0), bundled into the page so the app
works offline.
