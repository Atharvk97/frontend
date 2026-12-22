# RailConnect — Online Railway Reservation System (Frontend)

This folder contains the Angular frontend for **RailConnect**, an online railway reservation system. The frontend is a standalone Angular application. Every network request goes through the existing YARP API Gateway under `/gateway`; no backend service is called directly and no backend code lives in this folder.

The backend (PassengerService, TrainManagementService, ReservationService, PaymentService, ApiGateway and the databases) lives outside `frontend/` and is unchanged.

## Tech Stack

| Tool | Version |
| --- | --- |
| Angular (core, CLI, build) | 22.2.3 |
| Node.js | 24.x (verified with 24.22.1) |
| npm | 11.x |
| TypeScript | 6.0.x (strict mode, strict templates) |
| Vitest + jsdom | 5.x / 30.x |

The app uses standalone components (no `NgModule`), Angular Router with lazy-loaded Passenger and Admin pages, functional guards, `provideHttpClient(withInterceptors([authInterceptor]))`, Reactive Forms, Angular signals and plain HTML/CSS with CSS custom properties. No UI framework or state-management library is used.

---

## A. Final Folder Structure

`node_modules/`, `dist/` and `.angular/` are generated and omitted. Component folders normally contain the component TypeScript file, template, stylesheet and unit test together; `{a,b}` below lists files that exist in that folder.

```text
frontend/
├── README.md
├── angular.json
├── package.json
├── package-lock.json
├── proxy.conf.json
├── tsconfig.json
├── tsconfig.app.json
├── tsconfig.spec.json
├── public/
│   ├── favicon.ico
│   ├── favicon.svg
│   └── railway-hero.svg
└── src/
    ├── index.html
    ├── main.ts
    ├── styles.css
    ├── environments/
    │   └── environment.ts
    ├── testing/
    │   ├── admin-test.helper.ts
    │   └── auth-test.helper.ts
    └── app/
        ├── app.component.{ts,html,css,spec.ts}
        ├── app.config.ts
        ├── app.routes.ts
        ├── app.routes.spec.ts
        ├── core/
        │   ├── api/
        │   │   ├── payment-api.service.{ts,spec.ts}
        │   │   ├── reservation-api.service.{ts,spec.ts}
        │   │   └── train-api.service.{ts,spec.ts}
        │   ├── auth/
        │   │   ├── auth.guard.{ts,spec.ts}
        │   │   ├── auth.interceptor.{ts,spec.ts}
        │   │   ├── auth.service.{ts,spec.ts}
        │   │   ├── guest.guard.ts
        │   │   └── role.guard.{ts,spec.ts}
        │   ├── models/
        │   │   ├── api-error.model.ts
        │   │   ├── auth.models.ts
        │   │   ├── booking-flow.models.ts
        │   │   ├── journey.models.ts
        │   │   ├── payment.models.ts
        │   │   ├── reservation.models.ts
        │   │   └── train.models.ts
        │   ├── services/
        │   │   ├── booking-state.service.{ts,spec.ts}
        │   │   └── journey-state.service.{ts,spec.ts}
        │   └── utils/
        │       ├── admin-form-validators.util.spec.ts
        │       ├── admin-train.util.{ts,spec.ts}
        │       ├── currency-format.util.{ts,spec.ts}
        │       ├── date-format.util.{ts,spec.ts}
        │       ├── error-message.util.{ts,spec.ts}
        │       ├── form-validators.util.{ts,spec.ts}
        │       └── search-criteria.util.{ts,spec.ts}
        ├── shared/
        │   └── components/
        │       ├── admin-layout/
        │       │   └── admin-layout.component.ts
        │       ├── admin-sidebar/
        │       │   └── admin-sidebar.component.{ts,html,css,spec.ts}
        │       ├── booking-steps/
        │       │   └── booking-steps.component.{ts,html,css,spec.ts}
        │       ├── footer/
        │       │   └── footer.component.{ts,html,css,spec.ts}
        │       ├── journey-summary/
        │       │   └── journey-summary.component.{ts,html,css,spec.ts}
        │       ├── navbar/
        │       │   └── navbar.component.{ts,html,css,spec.ts}
        │       ├── status-badge/
        │       │   └── status-badge.component.{ts,spec.ts}
        │       └── train-search-form/
        │           └── train-search-form.component.{ts,html,css,spec.ts}
        └── features/
            ├── admin/
            │   ├── availability-check/
            │   │   └── availability-check.component.{ts,html,css,spec.ts}
            │   ├── classes/
            │   │   └── class-management.component.{ts,html,css,spec.ts}
            │   ├── dashboard/
            │   │   └── admin-dashboard.component.{ts,html,css,spec.ts}
            │   ├── fares/
            │   │   └── fare-management.component.{ts,html,css,spec.ts}
            │   ├── stations/
            │   │   └── station-management.component.{ts,html,css,spec.ts}
            │   ├── train-form/
            │   │   └── train-form.component.{ts,html,css,spec.ts}
            │   └── trains/
            │       ├── train-details.component.{ts,html,css,spec.ts}
            │       └── train-list.component.{ts,html,css,spec.ts}
            ├── auth/
            │   ├── login/
            │   │   └── login.component.{ts,html,css,spec.ts}
            │   └── register/
            │       └── register.component.{ts,html,css,spec.ts}
            ├── booking/
            │   └── booking.component.{ts,html,css,spec.ts}
            ├── booking-confirmation/
            │   └── booking-confirmation.component.{ts,html,css,spec.ts}
            ├── booking-detail/
            │   └── booking-detail.component.{ts,html,css,spec.ts}
            ├── errors/
            │   ├── forbidden/
            │   │   └── forbidden.component.{ts,html,css,spec.ts}
            │   └── not-found/
            │       └── not-found.component.{ts,html,css,spec.ts}
            ├── home/
            │   └── home.component.{ts,html,css,spec.ts}
            ├── my-bookings/
            │   └── my-bookings.component.{ts,html,css,spec.ts}
            ├── payment/
            │   └── payment.component.{ts,html,css,spec.ts}
            ├── train-results/
            │   ├── train-result-card.component.{ts,html,css,spec.ts}
            │   └── train-results.component.{ts,html,css,spec.ts}
            └── train-search/
                └── train-search.component.{ts,html,css,spec.ts}
```

