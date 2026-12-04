<div align="center">
  <img src="assets/brand/smart-parking-logo.png" alt="Smart Parking Amman logo" width="150" />
  <h1>Smart Parking Amman</h1>
  <p><strong>Find a space. Reserve it. Park with less stress.</strong></p>
  <p>A proposed smart-parking service concept for drivers and parking operators in Amman, Jordan.</p>
</div>

---

## Project at a glance

**Smart Parking Amman** is an entrepreneurship and innovation concept for making it easier to find and use parking in busy areas of Amman. The idea is to connect drivers with participating parking spaces through a mobile application that can show availability, support advance reservations, enable digital payment, and guide the driver to the selected location.

> **Project status:** This repository documents a concept and a static user-interface prototype. It is not a deployed parking service. There is currently no live sensor network, backend, user authentication, reservation engine, payment processing, or production map integration.

## The problem

Drivers in busy parts of Amman may spend unnecessary time searching for an available parking space. This creates frustration, wastes fuel and time, and can add avoidable traffic around popular destinations. Parking operators and property owners may also lack a unified way to communicate space availability to drivers.

The original course proposal estimated that drivers might spend **10–25 minutes per day** looking for parking. Treat this as an initial project estimate, not a verified city-wide statistic; it should be tested through driver interviews and a pilot study before being used as an evidence-based claim.

## The proposed solution

A mobile-first platform that brings the parking journey into one flow:

1. **Find:** View participating parking locations on a map.
2. **Check:** See the reported availability of spaces, using clear status indicators.
3. **Reserve:** Select an available space and hold it for a limited period.
4. **Pay:** Complete payment through a supported payment partner.
5. **Navigate:** Open directions to the selected parking location.

The concept is intended for private-car drivers and may also serve parking operators, malls, hospitals, commercial properties, and—subject to partnership and approvals—public-sector parking initiatives.

## Concept screens

The supplied designs illustrate the intended experience. The labels remain in Arabic because the initial target audience is drivers in Jordan.

| Sign in | Parking map | Booking and payment |
|---|---|---|
| ![Sign-in concept](assets/screenshots/01-login-screen.png) | ![Parking map concept](assets/screenshots/02-live-parking-map.png) | ![Booking and payment concept](assets/screenshots/03-booking-and-payment.png) |

These are visual mockups only. The green and red parking indicators are illustrative; they are not connected to real parking sensors or a live availability feed.

## What is included in this repository?

- `prototype/design.html` — the original static HTML/CSS screen concept, with its logo path corrected.
- `assets/brand/` — the project logo.
- `assets/screenshots/` — the three most relevant UI concept screens.
- `docs/PROJECT_PROPOSAL.md` — the project explanation, proposed technical architecture, implementation phases, risks, and validation plan.

Unrelated draft slides, duplicate sketches, and pages containing team contact details or student identifiers were intentionally excluded from this clean package.

## Preview the HTML concept

Open `prototype/design.html` in a browser. It displays three phone-style screens. No installation is needed. The buttons and input fields are visual elements and do not perform real actions.

## Suggested future direction

Start with a small pilot and prove that drivers and parking operators will use the service. Do not begin by installing sensors across the city. First validate the workflow with one participating parking facility and manually maintained availability; then add sensors, real-time updates, payment integrations, and predictive analytics in stages.

See [`docs/PROJECT_PROPOSAL.md`](docs/PROJECT_PROPOSAL.md) for the detailed plan and recommended tools.

## Important note

Smart Parking Amman is an academic concept from an Entrepreneurship and Innovation project. The future implementation described in the proposal is a recommendation, not work already completed or a commitment from any municipality, parking operator, map provider, or payment company.
