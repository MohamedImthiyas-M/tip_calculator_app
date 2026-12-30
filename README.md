# Tip Calculator App

![Flutter](https://img.shields.io/badge/Flutter-Material%203-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3.x-0175C2?logo=dart&logoColor=white)
![Project](https://img.shields.io/badge/InternCircle-Project%2002-1D4ED8)

An interactive single-screen Flutter bill and tip calculator built with `StatefulWidget`, live `setState` updates, safe numeric parsing, a tip percentage slider, and a people-splitting counter.

## Preview

<!-- Upload your mobile preview screenshot to the repo root as screenshot.png -->
<p align="center">
  <img src="screenshot.png" alt="Tip Calculator App mobile preview" width="320" />
</p>

## Features

- Live calculation updates via `setState` and synced Dart getters (`_tip`, `_total`, `_tipPerPerson`, `_perPerson`)
- Safe bill input using `TextField` with `double.tryParse` (empty or invalid text safely defaults to `0`)
- Tip percentage `Slider` from `0%` to `30%` with discrete 1% steps
- Bill split counter with `+` / `-` `IconButton` controls (clamped so people count never drops below `1`)
- Highlighted result card showing **Total per Person**, **Total Tip**, **Tip / Person**, and **Total Bill** rounded to 2 decimal places
- One-tap **Reset** button in the `AppBar`
- Responsive mobile-first layout (`maxWidth: 400`, zero overflow on narrow screens)
- Zero third-party package dependencies (runs directly in DartPad)

## Project Structure

```text
tip_calculator_app/
├── lib/
│   └── main.dart             # Complete Flutter app (DartPad-ready)
├── analysis_options.yaml     # Flutter lint configuration
├── pubspec.yaml              # Package metadata & SDK constraints
├── screenshot.png            # Sample calculation screenshot (add on upload)
└── README.md                 # Project documentation & test results
```

## Run in DartPad

1. Open [dartpad.dev](https://dartpad.dev) and select **New** → **Flutter**.
2. Replace the sample code with the contents of [`lib/main.dart`](lib/main.dart).
3. Click **Run**.
4. Enter `1000`, leave tip at `10%`, set people to `4`, and verify the result shows **₹275.00** per person.

## Run Locally

```bash
git clone https://github.com/MohamedImthiyas-M/tip_calculator_app.git
cd tip_calculator_app
flutter pub get
flutter run
```

## Test Case Results

| Bill Amount | Tip % | People | Total Tip | Total Bill | Per Person | Status |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `1000` | `10%` | `4` | `₹100.00` | `₹1100.00` | **`₹275.00`** | Pass |
| `""` (empty) | `10%` | `1` | `₹0.00` | `₹0.00` | `₹0.00` | Pass |
| `"abc"` (invalid) | `15%` | `2` | `₹0.00` | `₹0.00` | `₹0.00` | Pass |
| `500` | `0%` | `2` | `₹0.00` | `₹500.00` | `₹250.00` | Pass |

## Requirements Checklist

- [x] `TextField` for bill amount with safe `double.tryParse`
- [x] `Slider` for tip percentage (`0%` to `30%`)
- [x] Split between people with `+` and `-` buttons (never below `1`)
- [x] Live results updated using `setState` and formatted with `toStringAsFixed(2)`
- [x] `1000`, `10%`, `4 people` test case yields `275.00` per person