All Passenger feature pages now live directly under `src/app/features/` (there is no extra `features/passenger/` folder). Related pages for one area are grouped together under `features/auth`, `features/admin`, `features/booking*`, `features/payment`, `features/my-bookings`, `features/train-*`, `features/home` and `features/errors`.

---

## B. Folder Responsibilities

| Folder | Responsibility |
| --- | --- |
| `frontend/` root | Angular CLI/TypeScript configuration, npm scripts, development proxy (`proxy.conf.json`) and this README. |
| `public/` | Static files copied as-is to the built app: favicons and the local hero illustration. |
| `src/` | Main entry point (`main.ts`), page shell (`index.html`), global theme/shared styles (`styles.css`) and the application code. |
| `src/environments/` | Environment constants. Currently one file defines `apiBaseUrl: '/gateway'`. |
| `src/testing/` | Test-only helpers for synthetic sessions, synthetic JWTs and Admin fixtures. Not included in the production app bundle. |
| `src/app/` | Root app shell, providers and route table. |
| `src/app/core/` | Framework-independent application logic: HTTP API clients, authentication/authorization, shared models, state services and utility functions. |
| `src/app/core/api/` | Thin HTTP services that build `/gateway/...` URLs from `environment.apiBaseUrl`. One service per backend area. |
| `src/app/core/auth/` | Auth state, token storage, route guards and the HTTP interceptor that adds the JWT and handles 401/403 responses. |
| `src/app/core/models/` | TypeScript interfaces and union types matching backend request/response contracts. |
| `src/app/core/services/` | Small signal-based session-state services (`JourneyStateService`, `BookingStateService`) persisted in `sessionStorage`. |
| `src/app/core/utils/` | Form validators, Admin train/fare helpers, search-criteria helpers and date/currency/error formatting. |
| `src/app/shared/components/` | Reusable presentation/layout pieces used by more than one page (navbar, footer, Admin shell/sidebar, booking steps, journey summary, status badge, search form). |
| `src/app/features/` | User-facing pages grouped by business area. Each page owns its own component, template, styles and test file. |
| `src/app/features/admin/` | Admin-only management pages: dashboard, trains, Add/Edit train, stations, classes, fares and seat availability check. |
| `src/app/features/auth/` | Login and Passenger registration pages. |

---

## C. Important File Responsibilities

### Application bootstrap and routing

| File | What it does |
| --- | --- |
| `src/main.ts` | Bootstraps `AppComponent` with `appConfig` using Angular's `bootstrapApplication`. |
| `src/app/app.config.ts` | Registers `provideBrowserGlobalErrorListeners()`, `provideRouter(routes)` and `provideHttpClient(withInterceptors([authInterceptor]))`. |
| `src/app/app.routes.ts` | Defines every route, lazy `loadComponent` imports for protected Passenger/Admin pages, titles, `guestGuard`, `authGuard` + `roleGuard`, and `data: { roles: [...] }`. |
| `src/app/app.component.ts` / `.html` / `.css` | Root shell: skip link, navbar, `<router-outlet />` inside `<main>`, footer. |
| `src/app/app.routes.spec.ts` | Route, lazy-loading, guard and redirect tests. |
| `src/styles.css` | Design tokens (colours, spacing, radius, shadows), typography, buttons, cards, forms, notices, badges, tables and shared layout classes. |
| `src/environments/environment.ts` | Exposes `environment.apiBaseUrl = '/gateway'`. All API services use this value instead of hardcoded hosts/ports. |
| `proxy.conf.json` | Development-server proxy that sends any `/gateway` request to `http://localhost:5000` without rewriting the path. |

