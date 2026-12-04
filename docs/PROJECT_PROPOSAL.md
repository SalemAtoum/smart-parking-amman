# Smart Parking Amman — Project Concept and Future Implementation Plan

## 1. Executive Summary

Smart Parking Amman is a proposed digital parking platform designed for busy areas of Amman, Jordan. It aims to reduce the uncertainty and wasted effort involved in finding a parking space by bringing parking discovery, availability information, reservations, digital payment, and navigation into one mobile experience.

The original project is an **entrepreneurship and innovation concept**, supported by an initial UI design. It is not a completed software product. The HTML file in this repository is a static visual prototype; it does not connect to real parking spaces, sensors, maps, accounts, reservations, or payment services.

## 2. The Problem

Finding parking in crowded commercial, educational, medical, and business areas can be frustrating. Drivers may circle nearby streets or parking facilities without knowing which spaces are free. This can:

- Waste drivers' time and fuel.
- Add unnecessary vehicle movement around busy destinations.
- Increase uncertainty when visiting an unfamiliar area.
- Make it harder for parking operators to communicate availability and manage demand.

The original course material mentions an estimate of 10–25 minutes per day spent searching for parking. This figure should be treated as a **project estimate that requires validation**, not as a confirmed statistic for all drivers in Amman.

## 3. The Proposed Solution

Smart Parking Amman would provide a mobile application connected to participating parking facilities and, in a later phase, to occupancy sensors installed at individual spaces.

The intended user journey is:

1. **Create an account:** The driver registers using a phone number and basic account details.
2. **Search on a map:** The app displays participating parking facilities near the driver's destination.
3. **Check availability:** Parking spaces are marked as available, occupied, or temporarily unavailable. Availability should include a last-updated time so users can judge how fresh the information is.
4. **Select and reserve:** The driver chooses an available space and confirms a reservation. The system temporarily holds the space to reduce double-booking risk.
5. **Pay:** The driver completes payment using a payment method supported by the service and its approved payment partner.
6. **Navigate:** The app provides directions to the selected facility or opens the route in a navigation application.
7. **Complete the session:** The reservation is checked in, extended, or closed according to the facility's rules.

## 4. Main Features

### Driver application

- Phone-based account registration and sign-in.
- Map-based search for participating parking locations.
- Availability indicators for individual spaces or facility-level capacity.
- Filters such as distance, price, and facility type.
- Reservation with a clear start time, duration, price, and expiry policy.
- Digital payment through integrated providers after commercial onboarding.
- Directions to the selected parking facility.
- Reservation history, receipts, and cancellation information.

### Parking operator dashboard

A future web dashboard would allow an authorized parking operator to:

- Register facilities and define parking spaces.
- Set prices, operating hours, and reservation rules.
- View occupancy and reservation status.
- Correct sensor errors or manually update availability.
- Review utilization, revenue, and operational reports.

### Smart occupancy and analytics

In a later phase, sensors could report whether a parking space is occupied. Once enough reliable historical data exists, an analytics module could estimate demand by location, day, and time, and recommend suitable parking options.

## 5. Target Users and Potential Partners

**Primary users:** Private-car drivers in congested areas of Amman, including people visiting shopping areas, universities, hospitals, offices, and other busy destinations.

**Potential supply-side partners:** Private parking operators, shopping malls, hospitals, commercial buildings, and other property owners with managed parking facilities.

**Potential public-sector stakeholders:** The Greater Amman Municipality and relevant transport or urban-planning entities. Any public-space deployment would require formal coordination, permits, and an agreed operating model; no partnership is implied by this concept.

## 6. Proposed Business Model

The original concept identifies commercial partnerships with malls, hospitals, and parking operators as an opportunity. The following are **business-model options to test**, not confirmed revenue arrangements:

- A service fee or commission on completed reservations.
- A monthly software/service subscription for private parking operators.
- A facility-management package with occupancy analytics and reporting.
- A custom contract for a larger property or public-sector deployment.

The best model should be selected after interviews with operators and a pilot that measures willingness to pay, operating costs, and booking volume.

## 7. Recommended Technical Architecture

The following stack is a practical recommendation for a future implementation. It is not part of the current prototype.

| Layer | Recommended technology | Purpose |
|---|---|---|
| Mobile application | **Flutter (Dart)** | One codebase for Android and iOS; build the driver experience. |
| Maps and routing | **Google Maps for Flutter** and **Google Maps Routes API** | Display map locations and calculate routes. Usage, billing, API-key restrictions, and attribution requirements must be configured. |
| Backend API | **Python FastAPI** | Handle accounts, facilities, availability, reservations, pricing, payments, and device events. |
| Database | **PostgreSQL + PostGIS** | Store users, facilities, parking spaces, reservations, and geographic locations; support nearby-space queries. |
| Authentication and live updates | **Supabase Auth and Realtime** (or equivalent services) | Manage user sessions and deliver availability changes to connected clients. |
| IoT messaging | **MQTT over TLS** | Transfer occupancy events securely from sensor devices or gateways to the backend. |
| Prototype hardware | **ESP32-based development node plus suitable occupancy sensor** | Test one or a few spaces before selecting production-grade devices. Sensor type depends on whether the space is street-side, surface-lot, or indoor/covered. |
| Operator dashboard | **React / Next.js** | Allow parking operators to configure facilities and monitor status. |
| Future analytics | **Python, pandas, and scikit-learn** | Analyze occupancy history and later test demand-prediction models. |

