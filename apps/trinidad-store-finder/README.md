# Trinidad Store Finder

A standalone, static B3N Industries application for comparing local Trinidad and Tobago retail prices with estimated US import landed costs.

## Run locally

Open `index.html` in a modern browser. No build step, server, API key, account, or third-party dependency is required.

## Current calculator model

- Converts US item price and domestic US shipping using the user-entered USD/TTD exchange rate.
- Adds courier freight using entered boxed weight and a manually entered TTD-per-pound rate.
- Estimates insurance as a percentage of goods plus freight.
- Calculates customs value (CIF), online purchase tax, duty, VAT, and other entered fees.
- Compares estimated landed cost with the entered local retail price.

The default 7% online purchase tax and 12.5% VAT are editable. Default courier freight, insurance and duty values are illustrative placeholders, not live courier tariffs or verified product-specific customs rates. The app does not currently model dimensional weight, minimum courier charges, brokerage formulas, product tariff classification, exemptions, warranty, or used/refurbished condition. Confirm tax bases and actual customs treatment with the courier or relevant authority.

## Deployment

Deploy this directory as a separate static site (for example, a dedicated GitHub Pages project or another static host). It does not modify the main B3N website or its navigation.
