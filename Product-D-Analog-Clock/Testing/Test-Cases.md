# Analog Clock: Stage 6: Test Cases

## Functional Test Cases

| ID | Req | Test Scenario | Expected Result | Status |
|---|---|---|---|---|
| A-F01 | FR-01 | Inspect hour hand | Shortest and thickest hand is visible | Pending |
| A-F02 | FR-02 | Inspect minute hand | Longer than hour hand | Pending |
| A-F03 | FR-03 | Inspect second hand | Longest and thinnest hand is visible | Pending |
| A-F04 | FR-04 | Set time to 03:00 | Hour hand points to 3 and minute hand to 12 | Pending |
| A-F05 | FR-05 | Set time to 10:15 | Minute hand points to 3 | Pending |
| A-F06 | FR-06 | Observe second hand for 60 seconds | Completes one full rotation | Pending |
| A-F07 | FR-07 | Observe all three hands | Hands show synchronized time | Pending |
| A-F08 | FR-08 | Inspect clock numerals | 12 numerals correctly positioned | Pending |
| A-F09 | FR-09 | Count clock markings | 60 markings, including 12 major markings | Pending |
| A-F10 | FR-10 | Inspect centre pivot | Centre cap covers hand mounting point | Pending |
| A-F11 | FR-14 | Adjust time using setting knob | Clock displays the adjusted time | Pending |
| A-F12 | FR-15 | Insert compatible battery | Clock starts operating | Pending |
| A-F13 | FR-16 | Inspect protective casing | Internal components are properly protected | Pending |

## Edge-Case Test Cases

| ID | Req | Scenario | Expected Result | Status |
|---|---|---|---|---|
| A-E01 | FR-04 | Set time to 12:00 | Hour hand points to 12 | Pending |
| A-E02 | FR-04 | Set time to 11:59 | Hands show the correct position before the hour changes | Pending |
| A-E03 | FR-06 | Observe second hand for multiple rotations | Hand moves continuously without obstruction | Pending |
| A-E04 | FR-07 | Check hands at different times | All hands remain synchronized | Pending |
| A-E05 | FR-14 | Adjust time repeatedly | Clock responds correctly to each adjustment | Pending |
| A-E06 | FR-15 | Remove and replace battery | Clock resumes after time is reset if necessary | Pending |
| A-E07 | FR-12 | Inspect hand clearance | Hands do not touch each other or the dial | Pending |
| A-E08 | NFR-07 | Run clock continuously for 24 hours | No unexpected stopping or mechanical failure | Pending |

## Usability Test Cases

| ID | Task | Pass Criterion | Status |
|---|---|---|---|
| A-U01 | Child reads the time | Can distinguish hour and minute hands | Pending |
| A-U02 | Read clock from 2 metres | Numbers and hands are clearly visible | Pending |
| A-U03 | Inspect clock face | Numerals and markings are easy to understand | Pending |
| A-U04 | Adjust clock time | Setting knob is easy to operate | Pending |
| A-U05 | Inspect clock casing | Clock is easy and safe to handle |
| A-U06 | Observe normal operation | No unusual noise or hand obstruction | Pending |

## Testing Equipment
- Quartz analog clock prototype.
- Compatible battery.
- Reference clock or stopwatch.
- Measuring scale or protractor.
- Screwdriver and multimeter.
