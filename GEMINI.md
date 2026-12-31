# CheapCarRent

Use this extension only when the user wants to find or compare rental cars.

- If the pickup location is unclear, call `list_locations` to find the supported city or airport and its exact spelling.
- Call `search_cars` with the pickup location and dates. Pass `countryCode` and `cityParam` from `list_locations` as `country` and `city`, or pass an airport `iata` code.
- Both tools are read-only. This extension cannot book, take payments, or collect personal data.
- Show the offer links. Booking happens on https://cheapcarent.com, where live prices and rental terms are shown. Search prices are not guaranteed quotes.
