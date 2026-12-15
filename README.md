# EMA ranking data

Daily export of ranking data of the European Mahjong Association.

## Files

```
countries/<code>.json                     member country, ISO-2 lowercase (United Kingdom: gb)
countries/guest.json                      guest players (EMA numbers 24…)
tournaments/<year>/<rules>-<number>.json  MERS tournament with results; rules mcr or rcr,
                                          number = EMA tournament number (0441, 1000001)
```

Absent field = not set. Dates are `yyyy-mm-dd`.

## Country

```jsonc
{
  "CountryCode": "xx",
  "Country": "Country Name",
  "Organisation": "National Mahjong Federation",        // optional
  "Website": "https://example.org/",                    // optional
  "Links": ["https://example.org/club"],                // optional
  "Events": [Event],                                    // optional
  "Players": [
    {
      "EmaNumber": "00000001",
      "FirstName": "Jane",
      "LastName": "Doe",
      "SortingName": "Doe, Jane",                       // optional
      "NativeName": "…",                                // optional
      "Club": "Example Club",                           // optional
      "Events": [Event]                                 // optional
    }
  ]
}
```

### Event

```jsonc
{
  "Type": "RefereeMCR",       // RefereeMCR, RefereeRCR; referee certifications come first
  "Date": "2020-01-01",       // yyyy-01-01 when only the year is known
  "ToDate": "2030-01-01",     // optional
  "EmaNumber": "00000002",    // optional
  "Reference": "…",           // optional
  "note": "City, Country"     // optional: seminar or other free text
}
```

## Tournament

```jsonc
{
  "Name": "Example Open 2026",
  "Country": "xx",
  "Ruleset": "RCR",                    // MCR or RCR
  "Url": null,                         // string or null
  "Place": "City",
  "Date": "2026-01-10",
  "ToDate": "2026-01-11",              // same as Date for one-day tournaments
  "DateDescription": null,             // string or null
  "Referee": [Person],                 // optional
  "Observer": [Person],                // optional
  "NrDays": 2,
  "NrPlayers": 60,
  "NrCountries": 7,
  "MersWeight": 3.0,
  "Results": [Result]
}
```

### Result

```jsonc
// RCR: Result is the final score
{ "Placement": 1, "EmaNumber": "00000001", "Result": 120000 }

// MCR: table points (halves possible) and contest points
{ "Placement": 1, "EmaNumber": "00000001", "Result": { "TablePoints": 24.0, "ContestPoints": 1200 } }

// player without EMA number: Player instead of EmaNumber
{ "Placement": 9,
  "Player": { "FirstName": "John", "LastName": "Doe", "RepresentingNationality": "xx" },
  "Result": { "TablePoints": 15.0, "ContestPoints": 600 } }
```

`"Substitute": true` marks a substitute (absent otherwise). A shared placement repeats the same
`Placement` (1, 2, 2, 4).

### Person

```jsonc
{ "Ema": "00000001" }                         // referee with EMA number
{ "FirstName": "Jane", "LastName": "Doe" }    // otherwise
```