### Core API services

| File | Exposed methods and endpoints |
| --- | --- |
| `src/app/core/api/train-api.service.ts` | `getTrains()` → `GET /gateway/train`; `getTrain(id)` → `GET /gateway/train/:id`; `searchTrains(from,to,date)` → `GET /gateway/train/search?from=&to=&date=`; `addTrain()` → `POST /gateway/train`; `updateTrain()` → `PUT /gateway/train/:id`; `deleteTrain()` → `DELETE /gateway/train/:id`; `addStation()` → `POST /gateway/train/:id/stations`; `updateStation()` → `PUT /gateway/train/:id/stations/:stationId`; `addClass()` → `POST /gateway/train/:id/classes`; `addFare()` → `POST /gateway/fare`; `updateFare()` → `PUT /gateway/fare/:id`; `getFareQuote()` → `POST /gateway/fare/quote`; `checkSeatAvailability()` → `POST /gateway/seats/check`. |
| `src/app/core/api/reservation-api.service.ts` | `bookTicket(request)` → `POST /gateway/reservation/book`; `getMyBookings()` → `GET /gateway/reservation/mine`; `getTicketByPnr(pnr)` → `GET /gateway/reservation/:pnr` (PNR URL-encoded); `cancelTicket(request)` → `POST /gateway/reservation/cancel`. |
| `src/app/core/api/payment-api.service.ts` | `confirmPayment(request)` → `POST /gateway/payment/confirm`; `getPayment(paymentId)` → `GET /gateway/payment/:id`. |

These services intentionally expose only the supported backend operations. There are no methods for unsupported endpoints such as seat reduce/restore, payment initiate/refund, reservation payment-update, fare listing or class/station/fare deletion.

### Authentication and authorization

| File | What it does |
| --- | --- |
| `src/app/core/auth/auth.service.ts` | Calls `POST /gateway/passenger/register` and `POST /gateway/passenger/login`. Decodes the JWT payload (UI state only), validates the `exp` expiry, exposes signals `currentUser`, `isAuthenticated`, `role`, stores the token in `sessionStorage` key `railconnect.auth.token`, restores sessions on startup, and clears auth/journey/booking state on logout or invalid/expired tokens. |
| `src/app/core/auth/auth.guard.ts` | `authGuard` allows only a valid, non-expired session; otherwise redirects to `/login` with a safe internal `returnUrl`. Also exports `sanitizeReturnUrl()` and `isReturnUrlAllowedForRole()`. |
| `src/app/core/auth/role.guard.ts` | `roleGuard` checks `route.data['roles']`. No session → `/login` with `returnUrl`; signed-in user with the wrong role → `/forbidden`; otherwise allows navigation. |
| `src/app/core/auth/guest.guard.ts` | Keeps signed-in users away from `/login` and `/register`, honours a safe role-permitted `returnUrl`, otherwise sends Admin to `/admin/dashboard` and Passenger to `/`. |
| `src/app/core/auth/auth.interceptor.ts` | For `/gateway` requests (except login/register), attaches `Authorization: Bearer <token>`. On gateway `401` (except auth endpoints) it logs out and redirects to `/login`; on `403` it redirects to `/forbidden`. |

### Models and shared state

| File | What it contains |
| --- | --- |
| `src/app/core/models/auth.models.ts` | `UserRole`, `SignUpRequest`, `SignUpResponse`, `SignInRequest`, `SignInResponse`, `JwtPayload`, `AuthenticatedUser`. |
| `src/app/core/models/api-error.model.ts` | `MessageResponse`, `EntityCreatedResponse<TIdKey>`. |
| `src/app/core/models/train.models.ts` | Train/station/class/fare DTOs, search results, fare quote, seat availability, and Admin request types (`TrainRequest`, `StationRequest`, `ClassRequest`, `FareRequest`, quote/seat request types). |
| `src/app/core/models/journey.models.ts` | `SelectedJourney` and related types for the selected train/class/route/date and its fare/availability results. |
| `src/app/core/models/booking-flow.models.ts` | `PendingBookingState` — small booking continuation record stored after reservation creation. |
| `src/app/core/models/reservation.models.ts` | `BookingStatus`, `PassengerRequest`, `PassengerDto`, `TicketDto`, booking requests/results (`BookRequest`, `BookResult`, `MyBookingsResponse`, `CancelRequest`, `CancelResult`). |
| `src/app/core/models/payment.models.ts` | `PaymentStatus`, `PaymentDto`, `ConfirmRequest`, `ConfirmResult`. |
| `src/app/core/services/journey-state.service.ts` | Stores the selected journey/search criteria/quote/availability in `sessionStorage` key `railconnect.journey.state`, handles role/account changes and clears stale/invalid data. |
| `src/app/core/services/booking-state.service.ts` | Stores only the minimum booking continuation fields (`pnr`, `paymentId`, `amount`, `bookingStatus`, `paymentStatus`, owner user id) in `sessionStorage` key `railconnect.booking.state`; clears on logout/session expiry/account change. |
| `src/app/core/utils/form-validators.util.ts` | Reusable Reactive Forms validators (required/trimmed length, positive numbers, date/time, class/run-day etc.). |
| `src/app/core/utils/admin-train.util.ts` | Admin helpers: run-day labels/serialization, supported class codes/descriptions, fare maximums, ID parsing and date/time input conversion. |
| `src/app/core/utils/search-criteria.util.ts` | Validates/normalizes search `from`, `to` and `date` values and builds search result query parameters. |
| `src/app/core/utils/date-format.util.ts`, `currency-format.util.ts`, `error-message.util.ts` | Display formatting (`en-IN` INR, readable dates/times) and safe extraction of backend/user-friendly error text. |