### High-level data flow

```mermaid
flowchart TD
    A[Parking-space sensor] --> B[ESP32 or site gateway]
    B --> C[MQTT broker over TLS]
    C --> D[Python FastAPI backend]
    D --> E[(PostgreSQL + PostGIS)]
    E --> F[Realtime availability updates]
    F --> G[Flutter mobile app]
    G --> H[Map and route service]
    G --> I[Approved payment provider]
    J[Operator web dashboard] <--> D
    D --> K[Future demand analytics]
    E --> K
```

### How the system would work

1. A sensor detects a change in the occupancy state of a parking space.
2. A local device or gateway sends a timestamped event to an MQTT broker using an encrypted connection.
3. The backend validates the device and event, updates the space status, and records the event history.
4. PostgreSQL stores the facility, space, reservation, and event data. PostGIS supports location-based queries such as finding nearby spaces.
5. Realtime updates notify the app when availability changes.
6. When a driver reserves a space, the backend uses a database transaction and a short reservation hold to prevent two users from booking the same space simultaneously.
7. Payment confirmation must come from the payment provider's verified server-side callback or reconciliation process—not merely from a success screen in the app.
8. The app displays directions to the facility or launches the chosen navigation service.

## 8. IoT Hardware Approach

The sensor should be selected after surveying the actual parking environment:

- **Indoor or covered parking:** An overhead ultrasonic sensor may be suitable where mounting and power are available.
- **Outdoor or curbside spaces:** A ground-mounted magnetic/vehicle-presence sensor may be evaluated, subject to installation, weather, maintenance, and tampering tests.
- **Connectivity:** A small ESP32-based prototype can demonstrate device-to-cloud messaging. A city-scale deployment may require a more suitable low-power wide-area or cellular network, depending on coverage, battery life, and operating cost.

A pilot should test sensor accuracy, false detections, device downtime, battery life, weather resistance, and maintenance effort before choosing a production vendor. Do not assume that one sensor model is suitable for every location.

## 9. Payments and Local Integrations

The initial interface shows Zain Cash, eFAWATEERcom, and Apple Pay as example payment choices. These are **design placeholders**, not active integrations.

For a real launch, the company would need to:

- Contact payment providers and confirm merchant eligibility and technical integration requirements.
- Confirm whether the chosen service supports the intended parking-reservation payment flow; eFAWATEERcom is an electronic bill-presentment and payment system, so its suitability for this exact checkout model must be confirmed with the operator/provider.
- Use provider-hosted or tokenized payment flows where available, and never store raw card details in the app database.
- Verify all payment results on the backend and handle refunds, cancellations, failed payments, and reconciliation.

The Central Bank of Jordan describes eFAWATEERcom as an electronic bill-presentment and payment system operated by Madfooatcom under the Central Bank's oversight. This does not, by itself, confirm that a parking startup can integrate directly or that a particular payment API is available.

## 10. Where AI Adds Value

AI should be introduced after the platform has collected enough accurate occupancy history. At the beginning, reliable sensors and clear reservation rules are more important than a machine-learning model.

Potential later AI capabilities include:

- **Parking-demand prediction:** Estimate how busy a facility or area may be for a given time and day.
- **Availability forecasting:** Estimate the likelihood that a space or facility will have availability when a driver arrives.
- **Parking recommendations:** Rank facilities using distance, price, predicted availability, and user preferences.
- **Operational insights:** Identify recurring peak periods and underused facilities for operators.

A first model could be a baseline statistical forecast, followed by a supervised model using historical occupancy, time, day, nearby events, and facility attributes. Model performance must be measured against a simple baseline. AI must not be used to label a space as definitely free when the underlying data is stale or uncertain.

## 11. Implementation Roadmap

### Phase 1 — Validate the problem

- Interview drivers in selected busy areas of Amman.
- Interview private parking operators, malls, and hospitals.
- Measure real parking-search time and current parking availability practices.
- Confirm what users and operators would actually pay for.

**Deliverable:** Validated problem statement, pilot location, partner requirements, and measurable success criteria.

### Phase 2 — Build a clickable product prototype

- Refine the existing three-screen design.
- Create a clickable flow for registration, map search, space details, reservation, and payment confirmation.
- Test the flow with drivers and operators.

**Deliverable:** Tested UX prototype. No live sensors or payments are required at this stage.

### Phase 3 — Develop a software MVP

- Build the Flutter mobile app and operator dashboard.
- Implement FastAPI endpoints and the PostgreSQL/PostGIS data model.
- Start with one partner facility and manually maintained or operator-updated occupancy.
- Implement reservation holds, expiry, cancellation, and basic reporting.

