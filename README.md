# Recipe App - Module 10 Assignment

This app parses a JSON list of food recipes and shows them in a ListView.

## How to run

```
flutter pub get
flutter run
```

## What I did

- Created a `Recipe` model class with a `fromJson()` method
- Used `jsonDecode()` from `dart:convert` to parse the JSON string
- Displayed the recipes using `ListView.builder` with `ListTile`