### Feature components

| File | Responsibility |
| --- | --- |
| `features/home/home.component.ts` | Homepage hero, local illustration, reusable search form and three feature cards. |
| `features/train-search/train-search.component.ts` | Dedicated `/search` page wrapping the shared search form. |
| `features/train-results/train-results.component.ts` | `/trains` results page: reads query params, calls `searchTrains`, handles loading/error/empty states, stale responses, selection state and Continue to Booking. |
| `features/train-results/train-result-card.component.ts` | One result card: train summary, class selection, fare quote, seat check and selection events. |
| `features/auth/login/login.component.ts` | `/login` form; calls `AuthService.login`, redirects by role and safe `returnUrl`, shows credential/network errors. |
| `features/auth/register/register.component.ts` | `/register` Passenger account form; calls `AuthService.register` and redirects to login with prefilled email/notice. |
| `features/booking/booking.component.ts` | `/booking`: validates stored journey, collects traveller names/ages (1–6), revalidates fare and availability before `bookTicket`, handles fare-change confirmation and uncertain outcomes. |
| `features/payment/payment.component.ts` | `/payment`: loads reservation/payment/train, shows simulated success/failure controls, calls `confirmPayment` only on submit, supports manual status refresh and handles uncertain states. |
| `features/booking-confirmation/booking-confirmation.component.ts` | `/booking-confirmation`: verifies ownership via `/mine`, loads ticket and train, displays confirmed/pending/failed/cancelled outcomes, ticket details and print action. |
| `features/my-bookings/my-bookings.component.ts` | `/my-bookings`: loads `/mine`, resolves train labels, filters statuses client-side and links to details/resume payment when session data matches. |
| `features/booking-detail/booking-detail.component.ts` | `/booking-details/:pnr`: validates and ownership-checks PNR, shows ticket/payment, handles cancellation confirmation, refresh and refund display. |
| `features/admin/dashboard/admin-dashboard.component.ts` | `/admin/dashboard`: loads `GET /gateway/train`, shows real train count, quick actions and train overview. |
| `features/admin/trains/train-list.component.ts` | `/admin/trains`: train table, client-side search, refresh, actions and inline delete confirmation. |
| `features/admin/trains/train-details.component.ts` | `/admin/trains/:id`: train overview, station order and configured classes with links. |
| `features/admin/train-form/train-form.component.ts` | `/admin/trains/add` and `/admin/trains/edit/:id`: shared Add/Edit train Reactive Form. |
| `features/admin/stations/station-management.component.ts` | `/admin/stations`: select a train (`?trainId=`), list stations and add/edit stations. |
| `features/admin/classes/class-management.component.ts` | `/admin/classes`: select a train (`?trainId=`), list configured classes and add a class. |
| `features/admin/fares/fare-management.component.ts` | `/admin/fares`: Add Fare form and Update Fare form using a known Fare ID. |
| `features/admin/availability-check/availability-check.component.ts` | `/admin/availability-check`: explicit read-only seat availability check with capacity meter. |
| `features/errors/forbidden/forbidden.component.ts`, `features/errors/not-found/not-found.component.ts` | `/forbidden` access-denied page and wildcard 404 page. |
| `shared/components/navbar/navbar.component.ts`, `footer/footer.component.ts` | Role-aware navigation and footer links/account/logout. |
| `shared/components/train-search-form/train-search-form.component.ts` | Reusable Reactive Forms search form (home, `/search` and results modify panel). |
| `shared/components/admin-layout/admin-layout.component.ts`, `admin-sidebar/admin-sidebar.component.ts` | Shared Admin shell and sidebar navigation with active highlighting and Logout. |
| `shared/components/booking-steps/booking-steps.component.ts` | Three-step booking progress indicator. |
| `shared/components/journey-summary/journey-summary.component.ts` | Reusable journey/fare/availability summary sidebar. |
| `shared/components/status-badge/status-badge.component.ts` | Shared booking/payment status label styling. |

---

## D. How Files Connect (Actual Request Flows)

