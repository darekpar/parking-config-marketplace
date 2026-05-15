# PPML Reference — Parkeon/Flowbird Pay & Display XML

## File Structure

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ppml version="2">
  <input_conditions>
    <!-- dayslist MUST come before weekly -->
    <repeatings type="dayslist" list="PUBLIC_HOLIDAYS">
      <output_condition tariff="FREE"/>
    </repeatings>
    <repeatings type="weekly">
      <day name="monday">
        <slot from="09:00" to="18:00">
          <output_condition tariff="STANDARD"/>
        </slot>
      </day>
      <!-- ... other days ... -->
    </repeatings>
  </input_conditions>
  <tariffs>
    <tariff name="FREE"><free/></tariff>
    <tariff name="STANDARD">
      <proportional>
        <slope duration="60" price="500"/>
      </proportional>
    </tariff>
  </tariffs>
  <lists>
    <days_list name="PUBLIC_HOLIDAYS">
      <day_range from="2026-01-01" to="2026-01-01"/>
      <!-- ... more entries ... -->
    </days_list>
  </lists>
</ppml>
```

## Tariff Types

### Proportional (linear rate)
```xml
<tariff name="STANDARD">
  <proportional>
    <slope duration="60" price="500"/>  <!-- 5 PLN/hr = 500 groszy per 60 min -->
  </proportional>
</tariff>
```

### Stairway (stepped pricing)
```xml
<tariff name="STEPPED">
  <stairway>
    <!-- prices are CUMULATIVE TOTALS, not incremental -->
    <stair duration="60" price="200"/>   <!-- first hour: 2 PLN total -->
    <stair duration="60" price="500"/>   <!-- second hour: 5 PLN total (not 3) -->
    <stair duration="60" price="900"/>   <!-- third hour: 9 PLN total (not 4) -->
    <maximum price="900"/>              <!-- cap at 9 PLN -->
  </stairway>
</tariff>
```

**CRITICAL**: PPML stair prices are CUMULATIVE totals. If the rate is 2 PLN first hour, 3 PLN second hour, 4 PLN third hour, the stair prices are 200, 500, 900 — not 200, 300, 400.

### Flat fee
```xml
<tariff name="FLAT">
  <flat price="300"/>  <!-- fixed 3 PLN regardless of duration -->
</tariff>
```

### Free
```xml
<tariff name="FREE"><free/></tariff>
```

## Days and Slots

```xml
<repeatings type="weekly">
  <day name="monday">
    <slot from="08:00" to="20:00">
      <output_condition tariff="STANDARD"/>
    </slot>
  </day>
  <day name="tuesday"><slot from="08:00" to="20:00"><output_condition tariff="STANDARD"/></slot></day>
  <day name="wednesday"><slot from="08:00" to="20:00"><output_condition tariff="STANDARD"/></slot></day>
  <day name="thursday"><slot from="08:00" to="20:00"><output_condition tariff="STANDARD"/></slot></day>
  <day name="friday"><slot from="08:00" to="20:00"><output_condition tariff="STANDARD"/></slot></day>
  <day name="saturday">
    <slot from="08:00" to="14:00">
      <output_condition tariff="SAT_RATE"/>
    </slot>
  </day>
  <!-- sunday: no slot = free -->
</repeatings>
```

## Holiday Lists

**RULE**: dayslist block MUST appear before the weekly block. Always explicit year-by-year day_range entries — no Easter formula in PPML (calculate Easter and write static dates).

### Poland — Public Holidays 2026–2029

Fixed dates (same every year):
- Jan 1 — New Year
- Jan 6 — Epiphany (Trzech Króli) ← Poland only, NOT Czech
- May 1 — Labour Day
- May 3 — Constitution Day ← Poland only
- Aug 15 — Assumption of Mary ← Poland only
- Nov 1 — All Saints' Day ← Poland only
- Nov 11 — Independence Day ← Poland only
- Dec 25 — Christmas Day
- Dec 26 — Second Day of Christmas

Easter-derived dates:
```
2026: Easter=Apr 5, Easter Mon=Apr 6, Pentecost=May 24, Corpus Christi=Jun 4
2027: Easter=Mar 28, Easter Mon=Mar 29, Pentecost=May 16, Corpus Christi=May 27
2028: Easter=Apr 16, Easter Mon=Apr 17, Pentecost=Jun 4, Corpus Christi=Jun 15
2029: Easter=Apr 1, Easter Mon=Apr 2, Pentecost=May 20, Corpus Christi=May 31
```

### Czech Republic — Public Holidays 2026–2029

**DIFFERENT from Poland. Do NOT use Polish holidays for Czech configs.**

Fixed dates:
- Jan 1 — New Year (Nový rok)
- May 1 — Labour Day (Svátek práce)
- May 8 — Liberation Day (Den vítězství) ← Czech only, not Poland
- Jul 5 — Cyril & Methodius Day ← Czech only
- Jul 6 — Jan Hus Day ← Czech only
- Sep 28 — Czech Statehood Day ← Czech only
- Oct 28 — Czech Independence Day ← Czech only
- Nov 17 — Freedom & Democracy Day ← Czech only
- Dec 24 — Christmas Eve (Štědrý den) ← Czech only (Poland has Dec 25+26)
- Dec 25 — Christmas Day
- Dec 26 — Second Christmas Day

Czech Republic does NOT have: Epiphany (Jan 6), Constitution Day (May 3), Pentecost, Corpus Christi, Assumption (Aug 15), All Saints (Nov 1), Independence Day (Nov 11).

Easter-derived dates:
```
2026: Good Friday=Apr 3, Easter Monday=Apr 6
2027: Good Friday=Mar 26, Easter Monday=Mar 29
2028: Good Friday=Apr 14, Easter Monday=Apr 17
2029: Good Friday=Mar 30, Easter Monday=Apr 2
```

### Sample days_list for Poland
```xml
<lists>
  <days_list name="PUBLIC_HOLIDAYS">
    <!-- 2026 -->
    <day_range from="2026-01-01" to="2026-01-01"/>
    <day_range from="2026-01-06" to="2026-01-06"/>
    <day_range from="2026-04-05" to="2026-04-06"/>
    <day_range from="2026-05-01" to="2026-05-01"/>
    <day_range from="2026-05-03" to="2026-05-03"/>
    <day_range from="2026-05-24" to="2026-05-24"/>
    <day_range from="2026-06-04" to="2026-06-04"/>
    <day_range from="2026-08-15" to="2026-08-15"/>
    <day_range from="2026-11-01" to="2026-11-01"/>
    <day_range from="2026-11-11" to="2026-11-11"/>
    <day_range from="2026-12-25" to="2026-12-26"/>
    <!-- repeat for 2027, 2028, 2029 -->
  </days_list>
</lists>
```
