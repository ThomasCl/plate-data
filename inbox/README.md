# Plate inbox

To log food in Plate, create ONE new file in this folder per meal or message, for example
`inbox/2026-12-07-1915-dinner.json`. Plate checks this folder every 2 minutes, logs everything in the file,
and then deletes the file. Do not edit report.md, daily.csv, food_log.csv or workouts.csv: they are
regenerated every night and changes there are lost.

File contents: plain JSON (no code fences needed), numbers with a dot as the decimal separator:

```json
{
  "date": "2026-12-07",
  "items": [
    {"name": "Spaghetti bolognese", "meal": "dinner", "grams": 450,
     "per100": {"kcal": 150, "protein": 7.5, "carbs": 18, "fat": 5, "fiber": 1.5, "sugar": 3, "salt": 0.6, "sat_fat": 2}},
    {"name": "Skyr", "meal": "snack", "grams": 150, "use_saved": true, "per100": {"kcal": 63, "protein": 11, "carbs": 4, "fat": 0.2}}
  ],
  "dinner": {"home": true, "cooked": false},
  "metrics": {"weight": 84.2}
}
```

- meal: breakfast, lunch, dinner or snack. grams = amount eaten (ml for drinks). per100 = values per 100 g/ml.
- An item whose name matches a saved food (see report.md) with "use_saved": true uses the stored values.
- "save": true also stores the item as a saved food (for example a nutrition label).
- dinner: home true/false, cooked true (I cooked) or false (someone else did). Optional.
- metrics: optional, e.g. weight. Plate ignores implausible values.