All browser requests use relative `/gateway/...` URLs. In development, `proxy.conf.json` forwards them to `http://localhost:5000`, where **ApiGateway (YARP)** routes each path to the owning backend service. The frontend never calls a service port directly.

### 1. Passenger registration and login

```text
Login/Register component
  → AuthService.login() / register()
  → POST /gateway/passenger/login or /register
  → YARP ApiGateway
  → PassengerService
  → backend returns { token, ... }
  → AuthService decodes JWT payload for UI state and stores token in sessionStorage
    (key: railconnect.auth.token)
  → AuthService updates currentUser/isAuthenticated/role signals
  → LoginComponent navigates to Admin dashboard or safe returnUrl/home
  → Later protected navigation is checked by authGuard + roleGuard
  → authInterceptor adds "Authorization: Bearer <token>" to every /gateway request
```

If the backend returns `401` on a non-auth gateway request, `authInterceptor` calls `AuthService.logout()` and redirects to `/login` with `returnUrl`. A `403` redirects to `/forbidden`.

### 2. Public/Passenger train search and selection

```text
Home / TrainSearchForm / TrainSearchComponent / TrainResultsComponent
  → validate from, to, date (search-criteria.util.ts / form-validators.util.ts)
  → TrainApiService.searchTrains(from, to, date)
  → GET /gateway/train/search?from=&to=&date=
  → YARP ApiGateway → TrainManagementService
  → backend returns matching trains with available seat counts
  → TrainResultsComponent renders TrainResultCardComponent
  → user selects class
  → TrainApiService.checkSeatAvailability() → POST /gateway/seats/check
  → YARP ApiGateway → TrainManagementService
  → TrainApiService.getFareQuote() → POST /gateway/fare/quote
  → YARP ApiGateway → TrainManagementService (fare calculation)
  → selected journey is saved by JourneyStateService in sessionStorage
  → Continue to Booking navigates to /booking (no reservation is created here)
```

### 3. Booking creation

```text
BookingComponent (/booking, protected by authGuard + roleGuard = Passenger)
  → reads JourneyStateService
  → validates traveller name and age fields
  → re-checks fare with TrainApiService.getFareQuote()
  → re-checks seats with TrainApiService.checkSeatAvailability()
  → if fare changed, asks for confirmation; if seats insufficient, blocks booking
  → ReservationApiService.bookTicket(request)
  → POST /gateway/reservation/book
  → YARP ApiGateway → ReservationService
  → ReservationService validates, allocates seats, creates payment and returns
    PNR, amount, status, paymentId and passenger seat labels
  → BookingStateService stores continuation data in sessionStorage
  → JourneyStateService clears the journey
  → navigate to /payment for PendingPayment (or /booking-confirmation if Confirmed)
```

### 4. Simulated payment and confirmation

```text
PaymentComponent (/payment)
  → BookingStateService provides PNR/paymentId
  → ReservationApiService.getMyBookings() → GET /gateway/reservation/mine
  → PaymentApiService.getPayment(id) → GET /gateway/payment/:id
  → TrainApiService.getTrain(id) → GET /gateway/train/:id (for display context)
  → user chooses simulated success/failure and optionally enters a reference
  → PaymentApiService.confirmPayment({ paymentId, isSuccess, transactionRef? })
  → POST /gateway/payment/confirm
  → YARP ApiGateway → PaymentService
  → backend updates payment/reservation state
  → if response says Success + Confirmed: navigate to /booking-confirmation
  → otherwise show actual status or uncertain/pending state + manual Refresh status
```

### 5. Ticket confirmation, My Bookings and cancellation

```text
BookingConfirmationComponent (/booking-confirmation)
  → ReservationApiService.getMyBookings() (/mine) verifies ownership
  → ReservationApiService.getTicketByPnr(pnr) → GET /gateway/reservation/:pnr
  → TrainApiService.getTrain(trainId) for train label

MyBookingsComponent (/my-bookings)
  → ReservationApiService.getMyBookings() → GET /gateway/reservation/mine
  → TrainApiService.getTrain(id) for train labels (cached)

BookingDetailComponent (/booking-details/:pnr)
  → validates PNR format
  → ReservationApiService.getMyBookings() (/mine) confirms ownership
  → ReservationApiService.getTicketByPnr(pnr) loads ticket
  → PaymentApiService.getPayment(id) when matching session payment data exists
  → TrainApiService.getTrain(trainId) for train label
  → Cancel booking → ReservationApiService.cancelTicket({ pnr })
    → POST /gateway/reservation/cancel → ReservationService
  → refreshes /mine and payment to show backend cancellation/refund status
```

Cancellation, seat release and refunds are handled by the backend; the frontend only sends the cancel request and refreshes state.

### 6. Admin management

