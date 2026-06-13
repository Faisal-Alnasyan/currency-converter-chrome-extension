# Currency & Unit Converter — Chrome Extension

A lightweight Chrome extension that combines a real-time currency converter (160+ currencies), unit converters for 7 measurement types, and a built-in calculator — all in one popup.

**[Install from Chrome Web Store](https://chromewebstore.google.com/detail/currency-unit-converter/nklmanojomgdobamcnogcbnielljjpfm)**

---

## Features

### Currency Converter
- Live exchange rates for 160+ world currencies via [ExchangeRate-API](https://www.exchangerate-api.com/)
- Searchable dropdown — type to find any currency instantly
- Smart caching: rates are cached and only re-fetched when the API has new data
- Works offline using the last cached rates
- Remembers your last selected currencies and amount across sessions

### Unit Converters
| Converter | Units |
|---|---|
| Length / Distance | Meters, Kilometers, Centimeters, Millimeters, Miles, Yards, Feet, Inches |
| Mass / Weight | Kilograms, Grams, Milligrams, Pounds, Ounces, Metric Tons |
| Temperature | Celsius, Fahrenheit, Kelvin |
| Volume | Liters, Milliliters, Gallons, Quarts, Pints, Cups, Fluid Ounces, Tablespoons, Teaspoons |
| Area | Square Meters, Square Kilometers, Square Centimeters, Square Feet, Square Yards, Square Miles, Acres, Hectares |
| Speed | m/s, km/h, mph, ft/s, Knots, Mach |
| Time | Seconds, Minutes, Hours, Days, Weeks, Months, Years, Milliseconds |

### Calculator
- Basic arithmetic: addition, subtraction, multiplication, division
- Equation display with full expression history
- Backspace and clear (AC) support

---

## Tech Stack

- **Vanilla JavaScript** — no frameworks
- **Tailwind CSS** — utility-first styling
- **Flowbite** — searchable dropdown components
- **Chrome Extension Manifest V3**
- **chrome.storage.local** — persistent user preferences
- **ExchangeRate-API** — live currency rates

---

## Project Structure

```
├── manifest.json       # Chrome Extension config (Manifest V3)
├── popup.html          # Full UI — all pages in one file, toggled by JS
├── calculator.js       # All logic: calculator, converters, currency API, storage
├── input.css           # Tailwind CSS source
├── output.css          # Compiled Tailwind CSS
├── tailwind.js         # Tailwind CDN script
├── flowbite.min.js     # Flowbite component library
└── icons/              # Extension and tool icons
```

---

## Local Development

1. Clone the repo:
   ```bash
   git clone https://github.com/Faisal-Alnasyan/currency-converter-chrome-extension.git
   ```

2. Open Chrome and go to `chrome://extensions/`

3. Enable **Developer mode** (top right toggle)

4. Click **Load unpacked** and select the project folder

5. The extension will appear in your toolbar

> To test outside the extension (in a browser tab), set `IS_LOCAL_TESTING = true` in `calculator.js` — this switches storage from `chrome.storage.local` to `localStorage`.

---

## License

MIT
