# Entra auth daily: data format

The page at `/news/` reads only these files. The daily news task adds to them. People can edit them too.

## `data/days/YYYY-MM-DD.json`: one file per day
```json
{
  "date": "2026-12-03",
  "note": "optional one-line note shown under the heading",
  "items": [
    {
      "id": "short-stable-slug",
      "title": "What changed, in plain words",
      "url": "https://… (primary source where possible)",
      "source": "Microsoft Learn – What's new | Message Center MC123456 | Microsoft Entra blog | …",
      "published": "Dec 3, 2026",
      "communities": ["IDSP"],
      "status": "ga | preview | retirement | deprecation | advisory | breaking | update | research",
      "deadline": "2027-02-01",
      "unconfirmed": true,
      "impact": "Neutral, factual line: who is affected and what they will notice."
    }
  ]
}
```
- `communities` values: `IDSP`, `HAE`, `AppEx`, `ADFS & WAP`, `SAM`, `CDI`, `General`. These IDs stay as written in the data; the page shows `AppEx` as "Application Experience" and `ADFS & WAP` as "AD FS & WAP" (display labels live in `COMMUNITIES` in `index.html`). The first value is the main one. An item with several values is listed in each of those filters.
- `deadline`, `unconfirmed` and `note` are optional.
- An item goes under **Action / deadlines** when its status is `retirement`, `deprecation`, `advisory` or `breaking`, or when it has a `deadline`.
- If a day has nothing new, write `"items": []`. The page shows "Nothing new on this day."

## `data/index.json`
Lists every day file, newest first: `{"updated":"YYYY-MM-DD","days":[{"date":"YYYY-MM-DD","count":N}, …]}`.

## `data/deadlines.json`
Known future dates shown in the **Upcoming dates** box, which covers the next 120 days:
`{"deadlines":[{"date":"YYYY-MM-DD","title":"…","url":"https://…","communities":["IDSP"]}]}`.
Update an entry when its date changes. Entries with past dates are hidden automatically.

## Wording rules
- Summarize in your own words and link to the source. Don't copy article text.
- Keep the `impact` line neutral and factual. Don't predict support case volume or trends, and don't use internal or NDA information.
- The `note` is shown to visitors under the day's heading. Use it only for a one-line remark about the news itself (for example "Quiet day: only doc updates."). Never put details about how the day was gathered in it (searches, access problems, rechecks, removed items).
