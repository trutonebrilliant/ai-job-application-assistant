# Tracker and Dashboard Notes

The tracker is a Google Sheet with one row per application. A separate **Dashboard** tab reads it with formulas, so it updates by itself. You can try these by importing [`../samples/alex-example/tracker.csv`](../samples/alex-example/tracker.csv) into a new Google Sheet and naming the tab `Tracker`.

## Tracker columns (sample)

| Col | Name | Filled by | Notes |
|---|---|---|---|
| A | Company Name | AI | |
| B | Job Title | AI | |
| C | Location/Remote | AI | |
| D | Salary | AI | Numbers in K, no commas, e.g. `$90K to $110K CAD (asked $100K)` |
| E | Application Date | AI | A real date |
| F | Response | Person | e.g. `Rejected`, or `Aged Out` after 90 days of silence |
| G to I | Links | AI | Posting, resume, cover letter |
| J | Overall Fit | AI | 1 to 5 |
| K to P | Categories | AI | Checkboxes: Consulting, Busdev/Sales, Light Sales, PM / Delivery, Transformation, Tech |
| Q | Prep Card | AI | Link |
| R to V | Callback, Interview, 2nd, 3rd, Offer | Person | A date means yes |
| W | Offer Amount | Person | |
| X | Key Contact | AI if named in the posting | |
| Y | Variable | AI | Y/N: does the salary ask include bonus? Bonus never counts as salary |

## Dashboard formulas

**Total applications**
```
=COUNTA(Tracker!A2:A)
```

**Applications per day (whole search)**
```
=COUNTA(Tracker!A2:A) / (TODAY() - MIN(Tracker!E2:E) + 1)
```

**Applications per day for one month** (month start date in `A2`; the current month only counts days so far)
```
=COUNTIFS(Tracker!E2:E, ">="&A2, Tracker!E2:E, "<"&EDATE(A2,1))
 / (MIN(EDATE(A2,1), TODAY()+1) - MAX(A2, MIN(Tracker!E2:E)))
```
List the last 12 month starts in a column (for example `=EOMONTH(TODAY(),-12)+1` and so on) and chart them as bars.

**Callback rate** (any date in Callback counts)
```
=COUNT(Tracker!R2:R) / COUNTA(Tracker!A2:A)
```

**Interview rate and offer rate**: same pattern with columns S and V.

**Rejection rate** (Aged Out counts as a rejection)
```
=(COUNTIF(Tracker!F2:F, "*reject*") + COUNTIF(Tracker!F2:F, "Aged Out")) / COUNTA(Tracker!A2:A)
```

**Average fit**
```
=AVERAGE(Tracker!J2:J)
```

**Category mix** (how many roles were tagged Consulting, and so on)
```
=COUNTIF(Tracker!K2:K, TRUE)
```

## Average salary

A helper column turns each Salary cell into one number. If the cell has an ask, it uses the ask; otherwise it uses the posted range. A range is averaged. Put this in a helper column next to the tracker (row 2, then fill down):

```
=IF(OR(D2="", D2="Not listed"), "",
  LET(part, IF(REGEXMATCH(D2, "asked"), REGEXEXTRACT(D2, "asked ([^)]*)"), D2),
      AVERAGE(SPLIT(TRIM(REGEXREPLACE(part, "[^0-9.]+", " ")), " ")) * 1000))
```

Then the dashboard tile is simply:
```
=AVERAGE(Z2:Z)
```

Notes:
- This is why the Salary column must have no thousands commas: `$92,880` would be read as two numbers, 92 and 880.
- Currencies are not converted. Keep postings in one currency or add a conversion step.

## Aged Out rule

Any application with an Application Date 90 or more days ago, a blank Response and no callback or interview dates is marked `Aged Out`. The assistant does this sweep each time it adds a new row, and it never overwrites a Response that is already filled in.

In the sample CSV, the Bluefin Analytics row shows this.
