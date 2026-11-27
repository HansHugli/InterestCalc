---
title: "InterestCalc"
source: "https://github.com/HansHugli/InterestCalc"
summary: "A one-page web calculator that shows how an investment grows with compound interest, and what is left after US capital gains tax and inflation."
updated: "2026-11-27"
---

# InterestCalc

## What it does

InterestCalc is a single web page, titled "Compound Interest: Inflation & Tax Brackets". You move sliders for a starting amount, a yearly return, the number of years and a monthly contribution, and it draws how the money grows year by year. It then takes off US long-term capital gains tax on the gain and inflation, so you see what the end balance is worth in today's money. It runs in any browser and is published to GitHub Pages from this repo.

## Features

- **Sliders**: starting amount ($1,000 to $100,000), annual return (1% to 20%), years (1 to 50), monthly contribution ($0 to $2,000).
- **Inflation**: a slider from 0% to 10%, and preset buttons for 2%, 2.4%, 3.1% and 8%.
- **Capital gains tax**: the 2026 long-term rates (0%, 15%, 20%) for Single or Married filing jointly, picked from an annual income slider up to $700K, plus the 3.8% net investment income tax above $200K (Single) or $250K (joint).
- **Bracket bar**: a coloured bar of the three brackets with your income's bracket lit, and a line giving the effective rate.
- **Totals**: nominal balance, after-tax balance, real after-tax value, the tax and inflation drag, and the real after-tax gain over what you put in.
- **Chart**: lines for the nominal balance, after-tax balance, real after-tax value, amount invested and gain, with the values on hover.
- **Light and dark**: a toggle at the top right; dark is the default.

## How to run it

- Open `index.html` in a browser; nothing to install or build.
- Published: every push to `main` runs the GitHub Actions workflow in `.github/workflows/`, which deploys the whole repo to GitHub Pages.
- There are no tests and no package manifest.

## Where its data lives

- Nothing is stored. The slider values are lost when the page is closed or reloaded.
- The whole app is `index.html` in git. `.hintrc` holds settings for the webhint linter.

## Limits and privacy

- The page loads the Chart.js library from the jsDelivr CDN, with no version pinned, so it needs a network connection and a new Chart.js release could change or break the chart.
- Nothing you enter is sent anywhere.
- The maths is a rough model: contributions are added once a year (12 times the monthly amount), the return is the same every year, and the tax rate is set from income alone and taken off the whole gain at the end as if it were all long-term gains. No state tax, fees or dividends.
- Inflation only discounts the result; the return itself is not adjusted.
- The figures shown under the sliders before the page script runs (for example 7% and 20 yrs) are placeholders; they are replaced as soon as the page loads.
- The tax brackets are written into the page; they must be updated by hand for a new tax year.
- Every file in the repo, this one too, is published on the GitHub Pages site.
