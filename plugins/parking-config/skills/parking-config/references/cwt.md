# CWT Reference — Flowbird Pay Station XML

## File Structure

```xml
<?xml version="1.0" encoding="UTF-8"?>
<CWT version="3">
  <CALENDAR>
    <!-- Fixed date rules -->
    <calendarRule name="NewYear"    rule="0" month="1"  day="1"/>
    <calendarRule name="LabourDay"  rule="0" month="5"  day="1"/>
    <calendarRule name="Christmas"  rule="0" month="12" day="25"/>
    <!-- Easter-relative rules (rule="4") -->
    <calendarRule name="EasterMon"  rule="4" day="101"/> <!-- Easter Monday = Easter+1, 100 base -->
  </CALENDAR>
  <TARIFF>
    <script><![CDATA[
      if ($daytype == 1) {
        return flat(0);
      }
      if ($weekday >= 2 && $weekday <= 6 && $hour >= 8 && $hour < 20) {
        return linear(500, 60);
      }
      return flat(0);
    ]]></script>
  </TARIFF>
  <PAYMENT currency="985"/>  <!-- PLN ISO 4217 numeric -->
</CWT>
```

## CALENDAR Rules

### rule attribute values
- `rule="0"` — fixed date (month + day required)
- `rule="1"` — first weekday of month
- `rule="2"` — last weekday of month
- `rule="4"` — Easter-relative (day attribute = Easter day number, Easter itself = 100)

### Easter-relative day numbers
- Good Friday = Easter - 2 → day="98"
- Easter Sunday = day="100"
- Easter Monday = Easter + 1 → day="101"
- Pentecost = Easter + 49 → day="149"
- Corpus Christi = Easter + 60 → day="160"

### Poland Calendar
```xml
<CALENDAR>
  <calendarRule name="NewYear"        rule="0" month="1"  day="1"/>
  <calendarRule name="Epiphany"       rule="0" month="1"  day="6"/>   <!-- Jan 6 — Poland only -->
  <calendarRule name="EasterMonday"   rule="4" day="101"/>
  <calendarRule name="LabourDay"      rule="0" month="5"  day="1"/>
  <calendarRule name="ConstitutionDay"rule="0" month="5"  day="3"/>   <!-- May 3 — Poland only -->
  <calendarRule name="Pentecost"      rule="4" day="149"/>             <!-- Poland only -->
  <calendarRule name="CorpusChristi"  rule="4" day="160"/>             <!-- Poland only -->
  <calendarRule name="Assumption"     rule="0" month="8"  day="15"/>   <!-- Poland only -->
  <calendarRule name="AllSaints"      rule="0" month="11" day="1"/>    <!-- Poland only -->
  <calendarRule name="IndependenceDay"rule="0" month="11" day="11"/>   <!-- Poland only -->
  <calendarRule name="Christmas1"     rule="0" month="12" day="25"/>
  <calendarRule name="Christmas2"     rule="0" month="12" day="26"/>
</CALENDAR>
```

### Czech Republic Calendar

**DIFFERENT from Poland. Do NOT copy Polish calendarRules into a Czech config.**

Czech Republic has Good Friday and Easter Monday but NOT Pentecost or Corpus Christi.
Czech Republic does NOT have: Epiphany (Jan 6), Constitution Day, Pentecost, Corpus Christi, Assumption (Aug 15), All Saints (Nov 1), Polish Independence Day (Nov 11).

```xml
<CALENDAR>
  <calendarRule name="NewYear"          rule="0" month="1"  day="1"/>
  <calendarRule name="GoodFriday"       rule="4" day="98"/>            <!-- Easter-2 — Czech only -->
  <calendarRule name="EasterMonday"     rule="4" day="101"/>
  <calendarRule name="LabourDay"        rule="0" month="5"  day="1"/>
  <calendarRule name="LiberationDay"    rule="0" month="5"  day="8"/>  <!-- May 8 — Czech only -->
  <calendarRule name="CyrilMethodius"   rule="0" month="7"  day="5"/>  <!-- Jul 5 — Czech only -->
  <calendarRule name="JanHus"           rule="0" month="7"  day="6"/>  <!-- Jul 6 — Czech only -->
  <calendarRule name="StatehoodDay"     rule="0" month="9"  day="28"/> <!-- Sep 28 — Czech only -->
  <calendarRule name="IndependenceDay"  rule="0" month="10" day="28"/> <!-- Oct 28 — Czech only -->
  <calendarRule name="FreedomDay"       rule="0" month="11" day="17"/> <!-- Nov 17 — Czech only -->
  <calendarRule name="ChristmasEve"     rule="0" month="12" day="24"/> <!-- Dec 24 — Czech only -->
  <calendarRule name="Christmas1"       rule="0" month="12" day="25"/>
  <calendarRule name="Christmas2"       rule="0" month="12" day="26"/>
</CALENDAR>
```

## Tariff Script Language

### Predicates
- `$daytype` — 1 if current day matches a calendarRule (public holiday), 0 otherwise
- `$weekday` — 1=Sunday, 2=Monday, 3=Tuesday, 4=Wednesday, 5=Thursday, 6=Friday, 7=Saturday
- `$hour` — current hour (0–23)
- `$minute` — current minute (0–59)
- `$timesinceorigin` — minutes since parking session started

### Rate Functions
- `linear(price, duration)` — proportional rate: `price` in smallest currency unit per `duration` minutes
  - Example: `linear(500, 60)` = 5 PLN per hour
  - Example: `linear(4000, 60)` = 40 CZK per hour
- `unit(price, duration)` — stepped: charge `price` for each full `duration` block
- `flat(price)` — fixed charge regardless of duration; `flat(0)` = free

### Script Structure

```javascript
// Check holiday first
if ($daytype == 1) {
  return flat(0);
}

// Weekdays Mon-Fri
if ($weekday >= 2 && $weekday <= 6 && $hour >= 8 && $hour < 20) {
  return linear(500, 60);  // 5 PLN/hr
}

// Saturday morning
if ($weekday == 7 && $hour >= 8 && $hour < 14) {
  return linear(200, 60);  // 2 PLN/hr
}

// Outside paid hours = free
return flat(0);
```

### Weekday Numbers Reference
| $weekday | Day |
|----------|-----|
| 1 | Sunday |
| 2 | Monday |
| 3 | Tuesday |
| 4 | Wednesday |
| 5 | Thursday |
| 6 | Friday |
| 7 | Saturday |

## PAYMENT Element

```xml
<PAYMENT currency="985"/>   <!-- PLN -->
<PAYMENT currency="203"/>   <!-- CZK -->
<PAYMENT currency="978"/>   <!-- EUR -->
```

ISO 4217 numeric codes:
- PLN (Polish Złoty) = 985
- CZK (Czech Koruna) = 203
- EUR (Euro) = 978
- HUF (Hungarian Forint) = 348
- RON (Romanian Leu) = 946
