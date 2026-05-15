# MPP Reference — EasyPark Mobile App JSON Tariff

## File Structure

MPP is a JSON array containing one tariff object per zone/configuration.

```json
[
  {
    "zoneId": "ZONE_001",
    "currency": "PLN",
    "timeBasedTariffs": {
      "pricingUnits": [
        {"duration": 60, "price": 200},
        {"duration": 60, "price": 300},
        {"duration": 60, "price": 400}
      ],
      "dailyCap": {
        "enabled": true,
        "price": 3000
      }
    },
    "operatingHours": {
      "weekdays": {"from": "08:00", "to": "20:00"},
      "saturday": {"from": "08:00", "to": "14:00"},
      "sunday": null
    },
    "holidays": {
      "freeParking": true,
      "customHolidays": [
        "2026-01-01",
        "2026-01-06"
      ]
    }
  }
]
```

## CRITICAL: Incremental Prices

**MPP pricingUnit prices are INCREMENTAL — the price for that band only, not the running total.**

Example: tariff is 2 PLN first hour, 3 PLN second hour, 4 PLN third hour:
```json
"pricingUnits": [
  {"duration": 60, "price": 200},   // 2 PLN for first hour
  {"duration": 60, "price": 300},   // 3 PLN for second hour (NOT 500)
  {"duration": 60, "price": 400}    // 4 PLN for third hour (NOT 900)
]
```

This is the OPPOSITE of PPML stairway where prices are cumulative. Be careful when generating both formats for the same site.

## Daily Cap

The `dailyCap` is a rolling 24-hour maximum charge, unique to MPP:
```json
"dailyCap": {
  "enabled": true,
  "price": 3000  // 30 PLN maximum per 24-hour period
}
```

## Operating Hours

```json
"operatingHours": {
  "weekdays": {"from": "08:00", "to": "20:00"},
  "saturday": {"from": "08:00", "to": "14:00"},
  "sunday": null,       // null = free / no paid parking
  "publicHoliday": null // null = free
}
```

## Holiday Calendars

### Poland — customHolidays 2026–2029

```json
"customHolidays": [
  "2026-01-01", "2026-01-06", "2026-04-05", "2026-04-06",
  "2026-05-01", "2026-05-03", "2026-05-24", "2026-06-04",
  "2026-08-15", "2026-11-01", "2026-11-11", "2026-12-25", "2026-12-26",
  "2027-01-01", "2027-01-06", "2027-03-28", "2027-03-29",
  "2027-05-01", "2027-05-03", "2027-05-16", "2027-05-27",
  "2027-08-15", "2027-11-01", "2027-11-11", "2027-12-25", "2027-12-26",
  "2028-01-01", "2028-01-06", "2028-04-16", "2028-04-17",
  "2028-05-01", "2028-05-03", "2028-06-04", "2028-06-15",
  "2028-08-15", "2028-11-01", "2028-11-11", "2028-12-25", "2028-12-26",
  "2029-01-01", "2029-01-06", "2029-04-01", "2029-04-02",
  "2029-05-01", "2029-05-03", "2029-05-20", "2029-05-31",
  "2029-08-15", "2029-11-01", "2029-11-11", "2029-12-25", "2029-12-26"
]
```

### Czech Republic — customHolidays 2026–2029

**DIFFERENT from Poland.** Czech Republic has Good Friday, Liberation Day (May 8), and Czech-specific dates. Does NOT have Epiphany, Pentecost, Corpus Christi, Assumption, or All Saints.

```json
"customHolidays": [
  "2026-01-01", "2026-04-03", "2026-04-06",
  "2026-05-01", "2026-05-08", "2026-07-05", "2026-07-06",
  "2026-09-28", "2026-10-28", "2026-11-17",
  "2026-12-24", "2026-12-25", "2026-12-26",
  "2027-01-01", "2027-03-26", "2027-03-29",
  "2027-05-01", "2027-05-08", "2027-07-05", "2027-07-06",
  "2027-09-28", "2027-10-28", "2027-11-17",
  "2027-12-24", "2027-12-25", "2027-12-26",
  "2028-01-01", "2028-04-14", "2028-04-17",
  "2028-05-01", "2028-05-08", "2028-07-05", "2028-07-06",
  "2028-09-28", "2028-10-28", "2028-11-17",
  "2028-12-24", "2028-12-25", "2028-12-26",
  "2029-01-01", "2029-03-30", "2029-04-02",
  "2029-05-01", "2029-05-08", "2029-07-05", "2029-07-06",
  "2029-09-28", "2029-10-28", "2029-11-17",
  "2029-12-24", "2029-12-25", "2029-12-26"
]
```