```text
Admin login → roleGuard(data.roles = ['Admin'])
  → Admin pages load real data through TrainApiService:
    - Dashboard/list: GET /gateway/train
    - Details: GET /gateway/train/:id
    - Add/Update/Delete train: POST /train, PUT /train/:id, DELETE /train/:id
    - Add/Update station: POST /train/:id/stations, PUT /train/:id/stations/:stationId
    - Add class: POST /train/:id/classes
    - Add/Update fare: POST /fare, PUT /fare/:id
    - Availability check: POST /seats/check (explicit button only)
  → YARP ApiGateway → TrainManagementService
  → backend validates, stores in SQL Server and returns the real response
  → Angular displays returned IDs/messages and reloads the affected list/details
```

Admin delete-train confirmation, station rules, class code rules, fare rules and availability checks are validated on the client for fast feedback, but the backend remains authoritative.

---

## E. Where to Make Common Changes

| I want to change... | Edit these files |
| --- | --- |
| Homepage content, hero, feature cards | `src/app/features/home/home.component.html`, `.css`, `.ts` (and `home.component.spec.ts` for tests). |
| Login/registration form or messages | `src/app/features/auth/login/*`, `src/app/features/auth/register/*`; auth request/response types in `src/app/core/models/auth.models.ts`; API calls/session logic in `src/app/core/auth/auth.service.ts`. |
| Train search form or search validation | `src/app/shared/components/train-search-form/*`, `src/app/core/utils/search-criteria.util.ts`, `src/app/core/utils/form-validators.util.ts`. |
| Search results / train card layout or fare/seat UI | `src/app/features/train-results/*`; shared display formatting in `src/app/core/utils/currency-format.util.ts` and `date-format.util.ts`. |
| Booking form, passenger fields or fare-change/seat-block messages | `src/app/features/booking/*`; validators in `src/app/core/utils/form-validators.util.ts`; request/response types in `src/app/core/models/reservation.models.ts`. |
| Payment page, simulated outcomes or status handling | `src/app/features/payment/*`; payment models in `src/app/core/models/payment.models.ts`; endpoint methods in `src/app/core/api/payment-api.service.ts`. |
| Confirmation, My Bookings or booking details/cancellation | `src/app/features/booking-confirmation/*`, `src/app/features/my-bookings/*`, `src/app/features/booking-detail/*`; status labels in `src/app/shared/components/status-badge/status-badge.component.ts`. |
| Admin dashboard or Admin sidebar links | `src/app/features/admin/dashboard/*`, `src/app/shared/components/admin-sidebar/*`, `src/app/shared/components/admin-layout/admin-layout.component.ts`. |
| Admin trains/stations/classes/fares/availability pages | Matching folder under `src/app/features/admin/`; shared Admin helpers in `src/app/core/utils/admin-train.util.ts` and `form-validators.util.ts`; Admin DTOs/requests in `src/app/core/models/train.models.ts`. |
| API base URL or add a supported endpoint call | Base URL: `src/environments/environment.ts`. Endpoint methods: matching file in `src/app/core/api/`. Keep request/response types in `src/app/core/models/`. |
| Validation rules | Booking/search forms: `src/app/core/utils/form-validators.util.ts`; Admin forms and schedule/fare rules: `src/app/core/utils/form-validators.util.ts` and `admin-train.util.ts`; component-specific messages live in the matching component template/TS. |
| Authentication behavior, token storage or redirects | `src/app/core/auth/auth.service.ts`, `auth.guard.ts`, `role.guard.ts`, `guest.guard.ts`, `auth.interceptor.ts`. |
| Routes, page titles or role requirements | `src/app/app.routes.ts` (update `src/app/app.routes.spec.ts` too). |
| Navbar/footer or responsive shared styles | `src/app/shared/components/navbar/*`, `footer/*`; colours/typography/shared classes in `src/styles.css`. |
| Folder placement of a page | Put new feature components under the matching `src/app/features/<area>/` folder and keep `.ts`, `.html`, `.css`, `.spec.ts` together; lazy-load it in `app.routes.ts`. |

---

## F. How to Run

Run frontend commands from `frontend/`; run backend commands from the repository root (`C:\CapGemini\RailwayReservationSystem`).

### Prerequisites

- Node.js 24.x and npm 11.x
- .NET SDK/runtime matching the existing backend projects
- Local SQL Server instance and backend configuration already present for this repository

### 1. Start the existing backend (separate terminals from repository root)

```powershell
dotnet run --project PassengerService
dotnet run --project TrainManagementService
dotnet run --project ReservationService
dotnet run --project PaymentService
dotnet run --project ApiGateway
```

The API Gateway must listen on `http://localhost:5000` because `proxy.conf.json` forwards `/gateway` there. The services must use the existing repository configuration/ports; no backend file or database schema change is required for the frontend.

### 2. Install frontend dependencies (once per checkout)

```bash
cd frontend
npm install
```

### 3. Start the frontend development server

```bash
npm start
```

Open `http://localhost:4200/`. The dev server uses `proxy.conf.json`, so browser calls to `http://localhost:4200/gateway/...` are forwarded to the API Gateway at `http://localhost:5000`.