**Deliverable:** End-to-end pilot software for one facility, without city-wide hardware deployment.

### Phase 4 — Add sensors and real-time availability

- Install a small number of sensors in the pilot facility.
- Connect devices through MQTT and secure device credentials.
- Compare sensor readings with manual observations.
- Add monitoring, stale-data indicators, and a manual correction workflow.

**Deliverable:** Measured sensor-based occupancy for a controlled pilot.

### Phase 5 — Integrate navigation and payments

- Configure Google Maps Platform services and review cost and usage limits.
- Complete formal onboarding with the selected payment provider.
- Implement secure payment confirmation, receipts, refunds, and reconciliation.

**Deliverable:** A pilot flow that can be used with real users under partner-approved conditions.

### Phase 6 — Add analytics and expand carefully

- Accumulate reliable historical occupancy data.
- Build and evaluate demand-forecasting models.
- Expand to additional facilities only after proving service reliability and unit economics.

**Deliverable:** Evidence-based recommendations and a repeatable expansion plan.

## 12. Key Risks and Mitigations

| Risk | Why it matters | Suggested mitigation |
|---|---|---|
| Sensor installation and maintenance cost | Can make deployments expensive | Start with one controlled site; compare sensor types and total cost of ownership. |
| Incorrect occupancy status | Users may arrive at an unavailable space | Show data freshness, test sensor accuracy, and provide manual correction. |
| Connectivity or power loss | Live status may become stale | Monitor device heartbeat, define offline states, and use fallback operator updates. |
| Double booking | Two drivers may be promised the same space | Enforce reservation holds and atomic database transactions. |
| Low user adoption | Drivers may keep using familiar parking habits | Pilot in a high-demand location and measure repeat usage and time saved. |
| Payment integration delays | Providers require commercial and technical onboarding | Validate requirements early; keep payment outside the first MVP if necessary. |
| Public-space permissions | Roadside deployment may need municipal approvals | Begin with a private facility and obtain all required permissions before public installation. |
| Security and privacy | Account, location, and payment data are sensitive | Minimize collected data, use access controls, encryption, secure device identity, and clear retention policies. |

## 13. Pilot Success Metrics

The pilot should measure outcomes rather than rely on assumptions:

- Occupancy-status accuracy compared with manual ground truth.
- Average time from opening the app to selecting a suitable space.
- Change in parking-search time compared with the driver's normal process.
- Reservation completion and cancellation rates.
- No-show rate and frequency of double-booking incidents.
- Payment success and refund rates after payment integration.
- Sensor uptime and maintenance requests per space.
- Repeat usage by drivers and continued participation by parking operators.

Set numeric targets only after the baseline study and pilot site are selected.

## 14. Business and Social Value

If implemented reliably, the concept could:

- Reduce uncertainty and unnecessary driving while searching for parking.
- Improve visibility and utilization of participating parking facilities.
- Give operators better information about demand and occupancy.
- Provide aggregated, privacy-conscious utilization insights that may support transport and urban-planning decisions.

These benefits are intended outcomes; they must be demonstrated through a pilot rather than presented as achieved results.

## 15. Current Deliverables vs. Future Work

| Area | Current status | Future work |
|---|---|---|
| Business idea | Defined at concept level | Validate with drivers and parking operators |
| UI design | Static HTML/CSS screens and image mockups | Clickable, tested mobile prototype |
| Mobile application | Not implemented | Flutter Android/iOS application |
| Backend and database | Not implemented | FastAPI and PostgreSQL/PostGIS |
| Live occupancy | Not implemented | Sensors, gateway, MQTT, realtime updates |
| Reservation logic | Not implemented | Secure booking and expiry workflow |
| Payments | Payment choices shown only in mockup | Approved provider integration and reconciliation |
| Navigation | Illustrated in concept | Google Maps Platform integration |
| AI predictions | Idea only; no trained model or dataset | Demand forecasting after collecting reliable data |

## 16. References and Technical Documentation

The following official documentation supports the suggested technology choices. These are implementation references, not evidence that integrations or commercial approvals have been obtained.

- [Flutter — Build for multiple platforms](https://docs.flutter.dev/platform-integration)
- [Google Maps for Flutter — Overview](https://developers.google.com/maps/flutter-package/overview)
- [Google Maps Platform — Routes API](https://developers.google.com/maps/documentation/routes/overview)
- [Supabase — Database overview](https://supabase.com/docs/guides/database/overview)
- [Supabase — PostGIS geo queries](https://supabase.com/docs/guides/database/extensions/postgis)
- [Espressif — ESP-MQTT documentation](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/protocols/mqtt.html)
- [Central Bank of Jordan — eFAWATEERcom](https://cbj.gov.jo/EN/Pages/Electronic_Bill_Presentment_and_Payment_System_eFAWATEERcom)

---

**Project classification:** Entrepreneurship and Innovation concept / static UI prototype.  
**Proposed product name:** Smart Parking Amman.  
**Initial target market:** Amman, Jordan.
