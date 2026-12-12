# Small Shop Booking and Reply System

AI Bootcamp Project 12. A simple system for a mobile repair shop near a college campus, whose owner gets the same WhatsApp questions every day and loses track of repair bookings.

**Live demo:** https://sonam-codes08.github.io/Shop-Booking-System/

## The problem
Students message the shop all day with the same questions (timings, prices, "is my phone ready?"). The owner also finds it hard to remember which phone is at which stage of repair.

## The solution
1. **Google Form** for repair bookings, linked to a **Google Sheet** with a status column: Received, In repair, Ready, Collected.
2. **15 ready replies** to the most common customer questions, in English and Hindi.
3. **A reusable AI prompt** that answers any new question in the shop's own tone.
4. **This website**, a demo of the whole workflow.

## Website features
- **Book a repair:** a booking form that creates a new entry with an ID and the status "Received".
- **Tracker:** moves each repair through the four statuses and prepares a customer message in English and Hindi at every step.
- **Replies:** 15 questions with English and Hindi answers, with search, language switch and one-tap copy.
- **Reply prompt:** the reusable prompt with tone, shop facts and safety rules, plus a worked example.

## Built with
HTML, CSS and JavaScript only. No frameworks or external libraries. Includes automatic dark mode and a mobile-first layout.

## How to run
Open `index.html` in any browser. Nothing needs to be installed.

## How to customise
Open `index.html` and edit the `SHOP` object at the top of the script (name, hours and location). The replies and the prompt update from it.

## Notes
- Bookings are stored in the browser (localStorage), so they stay on one device. The real records live in the Google Form and Sheet.
- Shop name, prices and timings in this demo are placeholders.

## Author
Sonam, second-year BCA student.