### 4. Production build

```bash
npm run build
```

Output is written to `dist/railway-reservation-ui`. Build budgets in `angular.json` are: initial bundle 500 kB warning / 1 MB error; component styles 4 kB warning / 8 kB error.

### 5. Run all unit tests

```bash
npm test -- --watch=false --progress=false
```

Tests use Angular's `@angular/build:unit-test` builder with Vitest and jsdom. Test-only helpers in `src/testing/` and all `*.spec.ts` files are excluded from the production bundle.

---

## Routes Overview

| Route | Component | Access |
| --- | --- | --- |
| `/` | `HomeComponent` | Public |
| `/search` | `TrainSearchComponent` | Public |
| `/trains` | `TrainResultsComponent` | Public (booking actions require Passenger login) |
| `/login` | `LoginComponent` | Guests only (`guestGuard`) |
| `/register` | `RegisterComponent` | Guests only (`guestGuard`) |
| `/booking` | `BookingComponent` (lazy) | `authGuard` + `roleGuard`, `Passenger` |
| `/payment` | `PaymentComponent` (lazy) | `authGuard` + `roleGuard`, `Passenger` |
| `/booking-confirmation` | `BookingConfirmationComponent` (lazy) | `authGuard` + `roleGuard`, `Passenger` |
| `/my-bookings` | `MyBookingsComponent` (lazy) | `authGuard` + `roleGuard`, `Passenger` |
| `/booking-details/:pnr` | `BookingDetailComponent` (lazy) | `authGuard` + `roleGuard`, `Passenger` |
| `/admin/dashboard` | `AdminDashboardComponent` (lazy) | `authGuard` + `roleGuard`, `Admin` |
| `/admin/trains` | `TrainListComponent` (lazy) | `authGuard` + `roleGuard`, `Admin` |
| `/admin/trains/add` | `TrainFormComponent` (lazy) | `authGuard` + `roleGuard`, `Admin` |
| `/admin/trains/edit/:id` | `TrainFormComponent` (lazy) | `authGuard` + `roleGuard`, `Admin` |
| `/admin/trains/:id` | `TrainDetailsComponent` (lazy) | `authGuard` + `roleGuard`, `Admin` |
| `/admin/stations` | `StationManagementComponent` (lazy) | `authGuard` + `roleGuard`, `Admin`; optional `?trainId=` |
| `/admin/classes` | `ClassManagementComponent` (lazy) | `authGuard` + `roleGuard`, `Admin`; optional `?trainId=` |
| `/admin/fares` | `FareManagementComponent` (lazy) | `authGuard` + `roleGuard`, `Admin`; optional `?trainId=` |
| `/admin/availability-check` | `AvailabilityCheckComponent` (lazy) | `authGuard` + `roleGuard`, `Admin` |
| `/forbidden` | `ForbiddenComponent` | Public |
| `**` | `NotFoundComponent` | Public (404) |

Anonymous access to a protected route redirects to `/login?returnUrl=...`. A signed-in user with the wrong role is redirected to `/forbidden`. Admin users cannot open Passenger booking routes and Passenger users cannot open Admin routes.

---

## API Endpoints Used

All paths below are relative to `environment.apiBaseUrl` (`/gateway`).

| Action | Caller | Endpoint | Auth |
| --- | --- | --- | --- |
| Register | `AuthService.register` | `POST /gateway/passenger/register` | Public |
| Login | `AuthService.login` | `POST /gateway/passenger/login` | Public |
| Search trains | `TrainApiService.searchTrains` | `GET /gateway/train/search?from=&to=&date=` | Public |
| Train details | `TrainApiService.getTrain` | `GET /gateway/train/:id` | Public |
| Fare quote | `TrainApiService.getFareQuote` | `POST /gateway/fare/quote` | Passenger |
| Seat availability check | `TrainApiService.checkSeatAvailability` | `POST /gateway/seats/check` | Public |
| Book ticket | `ReservationApiService.bookTicket` | `POST /gateway/reservation/book` | Passenger |
| My bookings | `ReservationApiService.getMyBookings` | `GET /gateway/reservation/mine` | Passenger |
| Ticket by PNR | `ReservationApiService.getTicketByPnr` | `GET /gateway/reservation/:pnr` | Public endpoint; frontend checks ownership through `/mine` first |
| Cancel ticket | `ReservationApiService.cancelTicket` | `POST /gateway/reservation/cancel` | Passenger + ownership |
| Confirm payment | `PaymentApiService.confirmPayment` | `POST /gateway/payment/confirm` | Passenger + ownership |
| Payment lookup | `PaymentApiService.getPayment` | `GET /gateway/payment/:id` | Authenticated + backend ownership check |
| List trains (Admin) | `TrainApiService.getTrains` | `GET /gateway/train` | Admin |
| Create train | `TrainApiService.addTrain` | `POST /gateway/train` | Admin |
| Update train | `TrainApiService.updateTrain` | `PUT /gateway/train/:id` | Admin |
| Delete train | `TrainApiService.deleteTrain` | `DELETE /gateway/train/:id` | Admin |
| Add station | `TrainApiService.addStation` | `POST /gateway/train/:id/stations` | Admin |
| Update station | `TrainApiService.updateStation` | `PUT /gateway/train/:id/stations/:stationId` | Admin |
| Add class | `TrainApiService.addClass` | `POST /gateway/train/:id/classes` | Admin |
| Add fare | `TrainApiService.addFare` | `POST /gateway/fare` | Admin |
| Update fare | `TrainApiService.updateFare` | `PUT /gateway/fare/:id` | Admin |

