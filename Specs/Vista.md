# Vista

A 3D concert preview app to show the POV of seats within a stadium/venue, when booking tickets for a concert, and runs entirely on your desktop/phone browser.

## Functionalities:
1. A home page that shows available stadiums and concerts coming up, shown as events, with optional filters to sort by country, city, date, time, distance and price(of the lowest rate ticket).
2. A preview of the stadium when hovering over an event, full screen version of it when you click on it.
3. Color code and sort seats by zone, which is the first layer a user clicks on, after which they can select a specific seat.
4. Account creation to rate seats the user has been in, save seats from past events, and bookmark specific seats for future events.
5. Filter seats by popularity/rating.
6. Search, to go directly to seats known by the user beforehand.
7. Look around interactively when in a seat with the option to jump to another seat in the line of sight by clicking on it.
8. Compare ratings of different seats/zones side by side.
9. Show nearest restrooms, exits, food stalls and other POIs at every stage of the visuals.


## Features:
1. Use pictures to create a point-cloud model of stadiums/venues when an existing model does not exist(implement this at the end of the project, this has the least functional importance).
2. Smooth UX transitions between pages, sections, switching seats and any other click on the website.
3. No noticeable hitches/stutters/lags in rendering and can efficiently run on lower end machines/phones.
4. Dark, warm, constructivism-esque, UI/UX with a hand-drawn style.

## Tech Stack:
Code maintainability and readability takes highest precedence. Currently only running this app locally on my laptop. No servers, or DB yet until implementation of user accounts. All backend is in Python with a thin, focused TypeScript/JavaScript 3D UI shell for the actual browser viewport. Use vertical slice architecture and keep code reliable and easily extensible.

## Additional Information
This app has a single core focus: A way for users to know beforehand what the view from a certain seat looks like, before they book the tickets for any concert/event. Everything is built around this function and making it a fast, smooth and fun UX.
