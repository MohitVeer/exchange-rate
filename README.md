# Exchange Rate Calculator

A two-currency converter: pick a currency on each side, type an amount, and the converted value updates instantly using live rates from a public exchange-rate API.

## Overview

Two `<select>` dropdowns (each populated with the same list of ~50 currency codes) and two number inputs make up the interface. Changing either currency or typing into either amount field triggers a recalculation, and a swap button flips the two currencies in place.

## Why I Built It

This project was focused on wiring a UI up to a real external API using a `.then()` promise chain rather than `async`/`await`, and on making a form feel "live" — recalculating on every keystroke and dropdown change instead of requiring a submit button.

## Features

- Convert between any two currencies from the dropdown lists
- Recalculates on amount input, on currency change, and reruns automatically after a swap
- Swap button that exchanges the two selected currencies and immediately recalculates
- Displays the current exchange rate as a readable "1 X = Y Z" string
- Shows a plain error message in place of the rate if the exchange rate request fails

## JavaScript Concepts

- **`fetch` with a `.then()` chain**: retrieving JSON from the exchange rate API and handling the response without `async`/`await`
- **Promise error handling**: a `.catch()` on the fetch chain so a failed or offline request surfaces a message instead of leaving the UI silently blank
- **Event-driven recalculation**: `change` listeners on the selects and `input` listeners on the amount fields all call the same `calculate()` function
- **DOM value read/write**: reading `.value` from selects/inputs and writing back a computed, formatted amount

## How It Works

`calculate()` reads the two selected currency codes, fetches the latest rates from `https://open.exchangerate-api.com/v6/latest`, and computes the target rate as `rates[currency_two] / rates[currency_one]` (the API returns all rates relative to a single base currency, so dividing gives the rate between any two). It then writes the rate into the page and multiplies it by the first amount field to fill in the second. Every input/select on the page is wired to call `calculate()` again, so results stay current as you type or change a currency. If the fetch fails, a `.catch()` on the promise chain writes a short error message into the rate display instead of leaving it blank.

## How to Run

Open `index.html` in a browser. It needs network access to reach `https://open.exchangerate-api.com/v6/latest` — if that request fails (offline, rate-limited, etc.), the rate display now shows an error message instead of nothing.

## Technologies

- Vanilla JavaScript (ES6, Promises)
- [open.exchangerate-api.com](https://open.exchangerate-api.com/v6/latest) public exchange rate API
- CSS with a custom-styled `<select>` arrow

## What I Learned

The original fetch chain had no `.catch()`, so a failed request (offline, CORS issue, API downtime) would leave the rate field blank with no indication anything went wrong. Adding a `.catch()` that writes a plain-language message into the same element the rate normally occupies was a simple way to make failure visible without building a separate error-handling UI.

## Future Improvements

- Cache the fetched rates briefly instead of re-fetching on every keystroke
- Add a loading indicator while the request is in flight
- Validate non-numeric or negative amount input