Never called by the frontend: `/internal/*`, `/gateway/seats/reduce`, `/gateway/seats/restore`, `/gateway/payment/initiate`, `/gateway/payment/refund`, `/gateway/reservation/payment-update`. No API methods exist for those paths.

---

## UI Messages and Technical Content

User-facing screens use short, natural instructions and show only information a Passenger or Admin needs to complete an action. Internal implementation details (endpoint names, database tables, timezone/serialization notes, backend limitations wording) belong in this README rather than in the UI.

Functional messages and warnings remain visible in the UI: required-field and validation errors, seat/fare information, booking and payment warnings, simulated-payment explanation, cancellation confirmations, refund status and unsupported-operation restrictions.

---

## Testing and Verification

- Current suite: **46 test files / 470 unit tests pass** with Vitest + jsdom (`HttpTestingController`, `RouterTestingHarness`).
- Coverage includes authentication/guards/interceptor/return URLs, route protection and lazy-loading, search validation/results, fare and seat checks, booking revalidation, payment outcomes/uncertainty, confirmation, My Bookings, booking details/cancellation, all Admin pages, API service endpoint whitelists and formatting/validation utilities.
- Tests use synthetic tokens and mocked HTTP responses only inside `src/testing/` and `*.spec.ts`; the application contains no mock trains, fares, availability, PNRs or payments.
- Production build is verified with `npm run build` after Phase 6 changes.

---

## Known Limitations and Backend Constraints

- `GET /gateway/reservation/:pnr` is public in the backend and does not enforce ownership. The frontend requires the PNR to appear in the signed-in Passenger's `/mine` response before requesting ticket details, but the backend API itself remains public.
- `GET /gateway/train` returns trains with empty `stations` and `classes` arrays. The Admin dashboard and train list show only returned fields; train details, stations and classes load from `GET /gateway/train/:id`, and Passenger search uses `/gateway/train/search`.
- There is no backend endpoint to list or look up fares. Admin Fare Management can only add a fare (returning its generated ID) or update a fare using a known Fare ID; existing database fares cannot be listed or prefilled.
- There are no backend endpoints for station deletion/reordering, class update/delete, fare deletion, Admin booking/payment listing, revenue analytics, occupancy statistics or passenger management. The UI does not offer or fake these actions.
- Station schedule rules (first stop must be 1 and match the train source, unique stop numbers, non-negative strictly increasing distance, name length and time format) are enforced by the backend. The frontend mirrors them for fast validation, but the backend remains authoritative.
- Deleting a train requires ReservationService availability to check for existing bookings; trains with bookings cannot be deleted and the UI keeps them in the list.
- `POST /gateway/seats/check` may initialize an availability inventory row for a train/class/date, so the Admin availability page sends it only when the Admin presses **Check Availability** (no polling or automatic checks).
- The backend has no payment lookup by PNR/bookingId and no payment retry for an existing failed payment. If session booking state is lost, the frontend cannot guess the payment ID and explains that payment details are unavailable; failed bookings require a new booking to try again.
- Cancellation, seat restoration and refunds are orchestrated by the backend; the frontend sends only the cancel request and refreshes state.
- `sessionStorage` is per browser tab; a new tab requires searching/selecting and logging in again. Logout is client-side only because the backend exposes no token-revocation endpoint.
- No real payment gateway, card/UPI/bank collection, SMTP email delivery (local backend SMTP placeholder refuses connections), PDF/QR ticket download, forgot-password, social login, refresh token, rescheduling, waitlist/RAC or public PNR lookup is implemented.
- `/gateway/...` requests work only while the API Gateway and required backend services are running.

---

## Scope Note (Phase 6)

- Phase 6 work was limited to `frontend/`: restructuring Passenger feature folders, simplifying frontend code/styles, cleaning technical wording from user-facing pages, updating tests and rewriting this README.
- Backend services, databases, API contracts, gateway configuration and backend tests were not modified. Visual design, theme, colours, fonts, layout, component sizes, spacing and responsive behaviour were preserved.
- Moving backend projects into a separate top-level `backend/` folder was **not** performed; it is deferred to Phase 6.5 and requires explicit approval.
