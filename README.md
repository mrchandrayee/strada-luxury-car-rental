# STRADA — Luxury Car Rental Website

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue?style=for-the-badge&logo=github)](https://mrchandrayee.github.io/strada-luxury-car-rental/)
[![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org) [![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org) [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](./LICENSE)

Responsive vanilla HTML, CSS and JavaScript recreation of the supplied 20.9-second screen recording.

## Run locally
1. Extract `strada-luxury-car-rental.zip`.
2. Open `index.html` in a modern browser.
3. No npm install, bundler or build step is required.

Optional local server:
```bash
python3 -m http.server 8000
```
Open `http://localhost:8000`.

## Source video observations

The recording shows a dark luxury-car rental landing page branded **STRADA**. Its headline is **“Luxury Cars For Every Journey.”** Visual language: near-black/forest-green backgrounds, soft olive gradients, fine muted borders, condensed white display type and vivid lime-green booking actions.

### Sections recreated
1. **Hero / booking**
   - STRADA navigation: Fleet, Deals, How it works, App, About; Reserve now
   - Choose a class: Sport, SUV, Sedan, Electric
   - Vehicle performance stats (the recording cycles values for different classes)
   - Booking controls: With driver / Without driver, pick-up, return, pick-up date, return date, round-trip, Book now
   - Dubai Marina appears as a selected pick-up location in the walkthrough

2. **Our Vehicle Fleet**
   - All, Sport, SUV, Sedan, Electric, Convertible filters
   - Vehicle cards, model, starting daily rate, seats and rating
   - Example visible card: Atlas X7 Luxury SUV, starting $219/day, 7 seats, 4.8 rating

3. **Deals**
   - “Enjoy Extra Miles With Our Best Deals”
   - Offer cards showing 37%, 58% and 25%

4. **How it works**
   - 01 Choose your car
   - 02 Book in a minute
   - 03 Drive away

5. **App promotion**
   - “Take Your Ride Anywhere With Our App”
   - Real-time notifications, 24/7 customer support, instant booking, live location tracking
   - Google Play and App Store buttons
   - Two phone mockups

6. **Story cards and footer**
   - “Not just a rental, but the start of a journey.”
   - “Explore more to find your comfort zone.”
   - Vehicle availability counter
   - Newsletter, Quick links and Support

## Interactions
- Hero class buttons update the car image and performance/rate details.
- Fleet category filters update the vehicle cards.
- Booking mode toggle switches driver selection.
- Round-trip toggle enables/disables return date.
- Date validation and booking request estimate (demo only).
- Deal carousel previous/next controls.
- Three-step timeline selection.
- Newsletter form validation and confirmation.
- Responsive mobile navigation.

## Extraction accuracy / limitations
This recording shows a website walkthrough, not a readable source-code editor. There are no original HTML/CSS/JS source snippets to transcribe. This project is therefore a fresh frontend reconstruction from the visible screens, copy, labels and interactions; it is not the original source repository.

Vehicle images are loaded from Unsplash URLs and Google Fonts are loaded online, so internet access is needed for those assets. Vehicle model data, ratings, prices, booking estimates, availability and newsletter confirmation are demo content. There is no live vehicle inventory, booking API, payment gateway, user account, app-store link or email marketing integration.

## 👨‍💻 Author

**mrchandrayee** · [GitHub](https://github.com/mrchandrayee)

## 📄 License

[MIT License](./LICENSE)
