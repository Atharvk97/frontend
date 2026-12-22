# Railway Reservation System — Angular and Full-Stack Evaluation Preparation Guide

> This guide is written from the actual source code in this repository.
> Every file path and class name below exists in the project.
> Where a concept is not used in this project, it is clearly marked as **not used / concept only**.
>
> Project root: `C:\CapGemini\RailwayReservationSystem`
> Frontend root: `frontend/`
> Backend projects: `ApiGateway/`, `PassengerService/`, `TrainManagementService/`, `ReservationService/`, `PaymentService/`
> Backend tests: `Railway.Tests/`

---

## Quick Project Map

```text
RailwayReservationSystem/
├── ApiGateway/                  YARP gateway, port 5000
├── PassengerService/            Register / login / JWT, port 5001
├── TrainManagementService/      Trains, stations, classes, fares, seats, port 5002
├── ReservationService/          Booking, PNR, cancellation, port 5003
├── PaymentService/              Payment initiate / confirm / refund, port 5004
├── Railway.Tests/               Backend integration/unit tests
├── frontend/                    Angular 22 standalone application, port 4200
├── OnlineRailwayReservationSystem.sln
├── README.md
├── DEMO_GUIDE.md
└── IMPLEMENTATION_PROGRESS.md
```

---

# PART 1 — Project Introduction

## 1.1 What the system does

**RailConnect** is an online railway reservation system.

It allows a **Passenger** to:

1. Search trains between two stations on a date.
2. View train classes and seat availability.
3. Check fare for a route and class.
4. Enter passenger details.
5. Create a booking.
6. Complete a **simulated** payment.
7. View the ticket and booking history.
8. Cancel a booking and receive a simulated refund.

It allows an **Admin** to:

1. View a dashboard.
2. Add, edit and delete trains.
3. Add and edit stations for a train.
4. Add classes for a train.
5. Add and update fares.
6. Check seat availability.

### Problem solved

A railway reservation system must handle several different responsibilities:

- User accounts and login.
- Train schedules, routes and fares.
- Booking and seat reservation.
- Payment and refund.

This project separates those responsibilities into four backend microservices, with an API Gateway in front and an Angular single-page application (SPA) as the client.

## 1.2 Technology stack

| Layer | Technology | Where it is used |
|---|---|---|
| Frontend framework | Angular 22.2.3, standalone components | `frontend/package.json` |
| Frontend language | TypeScript ~6.0.2 | `frontend/package.json` |
| Reactive state | Angular Signals | `AuthService`, booking/payment pages, admin pages |
| Async streams | RxJS ~7.8.0 (`Observable`, `Subject`, operators) | `HttpClient` calls, component subscriptions |
| Forms | Angular Reactive Forms only | Login, Register, Search, Booking, Admin forms |
| HTTP client | `HttpClient` with functional interceptor | `core/api/*`, `core/auth/auth.interceptor.ts` |
| Styling | Plain CSS + global design tokens | `frontend/src/styles.css` and component CSS |
| Unit tests | Vitest + jsdom | `frontend/package.json`, `npm test` |
| Backend framework | ASP.NET Core Web API (.NET 10) | All backend `*.csproj` projects |
| API Gateway | YARP (`Yarp.ReverseProxy`) | `ApiGateway/Program.cs`, `ApiGateway/appsettings.json` |
| Database | SQL Server / LocalDB | Connection strings in each service `appsettings.json` |
| ORM | Entity Framework Core + migrations | `Data/*DbContext.cs`, `Migrations/` |
| Authentication | JWT Bearer tokens | Every service `Program.cs`, `SecurityHelper.cs` |
| Password storage | PBKDF2 + random salt | `PassengerService/Helpers/SecurityHelper.cs` |
| Backend tests | xUnit / `WebApplicationFactory` | `Railway.Tests/` |
| Version control | Not a git repository in this workspace | No `.git`/CI configuration found |

## 1.3 Why Angular?

Angular is a complete frontend framework. It provides:

- Components with HTML templates.
- Dependency injection.
- Routing and route guards.
- Reactive Forms with validation.
- `HttpClient` with interceptors.
- Signals and RxJS for reactive state.

This project needs many forms (login, register, search, booking, admin CRUD), protected routes, and shared state across pages. Angular provides all of these in one framework.

## 1.4 Why ASP.NET Core Web API?

ASP.NET Core Web API is used to build the REST endpoints that the Angular app calls.

- C# classes become controllers, services, repositories and DTOs.
- Built-in dependency injection is used in `Program.cs`.
- EF Core maps C# models to SQL Server tables.
- JWT Bearer authentication is built in.
- YARP provides API Gateway support.

## 1.5 Why microservices?

A monolith keeps everything in one project. A microservice architecture gives each business area its own service, database and port:

| Service | Port | Responsibility | Database |
|---|---|---|---|
| `PassengerService` | 5001 | User registration, login, JWT creation, admin seeding | `PassengerDB` |
| `TrainManagementService` | 5002 | Trains, stations, train classes, fares, seat inventory | `TrainDB` |
| `ReservationService` | 5003 | Booking, PNR generation, seat assignment, cancellation | `ReservationDB` |
| `PaymentService` | 5004 | Payment initiation, confirmation, refund, ownership checks | `PaymentDB` |
| `ApiGateway` | 5000 | Single public entry point and URL rewrite | No database |

### Benefits in this project

- Each service has its own database. Passenger data is not stored in the booking database.
- Train deletion checks ReservationService before deleting.
- Booking calls TrainManagementService for fare/seat operations and PaymentService to start payment.
- Payment calls ReservationService to update booking status.
- Each service can be deployed and tested separately.

### Cost / tradeoff

Microservices add complexity:

- One user action may call several services.
- Network failures must be handled. Example: if seats are reduced and then saving the booking fails, `TicketService` tries to restore seats.
- Data consistency is handled by statuses and compensating actions, not one database transaction.

## 1.6 Actual architecture diagram

```text
+-----------------------------------------------+
| Browser (http://localhost:4200)               |
|                                               |
| Angular 22 standalone app                     |
| Component -> Service -> HttpClient            |
+---------------------+-------------------------+
                      |
                      | request to relative URL /gateway/...
                      | Dev proxy: frontend/proxy.conf.json
                      v
+-----------------------------------------------+
| Angular dev server proxy -> http://localhost:5000
| (Angular CLI serve with proxyConfig)          |
+---------------------+-------------------------+
                      |
                      v
+-----------------------------------------------+
| ApiGateway (YARP) - http://localhost:5000     |
| /gateway/passenger  -> /api/account           |
| /gateway/train      -> /api/trains            |
| /gateway/fare       -> /api/fares             |
| /gateway/seats      -> /api/seats             |
| /gateway/reservation-> /api/tickets           |
| /gateway/payment    -> /api/payments          |
+----+--------------+--------------+------------+
     |              |              |
     v              v              v
+----------+  +-----------------+  +-----------------+
|Passenger |  |TrainManagement  |  |Reservation      |
|Service   |  |Service          |  |Service          |
|:5001     |  |:5002            |  |:5003            |
+----+-----+  +--------+--------+  +--------+--------+
     |                 |                    |
     | EF Core         | EF Core            | EF Core
     v                 v                    v
 PassengerDB        TrainDB           ReservationDB
                                           ^
                                           | service-to-service HTTP
                        +------------------+-----------------+
                        |                                    |
                        v                                    v
                  +-----------------+                +-----------------+
                  | TrainManagement |                | PaymentService  |
                  | Service :5002   |                | :5004           |
                  +-----------------+                +--------+--------+
                                                            | EF Core
                                                            v
                                                        PaymentDB
```

> There is **no separate CORS configuration found** in the service `Program.cs` files.
> In development, the browser calls the Angular dev server (`/gateway`), and the proxy forwards to `localhost:5000`. This avoids a browser cross-origin request during development.

## 1.7 Complete request / response flow

Example: passenger searches trains.

1. **Angular component** `TrainResultsComponent` calls `TrainApiService.searchTrains(...)`.
2. **Angular service** builds `HttpParams` and calls `HttpClient.get('/gateway/train/search?...')`.
3. **HttpClient** prepares the request. The functional interceptor `authInterceptor` attaches a Bearer token only if one exists.
4. **Browser** sends the request to `http://localhost:4200/gateway/train/search?...`.
5. **Dev proxy** forwards `/gateway` to `http://localhost:5000`.
6. **YARP gateway** matches route `train` in `ApiGateway/appsettings.json`. It rewrites `/gateway/train/...` to `/api/trains/...` and forwards to cluster `train` at `http://localhost:5002/`.
7. **Microservice controller** `TrainsController.Search` receives `from`, `to`, `date`.
8. **Service layer** `TrainService.Search` validates input and applies business rules (stations exist, source stop comes before destination stop, train runs on that date).
9. **Repository** `TrainRepo` runs EF Core queries.
10. **DbContext** `TrainDbContext` translates queries to SQL Server.
11. **SQL Server** returns rows.
12. **Response** travels back: EF Core -> repository -> service -> controller -> JSON -> YARP -> browser -> Angular `HttpClient` Observable -> component `subscribe` updates signals/UI.

## 1.8 Actual gateway routes

From `ApiGateway/appsettings.json`:

| Gateway public path | Rewritten to | Cluster | Destination |
|---|---|---|---|
| `/gateway/passenger/{**catch-all}` | `/api/account/{**catch-all}` | `passenger` | `http://localhost:5001/` |
| `/gateway/train/{**catch-all}` | `/api/trains/{**catch-all}` | `train` | `http://localhost:5002/` |
| `/gateway/fare/{**catch-all}` | `/api/fares/{**catch-all}` | `train` | `http://localhost:5002/` |
| `/gateway/seats/{**catch-all}` | `/api/seats/{**catch-all}` | `train` | `http://localhost:5002/` |
| `/gateway/reservation/{**catch-all}` | `/api/tickets/{**catch-all}` | `reservation` | `http://localhost:5003/` |
| `/gateway/payment/{**catch-all}` | `/api/payments/{**catch-all}` | `payment` | `http://localhost:5004/` |

`ApiGateway/Program.cs` loads these routes with:

```csharp
builder.Services.AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"));
```

and maps them with:

```csharp
app.MapReverseProxy();
```

The gateway does **not** contain business logic or JWT validation itself. Each microservice validates the JWT on its own.

## 1.9 PassengerService

Path: `PassengerService/`

Key files:

- `Program.cs`
- `Controllers/AccountController.cs`
- `Services/AccountService.cs`
- `Repositories/PassengerRepo.cs`
- `Data/PassengerDbContext.cs`
- `Models/Passenger.cs`
- `Helpers/SecurityHelper.cs`
- `Helpers/AdminSeeder.cs`
- `Helpers/ExceptionMiddleware.cs`
- `Helpers/ApiException.cs`

### What it does

- `POST /api/account/register` — register a new Passenger.
- `POST /api/account/login` — verify email/password and return a JWT.

### Registration rules (`AccountService.Register`)

- Full name, email, password required.
- Name trimmed and max 100 characters.
- Email trimmed, max 100 characters, valid email format.
- Strong password: at least 8 characters, uppercase, lowercase, digit, special character.
- Duplicate email rejected.
- Password is hashed with PBKDF2 and a random salt.
- New accounts always get role `"Passenger"`. Registration cannot create an Admin.
- `AdminSeeder` creates the initial Admin from configuration when no Admin exists.

### Login rules (`AccountService.Login`)

- Email and password required.
- Lookup by email in `PassengerRepo`.
- Verify password hash with `SecurityHelper.VerifyPassword`.
- Wrong credentials return `401` with `"Invalid email or password."`.
- Correct login returns `SignInResponse` containing a signed JWT.

### Database

`PassengerDbContext` maps `Passenger` table with unique index on `Email`.

## 1.10 TrainManagementService

Path: `TrainManagementService/`

Key files:

- `Program.cs`
- `Controllers/TrainsController.cs`
- `Controllers/FareController.cs`
- `Controllers/SeatsController.cs`
- `Services/TrainService.cs`
- `Repositories/TrainRepo.cs`
- `Data/TrainDbContext.cs`
- `Clients/ReservationClient.cs`

### What it does

- Public GET endpoints for trains and search.
- Admin-only endpoints to add/update/delete trains, add/update stations, add classes, add/update fares.
- Authenticated fare quote.
- Seat availability check, reduce and restore.

### Main endpoints

| Method | Endpoint | Authorization | Purpose |
|---|---|---|---|
| GET | `/api/trains` | Public | List trains |
| GET | `/api/trains/{id}` | Public | Train details with stations and classes |
| GET | `/api/trains/search?from=&to=&date=` | Public | Search trains |
| POST | `/api/trains` | `Admin` | Add train |
| PUT | `/api/trains/{id}` | `Admin` | Update train |
| DELETE | `/api/trains/{id}` | `Admin` | Delete train if no bookings |
| POST | `/api/trains/{id}/stations` | `Admin` | Add station |
| PUT | `/api/trains/{id}/stations/{stationId}` | `Admin` | Update station |
| POST | `/api/trains/{id}/classes` | `Admin` | Add class |
| POST | `/api/fares` | `Admin` | Add fare |
| PUT | `/api/fares/{id}` | `Admin` | Update fare |
| POST | `/api/fares/quote` | Any authenticated user | Calculate fare |
| POST | `/api/seats/check` | Public | Check seat availability |
| POST | `/api/seats/reduce` | Authenticated | Reduce seats during booking |
| POST | `/api/seats/restore` | Authenticated | Restore seats on failure/cancel |

### Business rules in `TrainService`

- Train number unique, source and destination must differ, distance > 0.
- Run days must use valid day codes (`Mon` ... `Sun`), at least one day.
- Station stop numbers unique; stop 1 must match train source; distance must increase with stop number.
- Classes limited to supported codes (`1A`, `2A`, `3A`, `SL`, `CC`, `2S`, `GEN`).
- Fare must be positive and unique for a train+class.
- Quote formula: `Math.Round(distance * BaseFare * ClassMultiplier, 2, MidpointRounding.AwayFromZero)`.
- Search validates stations exist, source comes before destination, date is not past, train runs on the date.
- Seat request requires 1 to 6 seats; date must not be past; train must run on that date.
- Deleting a train calls ReservationService internal endpoint to check bookings first.

### Database

`TrainDbContext` has tables for `Train`, `Station`, `TrainClass`, `Fare`, `Availability` with check constraints and unique indexes.

## 1.11 ReservationService

Path: `ReservationService/`

Key files:

- `Program.cs`
- `Controllers/TicketsController.cs`
- `Controllers/InternalController.cs`
- `Services/TicketService.cs`
- `Repositories/BookingRepo.cs`
- `Data/ReservationDbContext.cs`
- `Clients/TrainClient.cs`
- `Clients/PaymentClient.cs`
- `Clients/HttpClientHelpers.cs`
- `Helpers/EmailSender.cs`

### What it does

- Creates a booking for the logged-in Passenger.
- Generates PNR.
- Assigns seat numbers.
- Reduces seats in TrainManagementService.
- Starts payment in PaymentService.
- Lists a user's bookings.
- Returns a ticket by PNR.
- Cancels a booking and coordinates refund/seat restoration.
- Receives payment status callback from PaymentService.

### Main endpoints

| Method | Endpoint | Authorization | Purpose |
|---|---|---|---|
| POST | `/api/tickets/book` | `Passenger` | Create booking |
| GET | `/api/tickets/mine` | `Passenger` | Current user's bookings |
| GET | `/api/tickets/{pnr}` | Public in controller | Ticket by PNR |
| POST | `/api/tickets/cancel` | `Passenger` | Cancel booking |
| POST | `/api/tickets/payment-update` | Authenticated + `X-Service-Key` | Payment callback |
| GET | `/internal/trains/{trainId}/bookings/exists` | Authenticated | Used by TrainManagementService |
| GET | `/internal/bookings/{bookingId}/owner` | Authenticated | Used by PaymentService ownership check |

> The frontend `booking-detail` page only displays a PNR found in the logged-in user's `/reservation/mine` list. So even though the backend `GET /api/tickets/{pnr}` has no `[Authorize]` attribute, the UI does not expose another user's PNR directly.

### Booking status values

From `Models/BookingStatuses.cs`:

- `PendingPayment`
- `Confirmed`
- `PaymentFailed`
- `Cancelled`

### Database

`ReservationDbContext` has `Booking` and `BookingPassenger` tables with check constraints and unique PNR.

## 1.12 PaymentService

Path: `PaymentService/`

Key files:

- `Program.cs`
- `Controllers/PaymentsController.cs`
- `Services/PaymentService.cs`
- `Repositories/PaymentRepo.cs`
- `Data/PaymentDbContext.cs`
- `Clients/ReservationClient.cs`

### What it does

- Initiate a pending payment for a booking.
- Confirm a simulated payment as success or failure.
- Refund a successful payment.
- Get payment details.
- Check booking ownership before payment operations.

### Main endpoints

| Method | Endpoint | Authorization | Purpose |
|---|---|---|---|
| POST | `/api/payments/initiate` | Authenticated | ReservationService creates pending payment |
| POST | `/api/payments/confirm` | `Passenger` | Simulated success/failure |
| GET | `/api/payments/{id}` | Authenticated | Get payment status |
| POST | `/api/payments/refund` | Authenticated | Refund during cancellation |

### Payment status values

From `Models/PaymentStatuses.cs`:

- `Pending`
- `Success`
- `Failed`
- `Refunded`

### Payment confirmation flow

`PaymentService.Confirm` updates the payment status to `Success` or `Failed`, then calls ReservationService `POST /api/tickets/payment-update` with:

- The caller's `Authorization` header.
- The shared secret header `X-Service-Key`.

It returns `ConfirmResult` with both payment status and booking status.

### Database

`PaymentDbContext` has `Payment` table with unique `BookingId`.

## 1.13 Backend authentication and error handling

- Every service configures JWT Bearer authentication in its `Program.cs` with issuer, audience, signing key, lifetime validation, and `RoleClaimType = "Role"`.
- `PassengerService/Helpers/SecurityHelper.cs` creates tokens with custom claims `UserId`, `Email`, `Role`.
- Controllers use `[Authorize]` and `[Authorize(Roles = "...")]`.
- Business validation throws `ApiException(statusCode, message)`.
- Each service has `ExceptionMiddleware` that converts `ApiException` to JSON `{ "message": "..." }` and unexpected errors to `500 { "message": "An unexpected error occurred." }`.
- DTOs do not use DataAnnotations; validation is written manually in service methods and also enforced by EF Core check constraints/indexes.

---

# PART 2 — Angular Components

## 2.1 What is a component?

A **component** controls a part of the screen. It contains:

- **TypeScript class** — data, state and methods.
- **HTML template** — what the user sees.
- **CSS styles** — how it looks.
- **Selector** — custom HTML tag used by parent templates.

In Angular, components are also a type of directive because they have a template.

## 2.2 Component decorator

Example: `frontend/src/app/features/auth/login/login.component.ts` lines 10–16.

```ts
@Component({
  selector: 'app-login',
  imports: [ReactiveFormsModule, RouterLink],
  templateUrl: './login.component.html',
  styleUrl: './login.component.css',
})
export class LoginComponent {
```

### Line-by-line

- `@Component({...})` marks the class as an Angular component and gives Angular metadata.
- `selector: 'app-login'` is the custom tag name used in routing or parent templates.
- `imports: [ReactiveFormsModule, RouterLink]` lists what this standalone component needs in its template:
  - `ReactiveFormsModule` gives `formGroup`, `formControlName`, `(ngSubmit)`.
  - `RouterLink` gives `routerLink` directive for links.
- `templateUrl: './login.component.html'` points to a separate HTML file.
- `styleUrl: './login.component.css'` points to a separate CSS file.
- `export class LoginComponent` is the class Angular creates and renders.

Angular supports `styles: []` / `template:` inline styles/templates too. Example: `StatusBadgeComponent` uses an inline `template`.

## 2.3 Standalone components — actually used

This project uses **standalone components everywhere**.

Facts from source:

- There is no `NgModule` class.
- There is no `declarations` array.
- There is no `standalone: true` line in decorators. In Angular 22, components are standalone by default.
- Dependencies are declared in each component's `imports` array.
- Bootstrap starts from `frontend/src/main.ts`:

```ts
bootstrapApplication(AppComponent, appConfig).catch((err) => console.error(err));
```

> **NgModules and `bootstrapModule` are not used in this project.**

## 2.4 Component tree

`frontend/src/app/app.component.ts` has selector `app-root` and imports `RouterOutlet`, `NavbarComponent`, `FooterComponent`.

`frontend/src/app/app.component.html` lines 1–8:

```html
<div class="app-shell">
  <a class="skip-link" href="#main-content">Skip to main content</a>
  <app-navbar />
  <main id="main-content" class="app-main" tabindex="-1">
    <router-outlet />
  </main>
  <app-footer />
</div>
```

- `<app-navbar />` renders the shared Navbar.
- `<router-outlet />` is the placeholder where routed page components render.
- `<app-footer />` renders the shared Footer.

## 2.5 Actual component examples

| Component | File | Selector | Template | Purpose |
|---|---|---|---|---|
| Root | `frontend/src/app/app.component.ts` | `app-root` | `app.component.html` | App shell with Navbar, RouterOutlet, Footer |
| Navbar | `frontend/src/app/shared/components/navbar/navbar.component.ts` | `app-navbar` | `navbar.component.html` | Navigation, login/logout, role links, mobile menu |
| Footer | `frontend/src/app/shared/components/footer/footer.component.ts` | `app-footer` | `footer.component.html` | Shared footer |
| Home | `frontend/src/app/features/home/home.component.ts` | `app-home` | `home.component.html` | Landing page with reusable search form |
| Search page | `frontend/src/app/features/train-search/train-search.component.ts` | `app-train-search` | `train-search.component.html` | Dedicated `/search` page wrapping search form |
| Search form | `frontend/src/app/shared/components/train-search-form/train-search-form.component.ts` | `app-train-search-form` | `train-search-form.component.html` | Reusable reactive search form |
| Search results | `frontend/src/app/features/train-results/train-results.component.ts` | `app-train-results` | `train-results.component.html` | Reads query params, loads results, shows journey panel |
| Result card | `frontend/src/app/features/train-results/train-result-card.component.ts` | `app-train-result-card` | `train-result-card.component.html` | One train: classes, fare, availability, details |
| Login | `frontend/src/app/features/auth/login/login.component.ts` | `app-login` | `login.component.html` | Login form |
| Register | `frontend/src/app/features/auth/register/register.component.ts` | `app-register` | `register.component.html` | Registration form |
| Booking | `frontend/src/app/features/booking/booking.component.ts` | `app-booking` | `booking.component.html` | Passenger details form and booking creation |
| Payment | `frontend/src/app/features/payment/payment.component.ts` | `app-payment` | `payment.component.html` | Simulated payment confirmation |
| Confirmation | `frontend/src/app/features/booking-confirmation/booking-confirmation.component.ts` | `app-booking-confirmation` | `booking-confirmation.component.html` | Ticket confirmation / print |
| My Bookings | `frontend/src/app/features/my-bookings/my-bookings.component.ts` | `app-my-bookings` | `my-bookings.component.html` | List user's bookings, filter, continue payment |
| Booking details | `frontend/src/app/features/booking-detail/booking-detail.component.ts` | `app-booking-detail` | `booking-detail.component.html` | Ticket details and cancellation |
| Admin dashboard | `frontend/src/app/features/admin/dashboard/admin-dashboard.component.ts` | `app-admin-dashboard` | `admin-dashboard.component.html` | Summary counts and quick actions |
| Train list | `frontend/src/app/features/admin/trains/train-list.component.ts` | `app-train-list` | `train-list.component.html` | Manage trains |
| Train form | `frontend/src/app/features/admin/train-form/train-form.component.ts` | `app-train-form` | `train-form.component.html` | Add / edit train |
| Train details | `frontend/src/app/features/admin/trains/train-details.component.ts` | `app-train-details` | `train-details.component.html` | Read-only train details |
| Stations | `frontend/src/app/features/admin/stations/station-management.component.ts` | `app-station-management` | `station-management.component.html` | Manage stations of a train |
| Classes | `frontend/src/app/features/admin/classes/class-management.component.ts` | `app-class-management` | `class-management.component.html` | Add classes to a train |
| Fares | `frontend/src/app/features/admin/fares/fare-management.component.ts` | `app-fare-management` | `fare-management.component.html` | Add / update fares |
| Availability check | `frontend/src/app/features/admin/availability-check/availability-check.component.ts` | `app-availability-check` | `availability-check.component.html` | Admin seat availability tool |
| Admin layout | `frontend/src/app/shared/components/admin-layout/admin-layout.component.ts` | `app-admin-layout` | Inline template | Sidebar + projected content |
| Admin sidebar | `frontend/src/app/shared/components/admin-sidebar/admin-sidebar.component.ts` | `app-admin-sidebar` | `admin-sidebar.component.html` | Admin navigation |
| Booking steps | `frontend/src/app/shared/components/booking-steps/booking-steps.component.ts` | `app-booking-steps` | `booking-steps.component.html` | 1-2-3 progress indicator |
| Journey summary | `frontend/src/app/shared/components/journey-summary/journey-summary.component.ts` | `app-journey-summary` | `journey-summary.component.html` | Reusable fare/journey side panel |
| Status badge | `frontend/src/app/shared/components/status-badge/status-badge.component.ts` | `app-status-badge` | Inline template | Colored booking/payment status label |
| Forbidden | `frontend/src/app/features/errors/forbidden/...` | `app-forbidden` | feature template | Access denied page |
| Not found | `frontend/src/app/features/errors/not-found/...` | `app-not-found` | feature template | 404 page |

## 2.6 Login component in detail

File: `frontend/src/app/features/auth/login/login.component.ts`

- **Selector:** `app-login`.
- **Imports:** `ReactiveFormsModule`, `RouterLink`.
- **Injected dependencies:** `FormBuilder`, `AuthService`, `Router`, `ActivatedRoute`.
- **Form:** `loginForm` with `email` and `password`.
- **Signals:** `submitting`, `errorMessage`, `infoMessage`, `showPassword`.
- **Methods:**
  - `togglePasswordVisibility()` — flips `showPassword` signal.
  - `onSubmit()` — marks all fields touched, checks invalid, calls `authService.login(...)`.
  - `readNavigationState()` — after successful registration, shows a success info message and prefills the registered email.
  - `resolvePostLoginUrl(role)` — returns a safe permitted `returnUrl`, otherwise Admin goes `/admin/dashboard`, Passenger goes `/`.
- **Template:** `login.component.html` has `<form [formGroup]="loginForm" (ngSubmit)="onSubmit()" novalidate>`, email input `formControlName="email"`, password input `formControlName="password"`, inline validation errors, a show/hide password button, and a submit button disabled while `submitting()` is true.

Selected template lines (`login.component.html:43-69`):

```html
<form class="auth-form" [formGroup]="loginForm" (ngSubmit)="onSubmit()" novalidate>
  <div class="form-field">
    <label for="login-email">Email address</label>
    <input
      id="login-email"
      type="email"
      formControlName="email"
      autocomplete="email"
      placeholder="you@example.com"
      [attr.aria-invalid]="
        loginForm.controls.email.touched && loginForm.controls.email.invalid ? 'true' : null
      "
    />
    @if (loginForm.controls.email.touched && loginForm.controls.email.invalid) {
      <p id="login-email-error" class="form-error">
        @if (loginForm.controls.email.hasError('required')) {
          Email is required.
        } @else {
          Enter a valid email address.
        }
      </p>
    }
  </div>
```

Behavior:

- Error messages appear only after the field is touched (blur) or after submit marks all fields touched.
- `[attr.aria-invalid]` and `[attr.aria-describedby]` set accessibility attributes dynamically.
- Invalid form never calls the backend because `onSubmit` checks `if (this.loginForm.invalid) return;`.

## 2.7 Train Search component in detail

There are two components:

1. `TrainSearchComponent` at `frontend/src/app/features/train-search/train-search.component.ts`
   - Selector `app-train-search`.
   - Imports `RouterLink` and `TrainSearchFormComponent`.
   - Has no business logic. Its template shows a page header and `<app-train-search-form />`.

2. `TrainSearchFormComponent` at `frontend/src/app/shared/components/train-search-form/train-search-form.component.ts`
   - Selector `app-train-search-form`.
   - Imports `ReactiveFormsModule`.
   - Reusable on Home, `/search`, and the Modify Search panel on `/trains`.

Inputs using signal inputs (`train-search-form.component.ts:29-33`):

```ts
readonly initialFrom = input('');
readonly initialTo = input('');
readonly initialDate = input('');
readonly heading = input('');
readonly subheading = input('');
```

Form definition (`train-search-form.component.ts:38-59`):

```ts
readonly searchForm = this.formBuilder.nonNullable.group(
  {
    from: ['', [Validators.required, nonBlankValidator, trimmedMaxLengthValidator(MAX_STATION_NAME_LENGTH)]],
    to: ['', [Validators.required, nonBlankValidator, trimmedMaxLengthValidator(MAX_STATION_NAME_LENGTH)]],
    journeyDate: ['', [Validators.required, validDateOnlyValidator, notPastDateValidator]],
  },
  { validators: [stationsDifferentValidator] },
);
```

The `effect()` in the constructor copies input values into the form when inputs change (`lines 61-70`), then marks the form pristine/untouched.

`swapStations()` swaps `from` and `to`.

`onSubmit()` navigates to `/trains` with query parameters:

```ts
this.router.navigate(['/trains'], {
  queryParams: {
    from: value.from.trim(),
    to: value.to.trim(),
    date: value.journeyDate.trim(),
  },
});
```

The template `train-search-form.component.html` displays validation messages for `required`, `nonBlank`, `maxlength`, `invalidDate`, `pastDate`, and group-level `sameStation`.

## 2.8 Booking component in detail

File: `frontend/src/app/features/booking/booking.component.ts`

- **Selector:** `app-booking`.
- **Imports:** `ReactiveFormsModule`, `RouterLink`, `BookingStepsComponent`, `JourneySummaryComponent`.
- **Main form:**

```ts
bookingForm = this.formBuilder.group({
  passengers: this.formBuilder.array<PassengerFormGroup>([]),
});
```

- **Dynamic fields:** `FormArray` `passengers`. One passenger group is added for each selected passenger count from `JourneyStateService`.
- **Passenger group:** name and age controls.
- **Signals:** `phase` (`idle | revalidating | booking`), computed `busy`, `formError`, `flowError`, `fareChange`, `uncertainOutcome`.
- **Computed:** `setupIssue` checks the journey state is complete and valid before showing the form; `context` builds the booking context.

### Submit flow

1. `onSubmit()` checks `busy`, `uncertainOutcome`, and `context`.
2. Marks fields touched and validates passenger entries.
3. `revalidateAndBook(context)` calls `forkJoin`:
   - `trainApi.getFareQuote(...)`
   - `trainApi.checkSeatAvailability(...)`
4. Updates journey state with the fresh quote and availability.
5. If seats are insufficient, shows error.
6. If fare changed, shows a confirmation prompt before booking.
7. `createReservation(context)` calls `reservationApi.bookTicket(...)`.
8. On success, stores pending booking in `BookingStateService`, clears journey, navigates:
   - `/booking-confirmation` if status is `Confirmed`
   - `/payment` otherwise
9. Network failure with status `0` sets `uncertainOutcome` and asks the user to check My Bookings instead of retrying blindly.

Template highlights (`booking.component.html`):

- `<app-booking-steps [currentStep]="1" />`
- `<form class="card panel" [formGroup]="bookingForm" (ngSubmit)="onSubmit()" novalidate>`
- `formArrayName="passengers"` and `formGroupName="i"` for each passenger.
- Inputs bound with `formControlName="name"` and `formControlName="age"`.
- Submit button text changes with `phase()`.
- `<app-journey-summary ... />` shows the selected journey.

## 2.9 Admin Dashboard component in detail

File: `frontend/src/app/features/admin/dashboard/admin-dashboard.component.ts`

- **Selector:** `app-admin-dashboard`.
- **Imports:** `AdminLayoutComponent`, `RouterLink`.
- **Injects:** `AuthService`, `TrainApiService`, `DestroyRef`.
- **Signals:** `loading`, `errorMessage`, `trains`.
- **Computed:** `totalTrains` returns `trains().length`.
- **Quick actions:** `QUICK_ACTIONS` array with routes:
  - Manage Trains `/admin/trains`
  - Add Train `/admin/trains/add`
  - Manage Stations `/admin/stations`
  - Manage Classes `/admin/classes`
  - Manage Fares `/admin/fares`
  - Check Availability `/admin/availability-check`
- **Loads** data by calling `trainApi.getTrains()` in `loadDashboard()`.

Template: wraps content in `<app-admin-layout>`, shows stat cards and quick action links.

`AdminLayoutComponent` (`frontend/src/app/shared/components/admin-layout/admin-layout.component.ts`) inline template:

```html
<div class="admin-shell">
  <app-admin-sidebar />
  <div class="admin-content">
    <ng-content />
  </div>
</div>
```

`AdminSidebarComponent` shows admin navigation and logout.

## 2.10 Navbar / shared component

File: `frontend/src/app/shared/components/navbar/navbar.component.ts`

- **Selector:** `app-navbar`.
- **Imports:** `RouterLink`, `RouterLinkActive`.
- **Injects:** `AuthService`, `Router`.
- **Current URL signal:** `currentUrl = toSignal(router.events.pipe(filter(...NavigationEnd...), map(...)), ...)` (lines 17–23).
- **Computed:** `searchAreaActive` is true for `/search` or `/trains`.
- **Menu:** `menuOpen = signal(false)`.
- **Methods:** `toggleMenu()`, `closeMenu()`, `logout()`.
- **Keyboard handling:** `@HostListener('document:keydown.escape')` calls `onEscape()` to close the mobile menu.

Template `navbar.component.html`:

- Brand link to `/`.
- Mobile menu button with `[attr.aria-expanded]="menuOpen()"`.
- Admin sees Dashboard link; non-admin sees Home and Search Trains.
- Authenticated user sees My Bookings and Logout; anonymous sees Login and Register.
- Uses `routerLinkActive="is-active"` and dynamic `[class.is-active]`.

## 2.11 How selectors are declared and used

Declared in the component decorator:

```ts
selector: 'app-train-result-card',
```

Used in a parent template like:

```html
<app-train-result-card
  [train]="train"
  [from]="criteria.from"
  [to]="criteria.to"
  [journeyDate]="criteria.journeyDate"
/>
```

Used from routing without writing the tag manually: `router-outlet` renders the route's component.

---

# PART 3 — Angular Services

## 3.1 What is a service?

An Angular **service** is a TypeScript class that contains reusable logic or data that is not tied to one template.

Examples:

- Calling backend APIs.
- Holding logged-in user state.
- Holding a selected journey across pages.
- Storing a pending booking across pages.

## 3.2 Dependency Injection and `@Injectable`

A service is marked with `@Injectable({ providedIn: 'root' })`.

- `providedIn: 'root'` means Angular creates **one singleton instance** for the whole app.
- Any component or service can request it through `inject(ServiceName)`.
- Angular supplies the instance automatically.

Example `AuthService` (`frontend/src/app/core/auth/auth.service.ts:19-24`):

```ts
@Injectable({ providedIn: 'root' })
export class AuthService {
  private readonly http = inject(HttpClient);
  private readonly journeyState = inject(JourneyStateService);
  private readonly bookingState = inject(BookingStateService);
  private readonly authBaseUrl = `${environment.apiBaseUrl}/passenger`;
```

### Service vs component

| Component | Service |
|---|---|
| Has a template and styles | No template |
| Shows UI and handles user events | Holds logic / API / shared state |
| Created/destroyed with the view (mostly) | Root singleton for app lifetime |
| Calls services | Calls `HttpClient` or other services |

## 3.3 Actual services in this project

| Service | File | Responsibility |
|---|---|---|
| `AuthService` | `frontend/src/app/core/auth/auth.service.ts` | Register, login, logout, session restore, current user signals, token read/write/decode |
| `TrainApiService` | `frontend/src/app/core/api/train-api.service.ts` | Train, station, class, fare, seat API calls |
| `ReservationApiService` | `frontend/src/app/core/api/reservation-api.service.ts` | Book, my bookings, ticket by PNR, cancel |
| `PaymentApiService` | `frontend/src/app/core/api/payment-api.service.ts` | Confirm payment, get payment |
| `JourneyStateService` | `frontend/src/app/core/services/journey-state.service.ts` | Selected train, class, passenger count, quote, availability |
| `BookingStateService` | `frontend/src/app/core/services/booking-state.service.ts` | Pending booking / payment context across booking pages |

There are no other API services. Admin components use `TrainApiService` directly.

## 3.4 Important service methods

### AuthService

```ts
register(request: SignUpRequest): Observable<SignUpResponse> {
  return this.http.post<SignUpResponse>(`${this.authBaseUrl}/register`, request);
}

login(request: SignInRequest): Observable<SignInResponse> {
  return this.http.post<SignInResponse>(`${this.authBaseUrl}/login`, request).pipe(
    tap((response) => this.startSession(response.token)),
  );
}
```

- `login()` returns an Observable and uses `tap` to start the session when a response arrives.
- `logout()` clears session.
- `getToken()` reads token from `sessionStorage`, decodes it, checks expiry, clears invalid/expired session, and returns the token or `null`.
- `restoreSession()` runs in the constructor to restore login after page refresh.
- `startSession(token)` stores the token in `sessionStorage`, sets `currentUserSignal`, and syncs journey/booking state.
- Signals:
  - `currentUserSignal` private writable signal.
  - `currentUser` readonly signal.
  - `isAuthenticated` computed signal.
  - `role` computed signal.

### TrainApiService

`frontend/src/app/core/api/train-api.service.ts`

| Method | HTTP call |
|---|---|
| `getTrains()` | `GET /gateway/train` |
| `getTrain(trainId)` | `GET /gateway/train/{trainId}` |
| `searchTrains(from, to, date)` | `GET /gateway/train/search?from=...&to=...&date=...` |
| `addTrain(train)` | `POST /gateway/train` |
| `updateTrain(trainId, train)` | `PUT /gateway/train/{trainId}` |
| `deleteTrain(trainId)` | `DELETE /gateway/train/{trainId}` |
| `addStation(trainId, station)` | `POST /gateway/train/{trainId}/stations` |
| `updateStation(trainId, stationId, station)` | `PUT /gateway/train/{trainId}/stations/{stationId}` |
| `addClass(trainId, trainClass)` | `POST /gateway/train/{trainId}/classes` |
| `addFare(fare)` | `POST /gateway/fare` |
| `updateFare(fareId, fare)` | `PUT /gateway/fare/{fareId}` |
| `getFareQuote(request)` | `POST /gateway/fare/quote` |
| `checkSeatAvailability(request)` | `POST /gateway/seats/check` |

Line 22 of the file sets the base:

```ts
private readonly baseUrl = environment.apiBaseUrl;
```

where `environment.apiBaseUrl` is `'/gateway'`.

### ReservationApiService

`frontend/src/app/core/api/reservation-api.service.ts`

```ts
bookTicket(request: BookRequest): Observable<BookResult> {
  return this.http.post<BookResult>(`${this.baseUrl}/reservation/book`, request);
}

getMyBookings(): Observable<MyBookingsResponse> {
  return this.http.get<MyBookingsResponse>(`${this.baseUrl}/reservation/mine`);
}

getTicketByPnr(pnr: string): Observable<TicketDto> {
  return this.http.get<TicketDto>(`${this.baseUrl}/reservation/${encodeURIComponent(pnr)}`);
}

cancelTicket(request: CancelRequest): Observable<CancelResult> {
  return this.http.post<CancelResult>(`${this.baseUrl}/reservation/cancel`, request);
}
```

### PaymentApiService

`frontend/src/app/core/api/payment-api.service.ts`

```ts
confirmPayment(request: ConfirmRequest): Observable<ConfirmResult> {
  return this.http.post<ConfirmResult>(`${this.baseUrl}/payment/confirm`, request);
}

getPayment(paymentId: number): Observable<PaymentDto> {
  return this.http.get<PaymentDto>(`${this.baseUrl}/payment/${paymentId}`);
}
```

## 3.5 Which components consume each service

| Service method | Main consumers |
|---|---|
| `AuthService.login/register` | `LoginComponent`, `RegisterComponent` |
| `AuthService.currentUser/isAuthenticated/role/logout` | `NavbarComponent`, `FooterComponent`, `AdminSidebarComponent`, `TrainResultsComponent`, `TrainResultCardComponent`, `AdminDashboardComponent`, guards, interceptor |
| `TrainApiService.getTrains` | `AdminDashboardComponent`, `TrainListComponent`, `StationManagementComponent`, `ClassManagementComponent`, `FareManagementComponent`, `AvailabilityCheckComponent` |
| `TrainApiService.getTrain` | `TrainResultCardComponent` (details), `TrainFormComponent` (edit), `TrainDetailsComponent`, `StationManagementComponent`, `ClassManagementComponent`, `FareManagementComponent`, `AvailabilityCheckComponent`, `PaymentComponent`, `BookingConfirmationComponent`, `MyBookingsComponent`, `BookingDetailComponent` |
| `TrainApiService.searchTrains` | `TrainResultsComponent` |
| `TrainApiService.getFareQuote` | `TrainResultCardComponent`, `BookingComponent` |
| `TrainApiService.checkSeatAvailability` | `TrainResultCardComponent`, `BookingComponent`, `AvailabilityCheckComponent` |
| `ReservationApiService.bookTicket` | `BookingComponent` |
| `ReservationApiService.getMyBookings` | `PaymentComponent`, `BookingConfirmationComponent`, `MyBookingsComponent`, `BookingDetailComponent` |
| `ReservationApiService.getTicketByPnr` | `BookingConfirmationComponent`, `BookingDetailComponent` |
| `ReservationApiService.cancelTicket` | `BookingDetailComponent` |
| `PaymentApiService.confirmPayment` | `PaymentComponent` |
| `PaymentApiService.getPayment` | `PaymentComponent`, `BookingDetailComponent` |

## 3.6 Complete real example explained line-by-line

### Example: Login flow

```text
LoginComponent
  -> AuthService.login()
    -> HttpClient.post('/gateway/passenger/login')
      -> authInterceptor (skips token because login is an auth endpoint)
        -> Angular proxy (localhost:4200 -> localhost:5000)
          -> YARP gateway route passenger
            -> PassengerService AccountController.Login
              -> AccountService.Login
                -> PassengerRepo.GetByEmail
                  -> PassengerDbContext -> SQL Server PassengerDB
                -> SecurityHelper.VerifyPassword
                -> SecurityHelper.CreateToken
              <- SignInResponse { token, userId, role, message }
          <- JSON response
  <- Observable emits SignInResponse
  -> tap(startSession(token))
    -> sessionStorage.setItem('railconnect.auth.token', token)
    -> currentUserSignal.set({ userId, email, role })
    -> JourneyStateService.handleSignedIn(...)
    -> BookingStateService.handleSignedIn(...)
  -> subscribe next() navigates to returnUrl or role home
```

### Step 1 — LoginComponent form and submit

`frontend/src/app/features/auth/login/login.component.ts:22-25`:

```ts
readonly loginForm = this.formBuilder.nonNullable.group({
  email: ['', [Validators.required, trimmedEmailValidator]],
  password: ['', Validators.required],
});
```

- `nonNullable` means form values are strings, not `null`.
- `trimmedEmailValidator` trims spaces before using Angular's email validator, matching the backend which trims email first.
- Password only uses `Validators.required` on login; password strength is checked on registration, not login.

`lines 40-68`:

1. Guard against double submit with `if (this.submitting()) return;`.
2. Clear previous error.
3. `markAllAsTouched()` so all validation messages appear.
4. `if (this.loginForm.invalid) return;` prevents invalid requests.
5. `getRawValue()` reads `email` and `password`.
6. `submitting.set(true)` disables the button.
7. `this.authService.login({ email: email.trim(), password }).subscribe({...})`.
8. `next`: if user was set, `router.navigateByUrl(this.resolvePostLoginUrl(user.role))`.
9. `error`: `getErrorMessage(error, fallback)` reads the backend `{ message }` body or returns a fallback.

### Step 2 — AuthService calls the gateway

`frontend/src/app/core/auth/auth.service.ts:40-44`:

```ts
login(request: SignInRequest): Observable<SignInResponse> {
  return this.http.post<SignInResponse>(`${this.authBaseUrl}/login`, request).pipe(
    tap((response) => this.startSession(response.token)),
  );
}
```

- `authBaseUrl` = `/gateway` + `/passenger` = `/gateway/passenger`.
- POST body is JSON `{ email, password }`.
- The Observable is cold until `LoginComponent` calls `.subscribe()`.
- `tap` runs after the response arrives and starts the session before the component's `next` callback.

### Step 3 — Interceptor

`frontend/src/app/core/auth/auth.interceptor.ts:21-29`:

- `gatewayRequest` is true for `/gateway/...`.
- `authEndpoint` is true for `/gateway/passenger/login` and `/gateway/passenger/register`.
- For login, `authEndpoint` is true, so no Authorization header is added.
- Any previous token is not needed for login.

### Step 4 — Gateway and PassengerService

Gateway transforms `/gateway/passenger/login` -> `/api/account/login` and forwards to `localhost:5001`.

`PassengerService/Controllers/AccountController.cs`:

```csharp
[HttpPost("login")]
public async Task<IActionResult> Login(SignInRequest request)
{
    var response = await _service.Login(request);
    return Ok(response);
}
```

`AccountService.Login`:

- Validates email/password are present.
- Loads passenger by email.
- Verifies password hash.
- Returns `401` on mismatch.
- Otherwise `SecurityHelper.CreateToken` creates a JWT.

### Step 5 — Session start

`frontend/src/app/core/auth/auth.service.ts:109-120`:

```ts
private startSession(token: string): void {
  const payload = decodeJwtPayload(token);
  if (payload === null || isExpired(payload.exp)) {
    this.clearSession();
    return;
  }

  this.writeStoredToken(token);
  this.currentUserSignal.set(toAuthenticatedUser(payload));
  this.journeyState.handleSignedIn(payload.Role, Number(payload.UserId));
  this.bookingState.handleSignedIn(payload.Role, Number(payload.UserId));
}
```

- Decodes JWT payload for UI data only. **Signature is not verified in the browser.**
- Rejects malformed/expired token.
- Saves token to `sessionStorage`.
- Sets current user signal.
- Tells journey and booking state services who signed in.

---

# PART 4 — Data Binding

## 4.1 What is data binding?

Data binding connects the component class with its template so data and events move between them.

## 4.2 Types of binding used in this project

| Type | Syntax | Direction | Actual example |
|---|---|---|---|
| Interpolation | `{{ expression }}` | Component -> DOM text | `{{ item.label }}` in `admin-sidebar.component.html:77` |
| Property binding | `[property]="expression"` | Component -> DOM/component property | `[train]="train"` in `train-results.component.html` |
| Attribute binding | `[attr.name]="expression"` | Component -> HTML attribute | `[attr.aria-expanded]="menuOpen()"` in `navbar.component.html:31` |
| Class binding | `[class.name]="boolean"` or `[class]="string"` | Component -> CSS class | `[class.is-open]="menuOpen()"` in `navbar.component.html:61`; `[class]="view().badgeClass"` in `status-badge.component.ts:39` |
| Event binding | `(event)="handler($event)"` | DOM/component -> class | `(click)="swapStations()"` in `train-search-form.component.html:46` |
| Reactive form directive | `[formGroup]`, `formControlName` | Form model <-> inputs | `login.component.html:43,49` |
| Two-way banana binding | `[(ngModel)]` | Both directions | **Not used anywhere** |

## 4.3 Interpolation examples

`frontend/src/app/shared/components/journey-summary/journey-summary.component.html:2`:

```html
<h2 class="journey-summary__title">{{ heading() }}</h2>
```

`heading` is a signal input, so `heading()` calls the signal.

`frontend/src/app/shared/components/navbar/navbar.component.html:122-124`:

```html
<span class="nav-user" [attr.title]="authService.currentUser()?.email">{{
  authService.currentUser()?.email
}}</span>
```

Interpolation renders text safely; Angular escapes HTML.

`frontend/src/app/shared/components/status-badge/status-badge.component.ts:39`:

```ts
template: `<span [class]="view().badgeClass">{{ view().label }}</span>`,
```

`view()` is a computed signal that returns label and CSS class.

## 4.4 Property binding examples

`frontend/src/app/features/train-results/train-results.component.html` passes data to the child card:

```html
<app-train-result-card
  [train]="train"
  [from]="criteria.from"
  [to]="criteria.to"
  [journeyDate]="criteria.journeyDate"
/>
```

- `[train]` sets the child's signal input `train`.
- `[from]`, `[to]`, `[journeyDate]` set the other required inputs.

`frontend/src/app/features/auth/login/login.component.html:77`:

```html
[type]="showPassword() ? 'text' : 'password'"
```

- When `showPassword()` is false, input type is `password`.
- When true, input type is `text`.

`frontend/src/app/shared/components/train-search-form/train-search-form.component.html:99`:

```html
[attr.min]="today"
```

Sets the native `min` attribute of the date input.

## 4.5 Event binding examples

`frontend/src/app/shared/components/train-search-form/train-search-form.component.html:1`:

```html
<form class="card search-form" [formGroup]="searchForm" (ngSubmit)="onSubmit()" novalidate>
```

`(ngSubmit)` is an Angular Reactive Forms output event fired on submit.

`train-search-form.component.html:43-49`:

```html
<button
  type="button"
  class="swap-button search-form__swap"
  (click)="swapStations()"
  aria-label="Swap departure and destination stations"
>
```

`my-bookings.component.html` uses:

```html
(change)="onStatusFilterChange($event)"
```

`payment.component.html` uses:

```html
(input)="onTransactionRefInput($event)"
```

and a plain form submit:

```html
<form class="payment-form" (submit)="$event.preventDefault(); confirmPayment()" novalidate>
```

## 4.6 Two-way binding `[(ngModel)]` — not used

- **Not used:** `[(ngModel)]`.
- **Not imported:** `FormsModule`.
- **Not used:** template-driven forms.

This project uses Reactive Forms. In Reactive Forms:

- The form model (`FormGroup`/`FormControl`) is created in TypeScript.
- The template connects an input using `formControlName="email"` inside `[formGroup]="loginForm"`.
- The input value flows into the control through Angular's `DefaultValueAccessor` (a `ControlValueAccessor`).
- Changes in the control flow back to the input.

So `formControlName` looks like one-way binding in HTML, but the control and the DOM input stay synchronized through `ControlValueAccessor`. To read the value in code, components use `getRawValue()` or `control.value`; to update it, they use `setValue`/`patchValue`/`reset`.

## 4.7 Reactive Forms and value access

`ReactiveFormsModule` provides:

- `FormGroupDirective` for `[formGroup]`.
- `FormControlName` for `formControlName`.
- `FormArrayName` for `formArrayName`.
- `FormGroupName` for `formGroupName`.
- `NgSubmit` for `(ngSubmit)`.

Example in `booking.component.html`:

```html
<form class="card panel" [formGroup]="bookingForm" (ngSubmit)="onSubmit()" novalidate>
  <div class="passenger-list" formArrayName="passengers">
    @for (group of passengers.controls; track group; let i = $index) {
      <fieldset class="passenger-card" [formGroupName]="i">
        <input [id]="'passenger-name-' + i" formControlName="name" ... />
        <input [id]="'passenger-age-' + i" formControlName="age" ... />
      </fieldset>
    }
  </div>
</form>
```

Each `fieldset` is bound to one passenger `FormGroup` inside the `passengers` `FormArray`.

---

# PART 5 — Directives

## 5.1 What is a directive?

A **directive** is a class that tells Angular to change the DOM, template or component behavior.

Three types:

1. **Component directive** — directive with a template. All components in this project, e.g. `app-train-result-card`.
2. **Structural directive** — adds or removes DOM elements. Classic examples: `*ngIf`, `*ngFor`. Modern Angular uses `@if`, `@for`, `@switch` control flow blocks.
3. **Attribute directive** — changes behavior, class or style of an existing element. Examples: `NgClass`, `NgStyle`, `RouterLink`, `RouterLinkActive`.

## 5.2 Actual directives / control flow used

### Modern control flow `@if`

`frontend/src/app/shared/components/navbar/navbar.component.html:35`:

```html
@if (menuOpen()) {
  ...
}
```

`navbar.component.html:65`:

```html
@if (authService.role() === 'Admin') {
```

`frontend/src/app/features/train-results/train-results.component.html:13`:

```html
@if (results().criteria; as criteria) {
```

`@if` only renders its DOM when the condition is true. The `as` syntax stores the truthy value in a local template variable.

### Modern control flow `@for`

`frontend/src/app/shared/components/booking-steps/booking-steps.component.html:3`:

```html
@for (step of steps; track step.number) {
```

`frontend/src/app/shared/components/admin-sidebar/admin-sidebar.component.html:28`:

```html
@for (item of navItems; track item.route) {
```

`frontend/src/app/shared/components/journey-summary/journey-summary.component.html` and other pages use `@if`.

Booking passengers (`booking.component.html`):

```html
@for (group of passengers.controls; track group; let i = $index) {
```

`track` helps Angular identify which items changed so it does not recreate every DOM node. `let i = $index` gives the row index.

Train results (`train-results.component.html`):

```html
@for (train of results().trains; track train.trainId) {
  <app-train-result-card ... />
}
```

Other `@for` loops:

- Admin sidebar items (`admin-sidebar.component.html:28`).
- My Bookings list (`my-bookings.component.html`).
- Passenger tables in confirmation and details.
- Admin train lists, stations, classes, fares.
- Passenger form rows in booking.

### Modern control flow `@switch`

`frontend/src/app/shared/components/admin-sidebar/admin-sidebar.component.html:48`:

```html
@switch (item.icon) {
```

`frontend/src/app/features/train-results/train-results.component.html`:

```html
@switch (results().status) {
```

`frontend/src/app/features/payment/payment.component.html`:

```html
@switch (statusView()) {
```

### `@if / @else if / @else` and empty/error states

- Train results show invalid criteria, loading, error and success states.
- Payment shows confirmed, failed, cancelled, success-not-confirmed and pending states.
- My Bookings shows loading, error, empty and filtered-empty states.

### Attribute/class bindings (directive-like styling)

- `navbar.component.html:61`: `[class.is-open]="menuOpen()"`
- `navbar.component.html:94`: `[class.is-active]="searchAreaActive()"`
- `booking-steps.component.html:6-7`: `[class.is-current]`, `[class.is-done]`
- `train-result-card.component.html`: `[class.is-selected]="..."` on class buttons
- `status-badge.component.ts:39`: `[class]="view().badgeClass"`
- `train-form.component.html`: `[class.is-invalid]="showRunDaysError()"`

### Router directives

`RouterLink` and `RouterLinkActive` are attribute directives imported in components:

- `navbar.component.ts`: `imports: [RouterLink, RouterLinkActive]`
- Navbar template: `routerLink="/"`, `routerLinkActive="is-active"`
- `admin-sidebar.component.ts`: `imports: [RouterLink, RouterLinkActive]`

### Content projection

`AdminLayoutComponent` uses `<ng-content />` so any admin page can place its content inside the admin layout.

```html
<div class="admin-shell">
  <app-admin-sidebar />
  <div class="admin-content">
    <ng-content />
  </div>
</div>
```

## 5.3 Classic directives — not used

- `*ngIf` — **not used** (replaced by `@if`).
- `*ngFor` — **not used** (replaced by `@for`).
- `ngClass` — **not used** (class binding used instead).
- `ngStyle` — **not used** (CSS classes and inline style bindings not used in templates; component CSS handles styling).
- `NgSwitch` — **not used** (replaced by `@switch`).
- `ngModel` — **not used**.
- No custom `@Directive()` classes exist.

## 5.4 What lists trains, passengers, bookings and admin records

| Data | Template | Loop |
|---|---|---|
| Trains in search results | `frontend/src/app/features/train-results/train-results.component.html` | `@for (train of results().trains; track train.trainId)` |
| Classes in result card | `frontend/src/app/features/train-results/train-result-card.component.html` | `@for (option of classOptions(); track option.classCode)` |
| Passenger count options | `train-result-card.component.html` | `@for (count of passengerOptions; track count)` |
| Stations in train details | `train-result-card.component.html` | `@for (station of sortedStations(); track station.stationId)` |
| Booking passengers form | `frontend/src/app/features/booking/booking.component.html` | `@for (group of passengers.controls; track group; let i = $index)` |
| Passengers in confirmation | `frontend/src/app/features/booking-confirmation/booking-confirmation.component.html` | `@for (passenger of passengers(); track $index; let i = $index)` |
| Passengers in details | `frontend/src/app/features/booking-detail/booking-detail.component.html` | `@for (passenger of passengers(); track $index; let i = $index)` |
| My bookings | `frontend/src/app/features/my-bookings/my-bookings.component.html` | `@for (ticket of filteredTickets(); track ticket.bookingId)` |
| Admin trains | `frontend/src/app/features/admin/trains/train-list.component.html` | `@for (...)` over `filteredTrains()` |
| Admin stations | `frontend/src/app/features/admin/stations/station-management.component.html` | `@for` over `stations()` |
| Admin classes | `frontend/src/app/features/admin/classes/class-management.component.html` | `@for` over `classes()` |
| Admin quick actions | `admin-dashboard.component.html` | `@for` over quick actions |
| Admin nav items | `admin-sidebar.component.html:28` | `@for (item of navItems; track item.route)` |
| Run days checkboxes | `train-form.component.html` | `@for (day of runDayCodes; track day)` |

---

# PART 6 — Pipes

## 6.1 What is a pipe?

A **pipe** transforms a value in a template using `|`.

Example concept:

```html
{{ amount | currency:'INR' }}
{{ date | date:'dd MMM yyyy' }}
```

## 6.2 Built-in pipes

| Pipe | Purpose | Used in this project? |
|---|---|---|
| `DatePipe` (`date`) | Format dates | **No** |
| `CurrencyPipe` (`currency`) | Format currency | **No** |
| `UpperCasePipe` (`uppercase`) | Uppercase text | **No** |
| `LowerCasePipe` (`lowercase`) | Lowercase text | **No** |
| `DecimalPipe` (`number`) | Decimal formatting | **No** |
| `PercentPipe` (`percent`) | Percent formatting | **No** |
| `AsyncPipe` (`async`) | Subscribe to Observable/Promise in template | **No** |
| `JsonPipe` (`json`) | Debug JSON | **No** |

> **No Angular pipe is used in any template in this project.**
> Components subscribe to Observables in TypeScript with `subscribe` and `takeUntilDestroyed`, or convert streams with `toSignal` (for example Navbar `currentUrl`).

## 6.3 Custom pipes — not used

- There is no `@Pipe` decorator in the project.
- There are no files ending with `.pipe.ts`.
- Pipe-related concepts (pure/impure) are **concept only** here.

### Pure vs impure pipe (concept)

- **Pure pipe** (default): runs only when the input reference changes. Good for performance.
- **Impure pipe** (`pure: false`): runs on every change detection cycle. More expensive; used only when input mutates internally (arrays/objects).

Since this project has no pipes, neither is implemented.

## 6.4 Actual formatting implementation (utility functions)

Formatting is done with TypeScript utility functions.

### Currency

File: `frontend/src/app/core/utils/currency-format.util.ts`

```ts
const inrFormatter = new Intl.NumberFormat('en-IN', {
  style: 'currency',
  currency: 'INR',
  minimumFractionDigits: 2,
  maximumFractionDigits: 2,
});

export function formatInr(amount: number): string {
  if (!Number.isFinite(amount)) {
    return '';
  }
  return inrFormatter.format(amount);
}
```

`calculateDisplayTotal(farePerPassenger, passengerCount)` calculates display total with 2-decimal rounding:

```ts
return Math.round((raw + Number.EPSILON) * 100) / 100;
```

The backend remains authoritative for the final amount.

### Dates and times

File: `frontend/src/app/core/utils/date-format.util.ts`

- `formatDateOnlyForDisplay` returns a readable date like `Mon, 22 Dec 2025`.
- `formatTimeForDisplay` extracts `HH:mm`.
- `formatDateTimeForDisplay` formats a date-time for display.
- `getTodayLocalDate()` returns local `YYYY-MM-DD`.
- `isValidDateOnly`, `isPastDateOnly` validate dates without UTC shift.

### Journey summary

`JourneySummaryComponent` computes display strings in TypeScript:

- `displayDate = computed(() => formatDateOnlyForDisplay(...))`
- `farePerPassengerText = computed(() => formatInr(...))`
- `totalFareText = computed(() => formatInr(...))`

Template uses interpolation on these computed strings.

## 6.5 Search helpers (no pipe)

File: `frontend/src/app/core/utils/search-criteria.util.ts`

- `validateSearchCriteria(raw)` validates `from`, `to`, `date`.
- `buildTrainResultsUrl(criteria)` builds `/trains?from=...&to=...&date=...`.
- Constants `MAX_STATION_NAME_LENGTH = 50`, `MIN_PASSENGER_COUNT = 1`, `MAX_PASSENGER_COUNT = 6`.

---

# PART 7 — Forms and Validations

## 7.1 What is an Angular form?

An Angular form tracks:

- Input values.
- Validity state.
- Whether a control is touched, dirty, pending, etc.
- Validation errors.
- Submission state.

## 7.2 Two approaches in Angular

| Template-driven forms | Reactive forms |
|---|---|
| Use `FormsModule` and `[(ngModel)]` | Use `ReactiveFormsModule` and `FormGroup` in TS |
| Form model created in template | Form model created in component class |
| Uses HTML validation attributes | Uses Angular validators/functions in TS |
| Good for simple forms | Good for complex, testable forms |

### What this project uses

**Reactive Forms everywhere.** There are no template-driven forms and no `FormsModule` import.

Why Reactive Forms fit this project:

- Registration has cross-field password match validation.
- Search has from/to comparison validation and date validation.
- Booking has a dynamic `FormArray` of passengers with conditional row errors.
- Admin forms have custom validators like run-days validation and source/destination difference.
- Form logic is easy to test and is independent of the DOM.

## 7.3 Building blocks used

| Building block | Used where |
|---|---|
| `FormBuilder` | Injected in every form component |
| `FormGroup` | Every form |
| `FormControl` | Each field, explicit in `BookingComponent.createPassengerGroup()` |
| `FormArray` | Booking passengers |
| `Validators.required`, `Validators.email` | Login, Register, Search, Booking, Admin forms |
| Custom `ValidatorFn` | `frontend/src/app/core/utils/form-validators.util.ts` |
| Group validators | `passwordsMatchValidator`, `stationsDifferentValidator`, `atLeastOneRunDayValidator`, `fieldsDifferentValidator`, `passengerAgeValidator` |
| `markAllAsTouched()` | Every submit handler |
| `getRawValue()` | Every submit handler |
| `hasError(...)` | Templates for error messages |
| `novalidate` | On all Reactive Form `<form>` tags |

## 7.4 Form inventory

### 1. Login form

File: `frontend/src/app/features/auth/login/login.component.ts:22-25`

```ts
readonly loginForm = this.formBuilder.nonNullable.group({
  email: ['', [Validators.required, trimmedEmailValidator]],
  password: ['', Validators.required],
});
```

- Email: required, trimmed valid email.
- Password: required.
- Submit: `onSubmit()` line 40.
- Errors shown in `login.component.html:61-69` after touched/invalid.
- Invalid form is stopped with `if (this.loginForm.invalid) return;`.
- Submit disabled while `submitting()` is true.

### 2. Registration form

File: `frontend/src/app/features/auth/register/register.component.ts:26-34`

```ts
readonly registerForm = this.formBuilder.nonNullable.group(
  {
    fullName: ['', [Validators.required, nonBlankValidator, trimmedMaxLengthValidator(100)]],
    email: ['', [Validators.required, trimmedEmailValidator, trimmedMaxLengthValidator(100)]],
    password: ['', [Validators.required, strongPasswordValidator]],
    confirmPassword: ['', Validators.required],
  },
  { validators: [passwordsMatchValidator] },
);
```

- `fullName`: required, not only spaces, max 100 after trim.
- `email`: required, trimmed valid email, max 100 after trim.
- `password`: required, 8+ chars, uppercase, lowercase, digit, special character.
- `confirmPassword`: required.
- Group validator `passwordsMatchValidator` returns `{ passwordMismatch: true }` if confirm does not match.
- Submit trims full name and email, sends `{ fullName, email, password }` to `authService.register`.
- Success navigates `/login` with `state: { registrationSuccess: true, registeredEmail }`.
- Login page reads that state and shows info message + prefilled email.

### 3. Train search form

File: `frontend/src/app/shared/components/train-search-form/train-search-form.component.ts:38-59`

- `from`: required, non-blank, trimmed max 50.
- `to`: required, non-blank, trimmed max 50.
- `journeyDate`: required, valid calendar date, not past date.
- Group validator `stationsDifferentValidator`: from and to cannot match (trimmed, case-insensitive).
- `swapStations()` swaps values and marks them dirty.
- Submit navigates with query params; it does not call backend directly.
- Date input has `[attr.min]="today"` for browser UX, while Angular validators are the real form check.

### 4. Booking passenger form

File: `frontend/src/app/features/booking/booking.component.ts`

- `bookingForm` has `passengers: FormArray`.
- One group per selected passenger (1–6).
- `createPassengerGroup()` (lines 374–386):

```ts
name: new FormControl<string>('', {
  nonNullable: true,
  validators: [
    Validators.required,
    nonBlankValidator,
    trimmedMaxLengthValidator(PASSENGER_NAME_MAX_LENGTH),
  ],
}),
age: new FormControl<number | null>(null, [
  Validators.required,
  passengerAgeValidator,
]),
```

- Constants:
  - `PASSENGER_NAME_MAX_LENGTH = 100`
  - `PASSENGER_AGE_MIN = 1`
  - `PASSENGER_AGE_MAX = 120`
- `passengerAgeValidator` returns `{ ageRange: true }` unless age is an integer from 1 to 120.
- Setup validation (`setupIssue` computed) prevents the form when:
  - journey is missing
  - date invalid or past
  - class missing
  - passenger count invalid
  - fare/availability missing or mismatched
- Error helpers: `isNameInvalid`, `nameError`, `isAgeInvalid`, `ageError`.
- Before creating the booking, `onSubmit()` marks all touched, validates passenger entries, then re-checks fare and availability from backend.
- Submit button disabled when `busy()` or `uncertainOutcome()`.

### 5. Add / Edit Train form

File: `frontend/src/app/features/admin/train-form/train-form.component.ts`

Form group lines 96–144 contains:

- `trainNo` — required, non-blank, max 10 after trim.
- `name` — required, non-blank, max 100.
- `source` — required, non-blank, max 50.
- `destination` — required, non-blank, max 50.
- `departureTime`, `arrivalTime` — required, valid local date-time.
- `distance` — required, positive integer.
- `runDays` nested group — boolean controls for Mon–Sun with `atLeastOneRunDayValidator`.
- Group validator `fieldsDifferentValidator('source', 'destination')` rejects same source/destination.

- Same `TrainFormComponent` is used for Add (`/admin/trains/add`) and Edit (`/admin/trains/edit/:id`).
- `mode` signal is `'add'` or `'edit'`.
- Edit mode loads train by id and populates the form.
- Invalid id shows an invalid-id state.
- `submitAttempted` signal controls errors for group validators after submit.
- `showError(control)` shows field error when control is invalid and touched or submit attempted.
- `buildRequest()` trims values, converts date-time strings, serializes run days.

### 6. Station form

File: `frontend/src/app/features/admin/stations/station-management.component.ts:86-108`

- `stationName` — required, non-blank, max 50.
- `stopNumber` — required, positive integer.
- `distanceFromSource` — required, non-negative integer.
- `arrivalTime`, `departureTime` — required, valid `HH:mm` / `HH:mm:ss`.
- `scheduleRuleViolation(...)` mirrors backend station rules on the client.
- Supports add and edit for selected train. Selected train is stored in query param `trainId`.

### 7. Class form

File: `frontend/src/app/features/admin/classes/class-management.component.ts:82-91`

- `classCode` — required, supported class code validator.
- `seatCapacity` — required, positive integer.
- Client duplicate check: if class already exists for train, shows `"This class already exists for the train."`.

### 8. Fare forms

File: `frontend/src/app/features/admin/fares/fare-management.component.ts:102-134`

Add form:

- `trainId` — required.
- `classCode` — required.
- `baseFare` — required, positive number, max `MAX_BASE_FARE`.
- `classMultiplier` — required, positive number, max `MAX_CLASS_MULTIPLIER`.

Update form:

- Adds `fareId` — required, positive integer.
- Same train/class/baseFare/classMultiplier controls.
- Loading classes uses `getTrain(trainId)`.

### 9. Availability Check form

File: `frontend/src/app/features/admin/availability-check/availability-check.component.ts:87-100`

- `trainId` — required.
- `classCode` — required.
- `journeyDate` — required, valid date, not past.
- `seatCount` — required, integer in range `MIN_SEAT_COUNT` to `MAX_SEAT_COUNT` (1–6).
- Before API call, checks class is configured and `trainRunsOnDate(runDays, journeyDate)`.

### 10. Payment page

File: `frontend/src/app/features/payment/payment.component.ts`

Payment does **not** use `FormGroup`. It uses signals and event handlers:

- `simulateSuccess` signal (default true) bound to radio buttons.
- `transactionRef` signal updated by `onTransactionRefInput(event)`.
- It validates trimmed length > 40 and shows `refError`.
- `canConfirm` computed checks readiness, ticket status `PendingPayment`, payment status, and busy flags.
- Confirm request sent only when `canConfirm` is true.
- Template input has `maxlength="40"`.

## 7.5 Custom validators in `form-validators.util.ts`

File: `frontend/src/app/core/utils/form-validators.util.ts`

| Validator | Rule |
|---|---|
| `trimmedEmailValidator` | Trim then use Angular `Validators.email` |
| `trimmedMaxLengthValidator(max)` | Length after trim must be ≤ max |
| `nonBlankValidator` | Rejects values containing only spaces |
| `strongPasswordValidator` | 8+, uppercase, lowercase, digit, special non-space char |
| `passwordsMatchValidator` | Group validator: confirm equals password |
| `validDateOnlyValidator` | Real `YYYY-MM-DD` calendar date |
| `notPastDateValidator` | Date not before today |
| `stationsDifferentValidator` | Search from/to differ after trim + lowercase |
| `positiveIntegerValidator` | Whole number > 0 |
| `nonNegativeIntegerValidator` | Whole number ≥ 0 |
| `positiveNumberValidator` | Finite number > 0 |
| `maxNumberValidator(max)` | Finite number ≤ max |
| `integerRangeValidator(min, max)` | Whole number inside inclusive range |
| `validLocalDateTimeValidator` | Valid date + 24-hour time string |
| `validTimeOnlyValidator` | Valid `HH:mm` or `HH:mm:ss` |
| `supportedClassCodeValidator` | One of supported classes |
| `atLeastOneRunDayValidator` | Group validator: at least one weekday checked |
| `fieldsDifferentValidator(first, second)` | Group validator: two fields differ |

Example validator (`lines 27-30`):

```ts
export function nonBlankValidator(control: AbstractControl): ValidationErrors | null {
  const value = asString(control.value);
  return value.length > 0 && value.trim().length === 0 ? { nonBlank: true } : null;
}
```

- Empty value returns `null` here; `Validators.required` handles empty.
- Spaces-only returns `{ nonBlank: true }`.

## 7.6 How errors are shown in templates

Pattern used across forms:

```html
@if (loginForm.controls.email.touched && loginForm.controls.email.invalid) {
  <p id="login-email-error" class="form-error">
    @if (loginForm.controls.email.hasError('required')) {
      Email is required.
    } @else {
      Enter a valid email address.
    }
  </p>
}
```

Search form (`train-search-form.component.html:29-39`):

```html
@if (searchForm.controls.from.touched && searchForm.controls.from.invalid) {
  <p id="from-error" class="form-error">
    @if (
      searchForm.controls.from.hasError('required') ||
      searchForm.controls.from.hasError('nonBlank')
    ) {
      Enter a departure station.
    } @else {
      Station name must be {{ maxStationLength }} characters or fewer.
    }
  </p>
}
```

## 7.7 How invalid forms are prevented from submitting

Every form submit handler follows this pattern:

1. Check busy/submitting.
2. Clear server error.
3. `markAllAsTouched()`.
4. `if (form.invalid) return;`
5. Only then call API.

Examples:

- `LoginComponent.onSubmit()` lines 40–49.
- `RegisterComponent.onSubmit()` lines 49–58.
- `TrainSearchFormComponent.onSubmit()` lines 89–93.
- `BookingComponent.onSubmit()`.

Buttons are disabled while requests are in progress, e.g. `[disabled]="submitting()"`, `[disabled]="busy() || uncertainOutcome()"`, `[disabled]="loadState() === 'loading'"`.

## 7.8 HTML validation attributes vs Angular validators

### HTML attributes used

- `type="email"` — login email input.
- `type="date"` — journey date input.
- `[attr.min]="today"` — search date minimum.
- `type="number"`, `min="1"`, `max="120"`, `step="1"`, `inputmode="numeric"` — booking age.
- `type="number"`, `min="1"`, `step="1"`, `inputmode="numeric"` — train distance.
- `maxlength="40"` — payment transaction reference.
- `autocomplete="email"`, `autocomplete="current-password"`, `autocomplete="off"` — UX/accessibility hints.

### Important distinction

- Forms use `novalidate` on `<form>`, so the browser's native constraint validation is not used for submission blocking.
- Angular validators in TypeScript determine `form.invalid`.
- HTML attributes like `min`, `max`, `step`, `maxlength`, `type` still help the browser UI and accessibility, but in this project they are extra UX hints.
- HTML `required` is **not** relied on for validation; Angular `Validators.required` is used.

## 7.9 Frontend vs backend validation

Both sides validate. The frontend gives fast feedback; the backend is final authority.

| Form / feature | Frontend Angular validation | Backend validation |
|---|---|---|
| Register | full name required/non-blank/max 100; email required/trimmed valid/max 100; password strong policy; confirm password match | `AccountService.Register`: required fields, trimmed, max lengths, `SecurityHelper.IsValidEmail`, `IsStrongPassword`, duplicate email check; role forced to Passenger; DB unique email index |
| Login | email required + trimmed email; password required | `AccountService.Login`: required fields, lookup by email, hash verify, 401 `"Invalid email or password."` |
| Train search | from/to required/non-blank/max 50; from ≠ to; date valid and not past | `TrainService.Search`: From/To required, differ, date not past, stations exist, source stop before destination stop, train runs on date |
| Booking | `setupIssue` checks journey/date/class/count/fare/availability; passenger name required/non-blank/max 100; age integer 1–120; server revalidation of quote and seats | `TicketService.BookTicket` + `ValidateBookRequest`: TrainId > 0, class/source/destination required, source ≠ destination, date not past, passengers 1–6, name required/trim ≤ 100, age 1–120; train/class/station/runs-on-date rules; quote and seat APIs validate again; DB check constraints |
| Payment | `canConfirm` checks ticket/payment state; optional transaction ref trimmed ≤ 40; payment status/id displayed | `PaymentService.Confirm`: PaymentId > 0, payment exists, ownership check, only Pending can be confirmed, TransactionRef max 40; booking update in ReservationService validates state and service key |
| Cancellation | UI only allows cancel for `Confirmed`, `PendingPayment`, `PaymentFailed` (`canCancel`); backend still checks | `TicketService.CancelTicket`: PNR required, booking exists and belongs to user (404 otherwise), already Cancelled -> 409, status-specific refund/restore |
| Add/Edit Train | required/non-blank/lengths; source ≠ destination; positive distance; valid date-times; at least one run day | `TrainService.AddTrain/UpdateTrain`: required fields, max lengths, source ≠ destination, distance > 0, unique TrainNo, valid RunDays, optional station/class validation; DB check constraints |
| Add/Edit Station | station name required/non-blank/max 50; stop positive; distance non-negative; valid times; `scheduleRuleViolation` | `TrainService.AddStation/UpdateStation/ValidateStation`: required/max, stop > 0, distance ≥ 0, first station stop 1, unique stop number, stop 1 equals source, distance increases with stop |
| Add Class | supported class code, positive seat capacity; duplicate client check | `TrainService.AddClass`: train exists, valid code, capacity > 0, duplicate class -> 409 |
| Add/Update Fare | positive base fare/multiplier, max limits | `TrainService.AddFare/UpdateFare`: train/class exists, base fare > 0, multiplier > 0, duplicate fare -> 409 |
| Availability Check | date valid/not past, seats 1–6, train runs on date | `TrainService.CheckSeats` -> `ValidateSeatRequest`: train exists, class exists, date not past, runs on date, seat count 1–6; DB constraints |
| Error response | `getErrorMessage(error, fallback)` | `ExceptionMiddleware` returns `{ "message": "..." }` or generic 500 message |

Backend also enforces rules at database level with check constraints and unique indexes in the four `DbContext` classes.

---

# PART 8 — HttpClient and API Integration

## 8.1 What is HttpClient?

`HttpClient` is Angular's service for making HTTP requests.

It returns RxJS `Observable`s. Nothing happens until someone subscribes (directly or through operators like `switchMap`, `forkJoin`, `concat`).

## 8.2 Where it is configured

File: `frontend/src/app/app.config.ts` lines 1–13:

```ts
export const appConfig: ApplicationConfig = {
  providers: [
    provideBrowserGlobalErrorListeners(),
    provideRouter(routes),
    provideHttpClient(withInterceptors([authInterceptor])),
  ],
};
```

- `provideHttpClient()` registers `HttpClient`.
- `withInterceptors([authInterceptor])` registers the functional auth interceptor for every request.

Bootstrap: `frontend/src/main.ts` calls `bootstrapApplication(AppComponent, appConfig)`.

## 8.3 API URL configuration — three different layers

### Layer 1 — Frontend base URL

File: `frontend/src/environments/environment.ts` lines 1–4:

```ts
export const environment = {
  production: false,
  apiBaseUrl: '/gateway',
} as const;
```

All API services use:

```ts
private readonly baseUrl = environment.apiBaseUrl;
```

So the frontend calls relative URLs such as:

```text
/gateway/train/search
/gateway/reservation/book
/gateway/payment/confirm
```

In the browser this becomes:

```text
http://localhost:4200/gateway/train/search
```

### Layer 2 — Angular dev proxy

File: `frontend/proxy.conf.json` lines 1–7:

```json
{
  "/gateway": {
    "target": "http://localhost:5000",
    "secure": false,
    "changeOrigin": true
  }
}
```

`frontend/angular.json` serve configuration uses this proxy config and port 4200.

So `/gateway/...` on `localhost:4200` is forwarded by the dev server to the YARP gateway at `http://localhost:5000/gateway/...`.

### Layer 3 — Gateway rewrite and backend service URLs

`ApiGateway/appsettings.json` rewrites paths and points clusters to service ports:

```text
/gateway/train/search  ->  /api/trains/search  ->  http://localhost:5002/api/trains/search
/gateway/reservation/book -> /api/tickets/book -> http://localhost:5003/api/tickets/book
```

### Summary table

| Layer | Value | File |
|---|---|---|
| Angular API base | `/gateway` | `frontend/src/environments/environment.ts` |
| Browser dev origin | `http://localhost:4200` | `frontend/angular.json` serve config |
| Dev proxy target | `http://localhost:5000` | `frontend/proxy.conf.json` |
| Gateway routes | `/gateway/...` -> `/api/...` | `ApiGateway/appsettings.json` |
| Microservice destinations | 5001, 5002, 5003, 5004 | `ApiGateway/appsettings.json` |
| Direct internal service URLs | `ServiceUrls:*` config in service appsettings | `Program.cs` HTTP clients |

> Note: Backend microservices call each other directly using configured `ServiceUrls` (for example ReservationService calls TrainManagementService and PaymentService), not through the Angular proxy.

## 8.4 HTTP methods in this project

| Method | Examples | Purpose |
|---|---|---|
| GET | `trainApi.getTrains()`, `searchTrains()`, `reservationApi.getMyBookings()`, `paymentApi.getPayment(id)` | Read data |
| POST | `authService.login()`, `trainApi.addTrain()`, `getFareQuote()`, `checkSeatAvailability()`, `reservationApi.bookTicket()`, `paymentApi.confirmPayment()` | Create or perform action |
| PUT | `trainApi.updateTrain()`, `updateStation()`, `updateFare()` | Update existing resource |
| DELETE | `trainApi.deleteTrain()` | Delete train |

## 8.5 GET example

`frontend/src/app/core/api/train-api.service.ts:32-35`:

```ts
searchTrains(from: string, to: string, date: string): Observable<TrainSearchResponse> {
  const params = new HttpParams().set('from', from).set('to', to).set('date', date);
  return this.http.get<TrainSearchResponse>(`${this.baseUrl}/train/search`, { params });
}
```

- `HttpParams` encodes query parameters safely.
- Result is `Observable<TrainSearchResponse>`.
- The generic type describes the expected JSON response.

`ReservationApiService.getTicketByPnr` encodes the path segment:

```ts
return this.http.get<TicketDto>(`${this.baseUrl}/reservation/${encodeURIComponent(pnr)}`);
```

## 8.6 POST example

`frontend/src/app/core/api/reservation-api.service.ts:19-21`:

```ts
bookTicket(request: BookRequest): Observable<BookResult> {
  return this.http.post<BookResult>(`${this.baseUrl}/reservation/book`, request);
}
```

- Angular sends `Content-Type: application/json` automatically for normal objects.
- `authInterceptor` adds `Authorization: Bearer <token>` because `/gateway/reservation/book` is a gateway request and not a login/register endpoint.

## 8.7 Headers and request/response bodies

### Automatic headers

- `Content-Type: application/json` for JSON body requests.
- `Accept: application/json` by Angular default.
- `Authorization: Bearer <token>` added by `authInterceptor`.

### Body types

- `SignInRequest { email, password }`
- `SignUpRequest { fullName, email, password }`
- `BookRequest { trainId, class, fromStation, toStation, journeyDate, passengers: [{ name, age }] }`
- `ConfirmRequest { paymentId, isSuccess, transactionRef? }`
- `FareRequest { trainId, class, baseFare, classMultiplier }`

Response models are TypeScript interfaces in `frontend/src/app/core/models/`:

- `auth.models.ts`
- `train.models.ts`
- `reservation.models.ts`
- `payment.models.ts`
- `api-error.model.ts`
- `booking-flow.models.ts`
- `journey.models.ts`

## 8.8 Observable, subscribe and RxJS

### Where subscription happens

- Components subscribe to service Observables.
- Components use `takeUntilDestroyed(this.destroyRef)` in constructors/subscriptions so streams stop when the component is destroyed.
- Example: `TrainResultsComponent` constructor uses `route.queryParamMap`, `reloadTrigger$`, `switchMap`, `takeUntilDestroyed()` and `subscribe(...)`.

### Operators actually used

| Operator | Actual usage |
|---|---|
| `tap` | `AuthService.login` starts session after response; `TrainResultsComponent` syncs journey state |
| `map` | Transform route query params to a raw search object; map response to result state |
| `catchError` | Interceptor handles errors; results component handles failed search; payment load catches payment error |
| `throwError` | Interceptor rethrows error after handling 401/403 |
| `switchMap` | Train results switches to `resolveResults(raw)` when query params change |
| `concat` | Results component emits loading state before request Observable |
| `of` | Results/loading and fallback values |
| `startWith` | Trigger initial reload in results stream |
| `forkJoin` | Booking revalidates quote + seats together; payment refresh loads bookings + payment together; booking detail refreshes ticket + payment |
| `Subject` | `reloadTrigger$` in `TrainResultsComponent` |
| `takeUntilDestroyed` | Automatic unsubscription in components |
| `toSignal` | Navbar converts router events to `currentUrl` signal |
| `firstValueFrom` not listed | Not used in app code |

### Promise vs Observable

| Observable | Promise |
|---|---|
| Lazy: runs on subscribe | Eager when created |
| Can emit many values | Single value |
| Can be cancelled | Not cancellable |
| Operators (`map`, `switchMap`, `forkJoin`) | `then/catch/finally` |
| Angular `HttpClient` returns Observable | `fetch` returns Promise |
| Used in this project | Not used for HTTP calls |

## 8.9 Error handling

- `getErrorMessage(error, fallback)` in `frontend/src/app/core/utils/error-message.util.ts` extracts backend `{ message }` from `HttpErrorResponse.error` or returns fallback.
- Components display errors as notices, e.g. `formError`, `flowError`, `errorMessage`, `confirmError`.
- `HttpErrorResponse.status === 0` is treated as uncertain network failure in booking, payment, cancellation and admin delete flows.
- Example: `BookingComponent.createReservation` on status 0 sets `uncertainOutcome` and asks the user to check My Bookings instead of assuming the booking failed.
- Backend errors: `ApiException` -> `ExceptionMiddleware` -> `{ "message": "..." }` with proper status code.

---

# PART 9 — Interceptors

## 9.1 What is an interceptor?

An **HTTP interceptor** sits between Angular code and the network. It can:

- Inspect/modify outgoing requests.
- Attach headers.
- Inspect responses.
- Handle errors globally.

In Angular 22 this project uses a **functional interceptor** (`HttpInterceptorFn`), not a class.

## 9.2 Actual interceptor file

File: `frontend/src/app/core/auth/auth.interceptor.ts`

```ts
const AUTH_ENDPOINTS: readonly string[] = ['/gateway/passenger/login', '/gateway/passenger/register'];

let loginRedirectPending = false;
let forbiddenRedirectPending = false;

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const auth = inject(AuthService);
  const router = inject(Router);

  const gatewayRequest = isGatewayUrl(req.url);
  const authEndpoint = isAuthEndpoint(req.url);

  let requestToSend = req;
  if (gatewayRequest && !authEndpoint) {
    const token = auth.getToken();
    if (token !== null) {
      requestToSend = req.clone({ setHeaders: { Authorization: `Bearer ${token}` } });
    }
  }

  return next(requestToSend).pipe(
    catchError((error: unknown) => {
      if (error instanceof HttpErrorResponse && gatewayRequest) {
        if (error.status === 401 && !authEndpoint) {
          redirectToLogin(auth, router);
        } else if (error.status === 403) {
          redirectToForbidden(router);
        }
      }
      return throwError(() => error);
    }),
  );
};
```

## 9.3 Line-by-line explanation

1. `AUTH_ENDPOINTS`: login and register should not receive an old token.
2. `loginRedirectPending`, `forbiddenRedirectPending`: prevent repeated redirects if many requests fail at once.
3. `inject(AuthService)`, `inject(Router)`: functional interceptors run in an injection context.
4. `isGatewayUrl(req.url)`: uses `new URL(url, window.location.origin)` and checks path `/gateway` or starts with `/gateway/`.
5. `isAuthEndpoint(req.url)`: checks exact path against login/register.
6. Only gateway requests that are not auth endpoints get a token.
7. `auth.getToken()` reads from `sessionStorage`, validates decode/expiry, returns token or null.
8. `req.clone({ setHeaders: ... })`: requests are immutable, so cloning is required.
9. `Authorization: Bearer ${token}` is the standard JWT header format.
10. `next(requestToSend)` sends the request and returns the response stream.
11. `catchError`: if response is `401` on a non-auth gateway request, call `redirectToLogin`. If `403`, call `redirectToForbidden`.
12. Errors are rethrown so the calling component can still display its own error message.
13. `redirectToLogin`: calls `auth.logout()` then navigates `/login` with sanitized `returnUrl` query param.
14. `redirectToForbidden`: navigates `/forbidden`.

## 9.4 How JWT is retrieved and attached

- Token stored in `sessionStorage` under `AUTH_TOKEN_STORAGE_KEY = 'railconnect.auth.token'` (`AuthService` line 17).
- `AuthService.getToken()` checks:
  - token exists
  - token has 3 JWT parts
  - payload decodes
  - payload has valid `UserId`, `Email`, `Role`, `exp`
  - not expired (`Date.now() >= expSeconds * 1000`)
- If invalid/expired, `clearSession()` removes it.
- `authInterceptor` calls `getToken()` for each protected gateway request and attaches `Authorization: Bearer <token>`.

## 9.5 Backend 401 / 403 behavior

- `401 Unauthorized`: missing/expired/invalid token, or route requires auth.
- `403 Forbidden`: valid token but wrong role (for example Passenger calling Admin endpoint).
- Backend enforces this through `[Authorize]` and `[Authorize(Roles = "...")]`.
- Frontend interceptor reacts globally:
  - 401 -> logout + `/login?returnUrl=...`
  - 403 -> `/forbidden`

## 9.6 Interceptor vs Guard

| Interceptor | Guard |
|---|---|
| Runs for HTTP requests/responses | Runs during route navigation |
| Adds headers and handles HTTP status errors | Decides whether a route can activate |
| `frontend/src/app/core/auth/auth.interceptor.ts` | `auth.guard.ts`, `role.guard.ts`, `guest.guard.ts` |
| Example: attach Bearer token, handle 401 | Example: anonymous user opening `/admin/dashboard` is sent to `/login` before page loads |

They complement each other: guards stop navigation to protected pages, interceptor protects API calls and handles server auth errors.

## 9.7 Registration

`frontend/src/app/app.config.ts:11`:

```ts
provideHttpClient(withInterceptors([authInterceptor])),
```

## 9.8 Full flow on a protected API request

Example: logged-in Passenger opens `/booking` and submits booking.

1. `AuthGuard` and `RoleGuard` allowed `/booking` because token is valid and role is `Passenger`.
2. `BookingComponent` validates and calls `reservationApi.bookTicket(request)`.
3. `HttpClient` sends `POST /gateway/reservation/book`.
4. `authInterceptor`:
   - `gatewayRequest = true`
   - `authEndpoint = false`
   - `getToken()` returns valid JWT
   - request is cloned with `Authorization: Bearer <jwt>`
5. Request goes through Angular proxy to YARP gateway.
6. Gateway rewrites `/gateway/reservation/book` -> `/api/tickets/book` and forwards to ReservationService.
7. `TicketsController.BookTicket` has `[Authorize(Roles = "Passenger")]`.
8. ASP.NET Core JWT middleware validates signature, issuer, audience, lifetime and role claim.
9. Controller gets user id from `UserClaims.GetUserId(User)`.
10. `TicketService.BookTicket` runs. It forwards the same `Authorization` header when calling TrainManagementService and PaymentService (`HttpClientHelpers.AddAuthorization`).
11. If booking succeeds, response travels back and component stores pending booking.
12. If token expired, backend returns 401, interceptor logs out and navigates to login.

---

# PART 10 — Routing and Auth Guards

## 10.1 What is routing?

Routing maps a URL path to an Angular component without reloading the whole page.

Key pieces:

- `routes` array in `frontend/src/app/app.routes.ts`.
- `provideRouter(routes)` in `app.config.ts`.
- `<router-outlet />` in `app.component.html` marks where the route component renders.
- `routerLink` creates navigation links.
- `Router` service navigates from code.

## 10.2 Actual route table

File: `frontend/src/app/app.routes.ts` (lines 23–195)

### Public routes

| Path | Component | Guard | Title |
|---|---|---|---|
| `''` | `HomeComponent` | None | `RailConnect \| Online Railway Reservation System` |
| `search` | `TrainSearchComponent` | None | Search |
| `trains` | `TrainResultsComponent` | None | Train results |
| `login` | `LoginComponent` | `guestGuard` | `Login \| RailConnect` |
| `register` | `RegisterComponent` | `guestGuard` | `Register \| RailConnect` |
| `forbidden` | `ForbiddenComponent` | None | `Access Denied \| RailConnect` |
| `**` | `NotFoundComponent` | None | `Page Not Found \| RailConnect` |

> A public "PNR lookup" route is not implemented. Comment in `app.routes.ts` notes this. Ticket details are reached from My Bookings.

### Passenger routes (lazy loaded, `authGuard`, `roleGuard`, `data: { roles: ['Passenger'] }`)

| Path | Component |
|---|---|
| `booking` | `BookingComponent` |
| `payment` | `PaymentComponent` |
| `booking-confirmation` | `BookingConfirmationComponent` |
| `my-bookings` | `MyBookingsComponent` |
| `booking-details/:pnr` | `BookingDetailComponent` |

Example `app.routes.ts:52-58` style:

```ts
{
  path: 'booking',
  title: 'Booking | RailConnect',
  canActivate: [authGuard, roleGuard],
  data: { roles: ['Passenger'] },
  loadComponent: () =>
    import('./features/booking/booking.component').then((m) => m.BookingComponent),
},
```

### Admin routes (lazy loaded, `authGuard`, `roleGuard`, `data: { roles: ['Admin'] }`)

| Path | Component |
|---|---|
| `admin/dashboard` | `AdminDashboardComponent` |
| `admin/trains` | `TrainListComponent` |
| `admin/trains/add` | `TrainFormComponent` |
| `admin/trains/edit/:id` | `TrainFormComponent` |
| `admin/trains/:id` | `TrainDetailsComponent` |
| `admin/stations` | `StationManagementComponent` |
| `admin/classes` | `ClassManagementComponent` |
| `admin/fares` | `FareManagementComponent` |
| `admin/availability-check` | `AvailabilityCheckComponent` |

## 10.3 Lazy loading

All Passenger and Admin routes use `loadComponent`:

```ts
loadComponent: () =>
  import('./features/admin/dashboard/admin-dashboard.component').then(
    (m) => m.AdminDashboardComponent,
  ),
```

This loads the component code only when the route is visited. In this project, the Passenger and Admin routes use lazy loading with `loadComponent`.

## 10.4 Path parameters and query parameters

### Path parameters

- `booking-details/:pnr` — `:pnr` is read using `ActivatedRoute.paramMap`.
- `admin/trains/edit/:id` — `:id` is read with `paramMap` and parsed using `parsePositiveId`.
- `admin/trains/:id` — same pattern.

Example from `BookingDetailComponent`:

```ts
route.paramMap.pipe(takeUntilDestroyed(this.destroyRef)).subscribe((params) => {
  const pnr = params.get('pnr');
  ...
});
```

### Query parameters

- Search results `/trains?from=...&to=...&date=...` — read by `ActivatedRoute.queryParamMap`.
- Login `/login?returnUrl=...` — read by `LoginComponent` and `guestGuard`.
- Stations/classes pages `/admin/stations?trainId=...` — read with `queryParamMap`.
- Fares `/admin/fares?trainId=...` — prefill train id.

Reading search query params in `TrainResultsComponent`:

```ts
combineLatest([
  route.queryParamMap.pipe(
    map((params) => ({
      from: params.get('from'),
      to: params.get('to'),
      date: params.get('date'),
    })),
  ),
  this.reloadTrigger$.pipe(startWith(undefined)),
]).pipe(
  switchMap(([raw]) => this.resolveResults(raw)),
  takeUntilDestroyed(this.destroyRef),
).subscribe((state) => this.results.set(state));
```

## 10.5 Router directives and programmatic navigation

- `routerLink="/"`, `routerLink="/login"` in templates.
- `routerLink="/booking"` etc.
- `[routerLink]="['/booking-details', t.pnr]"` for parameterized links.
- `[queryParams]="{ returnUrl: returnToResultsUrl() }"` in train results login link.
- `routerLinkActive="is-active"` marks active navbar links.
- Programmatic:
  - `router.navigate(['/trains'], { queryParams: {...} })` in search form.
  - `router.navigateByUrl(...)` after login.
  - `router.navigate(['/booking-confirmation'])` / `['/payment']` after booking.
  - `router.navigateByUrl('/forbidden')` in interceptor.

## 10.6 Route protection and guards

### `authGuard`

File: `frontend/src/app/core/auth/auth.guard.ts:15-25`

```ts
export const authGuard: CanActivateFn = (_route, state) => {
  const auth = inject(AuthService);
  const router = inject(Router);

  if (auth.getToken() !== null && auth.isAuthenticated()) {
    return true;
  }

  const returnUrl = sanitizeReturnUrl(state.url);
  return router.createUrlTree(['/login'], returnUrl !== null ? { queryParams: { returnUrl } } : {});
};
```

- Valid non-expired token + authenticated user -> `true`.
- Otherwise redirects to `/login` with sanitized `returnUrl`.
- `sanitizeReturnUrl` rejects external URLs, `//`, backslashes, `/login`, `/register` to prevent open redirects.

### `roleGuard`

File: `frontend/src/app/core/auth/role.guard.ts:12-37`

```ts
export const roleGuard: CanActivateFn = (route, state) => {
  const auth = inject(AuthService);
  const router = inject(Router);

  const token = auth.getToken();
  const user = auth.currentUser();
  if (token === null || user === null) {
    const returnUrl = sanitizeReturnUrl(state.url);
    return router.createUrlTree(['/login'], returnUrl !== null ? { queryParams: { returnUrl } } : {});
  }

  const requiredRoles = readRequiredRoles(route.data);
  if (requiredRoles.length === 0 || requiredRoles.includes(user.role)) {
    return true;
  }

  return router.createUrlTree(['/forbidden']);
};
```

- Reads `route.data['roles']`.
- No roles listed -> allows authenticated user.
- Role matches -> `true`.
- Wrong role -> `/forbidden`.

### `guestGuard`

File: `frontend/src/app/core/auth/guest.guard.ts:11-30`

- Anonymous user can visit `/login` and `/register`.
- Already authenticated user is redirected away:
  - safe role-allowed `returnUrl` if provided
  - otherwise Admin -> `/admin/dashboard`
  - otherwise Passenger -> `/`
- `isReturnUrlAllowedForRole(returnUrl, role)` in `auth.guard.ts:50-58` blocks Passenger from `/admin...` and blocks Admin from Passenger-only prefixes (`/booking`, `/payment`, `/booking-confirmation`, `/my-bookings`, `/booking-details`).

## 10.7 Actual protected routes

- Passenger protected: `/booking`, `/payment`, `/booking-confirmation`, `/my-bookings`, `/booking-details/:pnr`.
- Admin protected: `/admin/dashboard`, `/admin/trains`, `/admin/trains/add`, `/admin/trains/edit/:id`, `/admin/trains/:id`, `/admin/stations`, `/admin/classes`, `/admin/fares`, `/admin/availability-check`.

Both guard types are attached (`canActivate: [authGuard, roleGuard]`) with role data.

## 10.8 Behavior scenarios

| Scenario | What happens |
|---|---|
| Anonymous opens `/admin/dashboard` | `authGuard` sees no valid token -> redirects `/login?returnUrl=/admin/dashboard` |
| Passenger opens `/admin/dashboard` | `authGuard` passes (logged in); `roleGuard` sees role `Passenger`, required `Admin` -> `/forbidden` |
| Admin opens `/booking` (Passenger-only) | `authGuard` passes; `roleGuard` sees role `Admin`, required `Passenger` -> `/forbidden` |
| Admin opens `/payment` or `/my-bookings` | Same: `/forbidden` because route requires `Passenger` and Admin is not allowed by `roleGuard` |
| Valid Passenger login | After login navigate to permitted `returnUrl` else `/` |
| Valid Admin login | After login navigate to permitted `returnUrl` else `/admin/dashboard` |
| Authenticated user opens `/login` | `guestGuard` redirects to role home or safe returnUrl |
| Expired token opens protected route | `guestGuard`/`authGuard` sees invalid via `getToken()` and redirects to `/login`; session cleared |
| Backend returns 401 during API call | Interceptor logs out and navigates `/login?returnUrl=...` |
| Backend returns 403 during API call | Interceptor navigates `/forbidden` |

## 10.9 Authentication vs Authorization

- **Authentication** = "Who are you?" — Login verifies email/password and issues JWT.
- **Authorization** = "What are you allowed to do?" — Role (`Passenger` or `Admin`) and `[Authorize(Roles = ...)]` on backend, `roleGuard` on frontend.

Important: Frontend guards are for user experience and navigation. The backend `[Authorize]` checks are the real security boundary. A user could call an API directly, so every protected endpoint validates JWT on the server.

---

# PART 11 — Signals and Component Communication

## 11.1 What is a Signal?

A **Signal** is a reactive value holder. When its value changes, Angular knows which templates/computeds depend on it and updates them.

- `signal(initialValue)` creates a writable signal.
- Read with `mySignal()`.
- Update with `.set(value)` or `.update(fn)`.
- `computed(() => ...)` creates a read-only derived signal.
- `.asReadonly()` exposes a read-only view.
- `input()` / `input.required()` are signal-based component inputs.
- `effect(() => ...)` runs side effects when signals it reads change.

## 11.2 Why Signals are used

- Simple reactive state without manual subscriptions.
- Derived values update automatically (`computed`).
- Templates read `value()` clearly.
- Works well with OnPush-style updates and zoneless Angular.

## 11.3 Actual signals in this project

| File | Signals |
|---|---|
| `frontend/src/app/core/auth/auth.service.ts:26-30` | `currentUserSignal`, readonly `currentUser`, computed `isAuthenticated`, computed `role` |
| `frontend/src/app/core/services/journey-state.service.ts` | `stateSignal`, readonly `journey`; state holds search, selected train/class/count, quote, availability |
| `frontend/src/app/core/services/booking-state.service.ts` | `bookingSignal`, readonly `booking` |
| `frontend/src/app/shared/components/navbar/navbar.component.ts` | `currentUrl` (`toSignal`), computed `searchAreaActive`, `menuOpen` |
| `frontend/src/app/features/train-results/train-results.component.ts` | `results`, `rawFrom`, `rawTo`, `rawDate`, `showModifySearch`, `navigating`; several computeds |
| `frontend/src/app/features/train-results/train-result-card.component.ts` | `farePending`, `availabilityPending`, `fareError`, `availabilityError`, `detailsOpen`, `detailsLoading`, `detailsError`, `details`; computeds for class options/selected state |
| `frontend/src/app/features/booking/booking.component.ts` | `phase`, computed `busy`, `formError`, `flowError`, `fareChange`, `uncertainOutcome`; computeds `setupIssue`, `context`, `resultsUrl` |
| `frontend/src/app/features/payment/payment.component.ts` | `loadState`, `missingReason`, `loadError`, `ticket`, `train`, `payment`, `paymentError`, `confirming`, `refreshing`, `confirmError`, `uncertain`, `statusMessage`, `simulateSuccess`, `transactionRef`, `refError`; computeds for status/payable/canConfirm |
| `frontend/src/app/features/booking-confirmation/booking-confirmation.component.ts` | `loadState`, `missingReason`, `errorMessage`, `ticket`, `train`; computeds status/passengers/payment |
| `frontend/src/app/features/my-bookings/my-bookings.component.ts` | `loading`, `tickets`, `errorMessage`, `trains`, `statusFilter`, computed `filteredTickets` |
| `frontend/src/app/features/booking-detail/booking-detail.component.ts` | `pnrParam`, `loadState`, `loadError`, `ticket`, `train`, `paymentState`, `payment`, `paymentError`, `cancelPanelOpen`, `cancelling`, `cancelResult`, `cancelError`, `refreshing`, `statusError`; computeds status/isCancelled/canCancel/passengers/paymentStatus |
| Admin components | `loading`, `errorMessage`, `trains`, `submitting`, `submitAttempted`, `serverError`, `successMessage`, etc. |
| Auth/Register | `submitting`, `errorMessage`, `showPassword`; Register adds `showConfirmPassword` |
| Train search form | signal inputs + `effect()` syncing input values into the form |
| Shared components | `StatusBadgeComponent` input `status` -> computed `view`; `JourneySummaryComponent` inputs -> computed display texts; `BookingStepsComponent` input `currentStep` |

## 11.4 Signal vs RxJS Observable

| Signal | Observable |
|---|---|
| Holds a current value | Stream of values over time |
| Read synchronously with `()` | Subscribe with `subscribe` |
| `computed()` derives state | RxJS operators derive streams (`map`, `switchMap`, `forkJoin`) |
| Example: `currentUser`, `role` | Example: HTTP responses, route query param streams, `reloadTrigger$` |

This project uses both:

- Signals for component/UI state and shared app state.
- RxJS for asynchronous HTTP calls and streams (route params, reload triggers, multiple parallel requests).
- `toSignal` bridges RxJS to Signals in Navbar.

## 11.5 `signal()` example

`AuthService` lines 26–30:

```ts
private readonly currentUserSignal = signal<AuthenticatedUser | null>(null);

readonly currentUser = this.currentUserSignal.asReadonly();
readonly isAuthenticated = computed(() => this.currentUserSignal() !== null);
readonly role = computed<UserRole | null>(() => this.currentUserSignal()?.role ?? null);
```

- `currentUserSignal` is private; only `AuthService` can change it.
- Components read `currentUser()`, `isAuthenticated()`, `role()`.
- `isAuthenticated` and `role` depend on `currentUserSignal`; they recompute automatically.

Reading template (`login.component.html` / navbar):

```html
@if (authService.isAuthenticated()) { ... }
{{ authService.currentUser()?.email }}
```

Writing in service:

```ts
this.currentUserSignal.set(toAuthenticatedUser(payload));
this.currentUserSignal.set(null);
```

## 11.6 `computed()` example

`NavbarComponent`:

```ts
readonly searchAreaActive = computed(() => {
  const url = this.currentUrl();
  return url.startsWith('/search') || url.startsWith('/trains');
});
```

`MyBookingsComponent`:

```ts
readonly filteredTickets = computed(() => {
  const filter = this.statusFilter();
  const tickets = this.tickets();
  return filter === 'All' ? tickets : tickets.filter((ticket) => ticket.status === filter);
});
```

`AvailabilityCheckComponent` computed values turn API response into display percent/status.

## 11.7 `effect()` example

`TrainSearchFormComponent` lines 61–70:

```ts
constructor() {
  effect(() => {
    const from = this.initialFrom();
    const to = this.initialTo();
    const journeyDate = this.initialDate();
    this.searchForm.setValue({ from, to, journeyDate }, { emitEvent: false });
    this.searchForm.markAsPristine();
    this.searchForm.markAsUntouched();
  });
}
```

- Reads three signal inputs.
- When inputs change, updates the Reactive Form controls.
- `{ emitEvent: false }` avoids extra value change events.
- Marks form pristine/untouched so validation messages do not appear immediately on programmatic populate.

## 11.8 Component communication used in this project

### Parent -> Child: signal inputs (`input()` / `input.required()`)

Example `TrainResultCardComponent`:

```ts
readonly train = input.required<TrainSearchItem>();
readonly from = input.required<string>();
readonly to = input.required<string>();
readonly journeyDate = input.required<string>();
```

Parent template:

```html
<app-train-result-card
  [train]="train"
  [from]="criteria.from"
  [to]="criteria.to"
  [journeyDate]="criteria.journeyDate"
/>
```

Other input examples:

- `TrainSearchFormComponent`: `initialFrom`, `initialTo`, `initialDate`, `heading`, `subheading`.
- `JourneySummaryComponent`: `heading`, `fromStation`, `toStation`, `journeyDate`, `classCode`, `passengerCount`, `trainNo`, `trainName`, `farePerPassenger`, `totalFare`, `availability`.
- `StatusBadgeComponent`: `status`.
- `BookingStepsComponent`: `currentStep`.

### Child -> Parent: not used

- **No `@Output()` decorators.**
- **No `EventEmitter`.**
- **No `output()` function.**
- Child components do not emit events to parents.

### Sharing state between unrelated pages: services with signals

This is the main cross-page communication approach:

1. `JourneyStateService`
   - Stores selected search criteria, train, class, passenger count, fare quote, availability.
   - Persisted in `sessionStorage` under `railconnect.journey.state`.
   - Used by TrainResults, TrainResultCard, Booking, TrainSearchForm (via results URLs).
   - Methods include `syncSearch`, `selectClassForTrain`, `setPassengerCount`, `setFareQuote`, `setAvailability`, `clearJourney`, `syncTrainIds`, `handleSignedIn`, `handleSignedOut`.

2. `BookingStateService`
   - Stores pending/active booking: PNR, paymentId, amount, bookingStatus, paymentStatus.
   - Persisted in `sessionStorage` under `railconnect.booking.state`.
   - Used by Booking, Payment, BookingConfirmation, MyBookings, BookingDetail.
   - Methods include `setPendingBooking`, `updateStatus`, `clearBooking`, `handleSignedIn`, `handleSignedOut`.

3. `AuthService`
   - Shares login state with Navbar, Footer, AdminSidebar, guards, interceptor, and pages.

### Parent -> Child content projection

`AdminLayoutComponent` uses `<ng-content />` to render whichever admin page wraps itself in `<app-admin-layout>...</app-admin-layout>`.

### Navigation as communication

Pages pass data via route params/query params:

- Search form -> `/trains?from=...&to=...&date=...`
- Train results -> `/booking`
- Booking -> `/payment` or `/booking-confirmation`
- My Bookings -> `/booking-details/:pnr`
- Admin pages pass `?trainId=...` in query params.

### `@Input` decorator / `@ViewChild` / template reference variables

- Old `@Input()` decorator: **not used**; modern `input()` used everywhere.
- `@Output()`, `EventEmitter`, `output()`: **not used**.
- `@ViewChild`, `@ContentChild`: **not used**.
- Shared service with signals is the actual cross-component communication.

---

# PART 12 — Other Important Angular Concepts

## 12.1 Angular vs AngularJS

| Angular (2+) | AngularJS (1.x) |
|---|---|
| TypeScript-first | JavaScript |
| Component-based | Controller + `$scope` |
| Standalone components / modules | Directives + controllers |
| RxJS, Signals, `HttpClient` | `$http`, digest cycle |
| `@Component`, `@Injectable` | `angular.module`, `.controller`, `.service` |
| CLI build | Script includes |
| This project uses Angular 22 | AngularJS is not used |

## 12.2 Standalone Angular application

- No NgModules.
- `bootstrapApplication(AppComponent, appConfig)` in `frontend/src/main.ts`.
- `appConfig` in `frontend/src/app/app.config.ts` registers:
  - `provideBrowserGlobalErrorListeners()`
  - `provideRouter(routes)`
  - `provideHttpClient(withInterceptors([authInterceptor]))`
- Each component imports exactly what its template needs (`ReactiveFormsModule`, `RouterLink`, child components, etc.).

## 12.3 Entry files

| File | Purpose |
|---|---|
| `frontend/src/main.ts` | Starts Angular app with `AppComponent` and `appConfig` |
| `frontend/src/index.html` | Page host with `<app-root>` |
| `frontend/src/styles.css` | Global CSS variables, reset, shared layout/button/badge styles, responsive rules, print styles |
| `frontend/src/app/app.component.*` | App shell |
| `frontend/src/app/app.config.ts` | Providers |
| `frontend/src/app/app.routes.ts` | Routes |

## 12.4 Dependency Injection summary

- Services and guards use `inject(Service)`.
- Components use `inject(...)` for `FormBuilder`, `HttpClient`-wrapped API services, `Router`, `ActivatedRoute`, `DestroyRef`, state services.
- `@Injectable({ providedIn: 'root' })` creates singleton services.
- Functional guards and interceptor use `inject()` inside their functions.

## 12.5 Component lifecycle hooks

Traditional hooks such as `ngOnInit`, `ngOnChanges`, `ngAfterViewInit`, `ngOnDestroy` are **not defined** in this project's components.

Actual approaches used:

- **Initialization:** constructor calls load methods or subscribes to route observables. Example: `BookingComponent` constructor builds passenger form array from journey state; `MyBookingsComponent` constructor calls `loadBookings()`.
- **Cleanup:** `DestroyRef` with `onDestroy`:
  ```ts
  this.destroyRef.onDestroy(() => { ... });
  ```
  Used in `TrainResultCardComponent` to reset/unsubscribe fare/availability/details requests.
- **Automatic subscription cleanup:** `takeUntilDestroyed(this.destroyRef)` on RxJS pipelines.
- **Signal reactions:** `effect()` in `TrainSearchFormComponent`.
- **Keyboard event listener:** `@HostListener('document:keydown.escape')` in `NavbarComponent`.

So lifecycle knowledge is still useful, but in this codebase cleanup is done with `takeUntilDestroyed` and `DestroyRef`.

## 12.6 Change detection

Concept:

- Angular checks component views for changes and updates the DOM.
- Zone.js traditionally triggered change detection after async events.
- Signals let Angular track dependencies precisely.

Actual project facts:

- `frontend/package.json` does **not** list `zone.js`.
- `frontend/src/app/app.config.ts` does not configure `provideZoneChangeDetection`.
- Data changes are driven by signals (`.set`/`.update`), RxJS subscriptions updating signals, and template bindings.
- Components do not define `ChangeDetectionStrategy` manually (default used).
- Timers/intervals are not used for UI polling; HTTP calls return Observables and update signals.

## 12.7 Local storage vs session storage

- **sessionStorage used:**
  - Token key: `railconnect.auth.token` (`AuthService` line 17).
  - Journey state key: `railconnect.journey.state` (`JourneyStateService`).
  - Booking state key: `railconnect.booking.state` (`BookingStateService`).
- Values persist across page refresh in the same tab, and are cleared when the tab/session ends.
- Storage access is wrapped in `try/catch` because restricted browser modes can block storage.
- **localStorage is not used anywhere.**

## 12.8 JWT token decoding in the browser

File: `frontend/src/app/core/auth/auth.service.ts:151-221`

Function `decodeJwtPayload(token)`:

1. Splits token by `.` into 3 parts.
2. Takes payload part `parts[1]`.
3. Converts Base64URL characters `-` and `_` to `+` and `/`.
4. Adds padding.
5. Decodes with `atob`.
6. Converts binary string to bytes and decodes UTF-8 with `TextDecoder`.
7. Parses JSON.
8. `parseJwtPayload` validates:
   - `UserId` positive integer (number or numeric string)
   - `Email` non-empty string
   - `Role` is `Passenger` or `Admin`
   - `exp` finite number

Important comment in source:

> Decodes the payload segment of a JWT for UI state only. This does not verify the signature; the backend remains authoritative.

Expiry:

```ts
function isExpired(expSeconds: number): boolean {
  return Date.now() >= expSeconds * 1000;
}
```

`exp` is in seconds; JavaScript `Date.now()` is milliseconds.

Backend creates JWT claims in `PassengerService/Helpers/SecurityHelper.cs`:

```csharp
new Claim("UserId", passenger.UserId.ToString()),
new Claim("Email", passenger.Email),
new Claim("Role", passenger.Role),
```

Token signing uses `HmacSha256`; signing key comes from configuration.

## 12.9 CORS

- No explicit `AddCors`/`UseCors` configuration was found in backend `Program.cs` files.
- Browser requests go to the Angular dev server origin `http://localhost:4200`.
- Angular dev server proxy forwards `/gateway` to `http://localhost:5000` server-side.
- So the browser sees a same-origin request during development.
- For production, the Angular app and gateway would normally be served behind the same origin or CORS would need to be configured. That production setup is not present in this repository.

## 12.10 Environment configuration

File: `frontend/src/environments/environment.ts`:

```ts
export const environment = {
  production: false,
  apiBaseUrl: '/gateway',
} as const;
```

All API services import `environment` and build URLs from `environment.apiBaseUrl`. This keeps the base URL in one place.

Backend configuration comes from each service's `appsettings.json` and can be overridden by user-secrets/environment variables:

- Connection string names: `PassengerDB`, `TrainDB`, `ReservationDB`, `PaymentDB`.
- `Jwt:*` settings.
- `ServiceUrls:*` for internal service-to-service calls.
- `InternalAuth:ServiceKey` for payment callback verification.
- `Admin:*` for admin seeder.
- `Smtp:*` for booking emails.

> Values such as JWT keys, admin credentials and service keys are not repeated in this guide. Use the configured secrets in your environment.

## 12.11 TypeScript interfaces / models

Models are in `frontend/src/app/core/models/`.

Examples:

```ts
export type UserRole = 'Passenger' | 'Admin';

export interface JwtPayload {
  UserId: string;
  Email: string;
  Role: UserRole;
  exp: number;
}
```

- Interfaces describe the shape of JSON data and component inputs.
- They are erased at compile time; they do not create runtime objects.
- `HttpClient<T>` uses them only for type checking.

### Interface vs class

| Interface | Class |
|---|---|
| Type-only contract | Runtime object with constructor/methods |
| No implementation code | Can have fields, methods, constructor |
| Erased at runtime | Exists at runtime |
| Used for DTOs/models in this frontend | Used in backend C#, or TS services/components |

Angular components and services are TypeScript **classes** because Angular instantiates them and injects dependencies.

---

# PART 13 — Complete Project Demonstration

## 13.1 passenger flow — step by step

### Step 1: Homepage

- URL: `/`
- Component: `HomeComponent` (`frontend/src/app/features/home/home.component.ts`)
- Template: `frontend/src/app/features/home/home.component.html`
- Shows hero, search section with `<app-train-search-form heading="Find your next train" ... />`, feature cards.
- Angular service: none for this page.
- Backend/DB: none.

### Step 2: Search trains

- User enters From, To, Journey Date in `TrainSearchFormComponent`.
- Form validated in `train-search-form.component.ts:38-59`.
- Submit navigates to `/trains?from=...&to=...&date=...`.
- Component HTML: `frontend/src/app/shared/components/train-search-form/train-search-form.component.html`.
- API service: none yet; navigation passes query params.

### Step 3: Results page loads trains

- URL: `/trains?from=...&to=...&date=...`
- Component: `TrainResultsComponent` (`frontend/src/app/features/train-results/train-results.component.ts`)
- Template: `train-results.component.html`
- Reads query params, validates with `validateSearchCriteria` (`core/utils/search-criteria.util.ts`).
- Calls `journeyState.syncSearch(criteria)`.
- Calls `TrainApiService.searchTrains(from, to, date)`.
- HTTP: `GET /gateway/train/search?from=...&to=...&date=...`
- Backend:
  - Gateway route `train` -> `TrainManagementService`
  - `TrainsController.Search`
  - `TrainService.Search` (`TrainService.cs` lines 198–267)
  - `TrainRepo.GetTrainsWithSchedule` + `GetSeats`
  - `TrainDbContext` tables: Trains, Stations, TrainClasses, Availabilities
- Response: `{ trains: TrainSearchItem[] }`, each train has seats per class.
- UI renders one `<app-train-result-card>` per train via `@for`.

### Step 4: Select train and class

- Component: `TrainResultCardComponent` (`frontend/src/app/features/train-results/train-result-card.component.ts`)
- Template: `train-result-card.component.html`
- Each class is a button in `@for (option of classOptions(); track option.classCode)`.
- Click calls `selectClass(option.classCode)`.
- For Admin, class selection is disabled and an admin note is shown.
- Stores selection in `JourneyStateService.selectClassForTrain(...)`.
- Passenger count select (1–6) calls `onPassengerCountChange(...)` -> `journeyState.setPassengerCount(...)`.
- No backend call for selection.

### Step 5: Check fare

- Button "Check fare" in `train-result-card.component.html`.
- Method `checkFare()` in `train-result-card.component.ts`.
- Requires selected class. Anonymous users see a login notice instead.
- API: `TrainApiService.getFareQuote({ trainId, class, fromStation, toStation })`
- HTTP: `POST /gateway/fare/quote`
- Backend:
  - `FareController.GetQuote` with `[Authorize]`
  - `TrainService.GetQuote` (lines 321–348)
  - `TrainRepo.GetFare` / `GetTrain`
  - `TrainDB`
- Formula: distance between stations × base fare × class multiplier, rounded to 2 decimals.
- Response stored by `journeyState.setFareQuote(quote, passengerCount)`.
- UI shows fare breakdown in side panel.

### Step 6: Check seat availability

- Button "Check seat availability".
- Method `checkAvailability()` in `train-result-card.component.ts`.
- API: `TrainApiService.checkSeatAvailability({ trainId, class, journeyDate, seatCount })`
- HTTP: `POST /gateway/seats/check`
- Backend:
  - `SeatsController.CheckSeats` (public)
  - `TrainService.CheckSeats` / `ValidateSeatRequest` / `GetOrCreateAvailability`
  - `TrainRepo.GetSeats` / Add availability row
  - `TrainDB` `Availabilities` table
- Response stored by `journeyState.setAvailability(...)`.
- UI shows available seats and warnings for zero or low availability.

### Step 7: Passenger details page

- URL: `/booking` (protected: Passenger only)
- Guards: `authGuard`, `roleGuard` with `data: { roles: ['Passenger'] }`
- Component: `BookingComponent` (`frontend/src/app/features/booking/booking.component.ts`)
- Template: `booking.component.html`
- Reads journey from `JourneyStateService`.
- `setupIssue` computed checks completeness; if missing selection, shows a state card with link back to search/results.
- Builds passenger `FormArray` with one row per selected passenger.
- Aside uses `JourneySummaryComponent`.
- No backend call on page load; form validation is local.

### Step 8: Create booking

- User clicks "Continue to Payment".
- `BookingComponent.onSubmit()` validates passengers.
- `revalidateAndBook(context)` calls `forkJoin`:
  - `POST /gateway/fare/quote`
  - `POST /gateway/seats/check`
- If seats insufficient or fare changed, handles accordingly.
- `createReservation(context)` builds `BookRequest` and calls `ReservationApiService.bookTicket(request)`.
- HTTP: `POST /gateway/reservation/book` with Bearer token.
- Backend:
  - Gateway route `reservation` -> `ReservationService`
  - `TicketsController.BookTicket` (`[Authorize(Roles = "Passenger")]`)
  - `TicketService.BookTicket` (`ReservationService/Services/TicketService.cs` lines 54–173)
    - Validates request.
    - Calls TrainManagement via `TrainClient.GetTrain`, `GetQuote`, `ReduceSeats` (direct HTTP to 5002, forwarding Authorization).
    - Generates PNR with `GeneratePnr()`: `"PNR" + timestamp`.
    - Assigns seat numbers with `AssignSeats` under `SeatAssignmentLock`.
    - Saves `Booking` (`PendingPayment`) and `BookingPassenger` rows in `ReservationDB`.
    - Calls `PaymentClient.Initiate` -> PaymentService `POST /api/payments/initiate`.
    - PaymentService creates `Payment` (`Pending`) in `PaymentDB`.
    - Sends confirmation email best-effort (`EmailSender`).
  - Response: `BookResult { message, pnr, amount, status, paymentId, seats }`.
- Frontend stores pending booking in `BookingStateService`.
- Clears journey state.
- Navigates to `/payment` (normally status `PendingPayment`) or `/booking-confirmation` if status is already `Confirmed`.
- `app-journey-summary` uses selected journey; component template shows step 1.

### Step 9: Simulated payment

- URL: `/payment` (protected Passenger)
- Component: `PaymentComponent` (`frontend/src/app/features/payment/payment.component.ts`)
- Template: `payment.component.html`
- On load:
  - Reads stored booking from `BookingStateService`.
  - Calls `ReservationApiService.getMyBookings()` to load ticket.
  - Calls `PaymentApiService.getPayment(paymentId)` for payment status.
  - Calls `TrainApiService.getTrain(trainId)` for journey details.
- UI shows PNR, booking status badge, payment ID, payment status badge, payable amount.
- Simulated controls:
  - Radio buttons set `simulateSuccess` true/false.
  - Optional transaction reference input, max 40 chars, validated on input.
- `canConfirm` computed ensures ticket is `PendingPayment`, stored booking is not confirmed, payment is absent or `Pending`, and not busy.
- Click "Confirm payment" -> `confirmPayment()`:
  - Builds `ConfirmRequest { paymentId, isSuccess, transactionRef? }`.
  - Calls `PaymentApiService.confirmPayment(request)`.
  - HTTP: `POST /gateway/payment/confirm`.
  - Backend:
    - `PaymentsController.Confirm` (`[Authorize(Roles = "Passenger")]`)
    - `PaymentService.Confirm` (lines 76–120):
      - Validates PaymentId, payment exists, ownership through ReservationService `GET /internal/bookings/{bookingId}/owner`.
      - Requires payment status `Pending`.
      - Sets `Success` or `Failed`, saves `TransactionRef`.
      - Calls ReservationService `POST /api/tickets/payment-update` with Authorization + `X-Service-Key`.
    - `TicketsController.UpdatePayment` validates service key.
    - `TicketService.UpdatePayment`:
      - On `Success`: only `PendingPayment` can become `Confirmed`; saves; sends email.
      - On `Failed`: only `PendingPayment` can become `PaymentFailed`; restores seats via TrainManagement `POST /api/seats/restore`; sends email.
    - Returns `ConfirmResult { message, paymentId, status, bookingStatus }`.
- Frontend `applyConfirmResult` updates ticket status, payment display, and `BookingStateService`.
  - If payment `Success` and booking `Confirmed`: navigates `/booking-confirmation`.
  - If `Failed` or `PaymentFailed`: shows failed state.
  - If payment `Success` but booking not confirmed: shows warning.
- "Refresh status" button calls `forkJoin` of `getMyBookings` and `getPayment` to reconcile.

### Step 10: Booking confirmation

- URL: `/booking-confirmation` (protected Passenger)
- Component: `BookingConfirmationComponent`
- Template: `booking-confirmation.component.html`
- Loads:
  - `getMyBookings()` to find owned ticket.
  - `getTicketByPnr(pnr)` to refresh ticket.
  - `getTrain(trainId)` for train details.
- Shows booking steps step 3, status banner, ticket with PNR, journey summary, passenger table with name/age/seat number.
- Actions:
  - View My Bookings `/my-bookings`
  - View Booking Details `/booking-details/:pnr`
  - Search Another Train `/search`
  - Print Ticket (`window.print()`, print styles in `styles.css`)

### Step 11: My Bookings

- URL: `/my-bookings` (protected Passenger)
- Component: `MyBookingsComponent`
- Template: `my-bookings.component.html`
- Calls `getMyBookings()` -> backend `TicketsController.GetMyTickets` -> `TicketService.GetMyTickets` -> `BookingRepo.GetByUser`.
- Caches train details via `getTrain(trainId)`.
- Status filter dropdown: All, Confirmed, PendingPayment, PaymentFailed, Cancelled.
- `filteredTickets` computed filters list.
- Each card shows PNR, status badge, train, date, route, class, passengers, total fare.
- "Continue payment" link is shown only when `canContinuePayment(ticket)` is true (stored booking matches PNR, status PendingPayment, stored paymentId > 0, stored payment status null/Pending).
- Recovery note shown when a PendingPayment ticket has no recoverable local payment context.

### Step 12: Booking details

- URL: `/booking-details/:pnr` (protected Passenger)
- Component: `BookingDetailComponent`
- Template: `booking-detail.component.html`
- Reads `:pnr` from `paramMap`.
- Validates PNR with `PNR_PATTERN` (`isValidPnr`).
- Calls `getMyBookings()` and `findOwnedTicket` to ensure the logged-in passenger owns the PNR.
- Calls `getTicketByPnr`, `getTrain`, and if stored context has payment id, `getPayment`.
- Shows:
  - PNR, booking status badge, booking id.
  - Journey summary.
  - Passenger table name/age/seat.
  - Payment section: loading/error/ready; payment ID, status badge, amount, transaction ref; refund note when Refunded or cancelled.
  - Manage booking: cancel panel, refresh status, back to My Bookings.

### Step 13: Cancel booking

- Only when `canCancel()` is true: status `Confirmed`, `PendingPayment`, or `PaymentFailed`.
- User clicks "Cancel booking", confirmation panel opens, clicks "Confirm Cancellation".
- `confirmCancellation()` calls `ReservationApiService.cancelTicket({ pnr })`.
- HTTP: `POST /gateway/reservation/cancel` with Bearer token.
- Backend:
  - `TicketsController.CancelTicket` (`[Authorize(Roles = "Passenger")]`)
  - `TicketService.CancelTicket` (lines 194–250):
    - Validates PNR and user id.
    - Booking not found or owned by another user -> 404.
    - Already Cancelled -> 409.
    - `Confirmed`: calls `PaymentClient.Refund` -> PaymentService `Refund` changes `Success` -> `Refunded`; then restores seats strictly.
    - `PendingPayment`: restores seats strictly.
    - `PaymentFailed`: does not restore seats again (failure path already restored them).
    - Sets booking status `Cancelled`, saves, sends cancellation email safe.
- Response `CancelResult { message, pnr, status }`.
- Frontend updates ticket status, booking state, refreshes ticket/payment.
- On status 0 network error, marks uncertain and offers refresh.

## 13.2 Admin flow — step by step

### Admin login

- Admin visits `/login` (or seeded Admin account logs in).
- Backend `AccountService.Login` verifies credentials; `Role` is `Admin` from `Passenger` table.
- Frontend `LoginComponent.resolvePostLoginUrl('Admin')` returns `/admin/dashboard` if no allowed returnUrl.
- Navbar shows Admin Dashboard link for role Admin.

### Admin dashboard

- URL: `/admin/dashboard`
- Component: `AdminDashboardComponent` (`frontend/src/app/features/admin/dashboard/admin-dashboard.component.ts`)
- Calls `TrainApiService.getTrains()`.
- Shows total trains and quick actions.
- Template: `admin-dashboard.component.html`.
- Admin layout uses `AdminLayoutComponent` + `AdminSidebarComponent`.

### Manage trains (list, search, delete)

- URL: `/admin/trains`
- Component: `TrainListComponent` (`frontend/src/app/features/admin/trains/train-list.component.ts`)
- Template: `train-list.component.html`
- Loads `getTrains()`.
- `filteredTrains` computed filters by `trainNo` or `name`.
- Delete:
  - `requestDelete(train)` opens confirmation.
  - `confirmDelete()` calls `TrainApiService.deleteTrain(trainId)`.
  - Backend `TrainsController.DeleteTrain` `[Authorize(Roles = "Admin")]`.
  - `TrainService.DeleteTrain` calls `ReservationClient.HasBookingsForTrain` -> ReservationService internal endpoint `GET /internal/trains/{trainId}/bookings/exists`.
  - If reservations exist -> `409 "Train has bookings and cannot be deleted."`.
  - If ReservationService unavailable -> `500` with clear message.
  - Otherwise deletes train (cascade removes stations/classes/fares/availability).
- Success message shown; uncertain network outcome handled.

### Add train

- URL: `/admin/trains/add`
- Component: `TrainFormComponent` (mode `'add'`)
- Template: `train-form.component.html`
- Form fields and validators listed in Part 7.
- Submit calls `TrainApiService.addTrain(request)`.
- HTTP: `POST /gateway/train` -> `TrainsController.AddTrain` -> `TrainService.AddTrain`.
- Returns `{ message: "Train added", trainId }`.
- Frontend shows success and resets form.

### Edit train

- URL: `/admin/trains/edit/:id`
- Same `TrainFormComponent` (mode `'edit'`).
- Reads `:id` via `parsePositiveId`; invalid id shows invalid state.
- Loads train with `getTrain(id)` and populates form (`toDateTimeLocalValue`, parsed run days).
- Submit calls `TrainApiService.updateTrain(id, request)`.
- HTTP: `PUT /gateway/train/{id}` -> `TrainService.UpdateTrain`.
- After update, calls `refreshAfterUpdate(id)` (`getTrain`) to show fresh data.

### Train details

- URL: `/admin/trains/:id`
- Component: `TrainDetailsComponent`
- Loads `getTrain(id)`.
- Shows stations sorted by stop number, classes sorted by class code, total configured seats.
- Template: `train-details.component.html`.

### Manage stations

- URL: `/admin/stations?trainId=...`
- Component: `StationManagementComponent`
- Template: `station-management.component.html`
- Loads train list via `getTrains()`.
- Reads `trainId` query param; selecting a train updates query params with `replaceUrl`.
- Loads selected train with `getTrain(trainId)` to show stations.
- Add station: `stationForm` -> `TrainApiService.addStation(trainId, request)` -> `POST /gateway/train/{trainId}/stations` -> `TrainService.AddStation`.
- Edit station: `openEditForm(station)` fills form; submit calls `updateStation(trainId, stationId, request)` -> `PUT /gateway/train/{trainId}/stations/{stationId}` -> `TrainService.UpdateStation`.
- Backend validates station rules and returns `ApiException` messages.
- Note: there is no station delete endpoint in the backend/UI.

### Manage classes

- URL: `/admin/classes?trainId=...`
- Component: `ClassManagementComponent`
- Template: `class-management.component.html`
- Select train, load `getTrain`.
- Shows classes sorted by code and total configured seats.
- Add class form:
  - `classCode` using `supportedClassCodeValidator`.
  - `seatCapacity` positive integer.
  - Client duplicate check.
- Submit calls `TrainApiService.addClass(trainId, request)` -> `POST /gateway/train/{trainId}/classes` -> `TrainService.AddClass`.
- Note: only add is implemented; no class update/delete endpoints in this project.

### Manage fares

- URL: `/admin/fares`
- Component: `FareManagementComponent`
- Template: `fare-management.component.html`
- Loads train list via `getTrains`.
- Optional `?trainId=` query param prefills train.
- Selecting train/class calls `getTrain(trainId)` to populate class options.
- Add fare form:
  - `trainId`, `classCode`, `baseFare`, `classMultiplier`.
  - Calls `TrainApiService.addFare(FareRequest)` -> `POST /gateway/fare` -> `FareController.AddFare` -> `TrainService.AddFare`.
- Update fare form:
  - Includes `fareId`, train, class, base fare, multiplier.
  - "Use created fare" helper copies newly created fare into update form.
  - Calls `TrainApiService.updateFare(fareId, request)` -> `PUT /gateway/fare/{fareId}` -> `TrainService.UpdateFare`.

### Check availability

- URL: `/admin/availability-check`
- Component: `AvailabilityCheckComponent`
- Template: `availability-check.component.html`
- Loads trains via `getTrains()`.
- On train change, calls `getTrain(trainId)` to get classes.
- Form fields: train, class, journey date, seat count (1–6).
- Client checks train runs on selected date using `trainRunsOnDate`.
- Submit calls `TrainApiService.checkSeatAvailability(request)` -> `POST /gateway/seats/check` -> `SeatsController.CheckSeats` -> `TrainService.CheckSeats`.
- Shows total seats, available seats, percent, status label (success/warning/error).
- The seats/check endpoint is public in backend, but this screen is inside protected Admin routes and uses the Admin layout.

## 13.3 Key backend transaction flow diagram (booking + payment)

```text
Angular BookingComponent
  POST /gateway/reservation/book
    -> ReservationService.TicketService.BookTicket
       -> TrainManagementService GET /api/trains/{id}        (check train)
       -> TrainManagementService POST /api/fares/quote       (price)
       -> TrainManagementService POST /api/seats/reduce      (hold seats)
       -> Save Booking(PendingPayment) + BookingPassenger    (ReservationDB)
       -> PaymentService POST /api/payments/initiate         (Payment Pending)
       <- BookResult { pnr, paymentId, amount, seats }

Angular PaymentComponent
  POST /gateway/payment/confirm
    -> PaymentService.Confirm
       -> ReservationService GET /internal/bookings/{id}/owner (ownership)
       -> update Payment Success/Failed (PaymentDB)
       -> ReservationService POST /api/tickets/payment-update (X-Service-Key)
          -> TicketService.UpdatePayment
             Success: Booking -> Confirmed
             Failed:  Booking -> PaymentFailed + TrainManagement POST /api/seats/restore
       <- ConfirmResult { paymentStatus, bookingStatus }

Angular BookingDetailComponent (cancel)
  POST /gateway/reservation/cancel
    -> TicketService.CancelTicket
       Confirmed: PaymentService POST /api/payments/refund (Success->Refunded)
                  + TrainManagement POST /api/seats/restore
       PendingPayment: TrainManagement POST /api/seats/restore
       PaymentFailed: no extra restore
       Booking -> Cancelled
```

---

# PART 14 — Additional Evaluation Questions (with simple and project-specific answers)

### 1. Why did you choose Angular for this project?

- **Simple answer:** Angular gives a full framework for components, routing, forms, HTTP and dependency injection in one package.
- **In this project:** It uses standalone `AppComponent`, `app.routes.ts` routes, Reactive Forms for every form, `HttpClient` with `authInterceptor`, and `AuthService`/`JourneyStateService`/`BookingStateService`.

### 2. Why did you use standalone components?

- **Simple answer:** Standalone components declare their own imports instead of belonging to an NgModule, so the app is simpler and lazy loading is easy.
- **In this project:** There is no `NgModule`; components list `imports: [ReactiveFormsModule, RouterLink]`; `bootstrapApplication(AppComponent, appConfig)` starts the app; Admin/Passenger routes use `loadComponent`.

### 3. Why did you create Angular services?

- **Simple answer:** Services keep API code and shared state out of components and are shared through dependency injection.
- **In this project:** `TrainApiService`, `ReservationApiService`, `PaymentApiService`, `AuthService`, `JourneyStateService`, `BookingStateService`.

### 4. Why did you use interceptors?

- **Simple answer:** To attach the JWT to every protected request and handle 401/403 globally in one place.
- **In this project:** `frontend/src/app/core/auth/auth.interceptor.ts` skips login/register, clones requests with `Authorization: Bearer`, and routes 401 to login and 403 to `/forbidden`. Registered in `app.config.ts` via `provideHttpClient(withInterceptors([authInterceptor]))`.

### 5. Why did you use route guards?

- **Simple answer:** To stop unauthorized users from opening pages they are not allowed to see.
- **In this project:** `authGuard` checks valid session; `roleGuard` checks `data.roles`; `guestGuard` keeps logged-in users away from login/register. Example: `/admin/dashboard` uses `[authGuard, roleGuard]` with `roles: ['Admin']`.

### 6. Why did you use Reactive Forms instead of template-driven forms?

- **Simple answer:** Reactive Forms are explicit in TypeScript and work well for complex validation and dynamic fields.
- **In this project:** Registration uses group validator `passwordsMatchValidator`; search uses `stationsDifferentValidator`; booking uses `FormArray` of passengers with custom `passengerAgeValidator`; admin train form uses `atLeastOneRunDayValidator` and `fieldsDifferentValidator`. No `ngModel` or `FormsModule`.

### 7. Why did you write custom validators?

- **Simple answer:** Built-in validators do not cover business rules like password match, route difference or run days.
- **In this project:** `form-validators.util.ts` has `trimmedEmailValidator`, `strongPasswordValidator`, `passwordsMatchValidator`, `stationsDifferentValidator`, etc. Booking also defines `passengerAgeValidator` in `booking.component.ts`.

### 8. Why did you use Signals?

- **Simple answer:** Signals give simple reactive state and automatic derived values.
- **In this project:** `AuthService` has `currentUserSignal`, computed `isAuthenticated`/`role`; components use signals for loading/error/status and computeds like `filteredTickets`, `canContinuePayment`, `setupIssue`, `canConfirm`.

### 9. Why did you use RxJS if Signals exist?

- **Simple answer:** RxJS is designed for async streams and multiple values; `HttpClient` and router events naturally produce Observables.
- **In this project:** `HttpClient` calls use `subscribe`; `TrainResultsComponent` combines route query params + reload trigger with `switchMap`/`concat`; booking uses `forkJoin` for quote+seats; navbar uses `toSignal` to bridge router events into a signal.

### 10. Why did you use `HttpClient`?

- **Simple answer:** It is Angular's built-in HTTP client with typed responses, interceptors and RxJS support.
- **In this project:** Configured in `app.config.ts`; used in `AuthService` and the three API services. All requests use relative `/gateway` URLs.

### 11. What is the frontend API base URL?

- **Simple answer:** `/gateway`.
- **In this project:** `environment.apiBaseUrl = '/gateway'`; in dev the browser calls `http://localhost:4200/gateway/...`; `proxy.conf.json` forwards to `http://localhost:5000`; YARP rewrites to microservices.

### 12. How does the JWT reach the backend?

- **Simple answer:** The browser stores the JWT and the interceptor sends it in the `Authorization: Bearer <token>` header; each service validates it.
- **In this project:** `AuthService.startSession` saves token to `sessionStorage`; `authInterceptor` adds header; YARP forwards it; each service `Program.cs` configures `AddJwtBearer`; controllers use `[Authorize]`; internal clients forward the header with `HttpClientHelpers.AddAuthorization`.

### 13. What happens when the token is expired?

- **Simple answer:** Frontend treats it as invalid, clears the session and sends the user to login; backend also returns 401.
- **In this project:** `decodeJwtPayload` + `isExpired` in `auth.service.ts`; `getToken()` clears session; guards redirect to `/login?returnUrl=...`; if a request still reaches backend, 401 triggers interceptor logout + login redirect.

### 14. How is the Admin area protected?

- **Simple answer:** Route guards check role on frontend, and `[Authorize(Roles = "Admin")]` checks role on backend.
- **In this project:** Admin routes use `canActivate: [authGuard, roleGuard]` and `data: { roles: ['Admin'] }`; Admin endpoints in `TrainsController`/`FareController` have `[Authorize(Roles = "Admin")]`; registration always creates `Passenger`; Admin is seeded by `AdminSeeder`.

### 15. How do components communicate?

- **Simple answer:** Parent to child through inputs, child to parent through outputs, unrelated components through shared services.
- **In this project:** Parent -> child uses `input()` / `input.required()` (e.g. `TrainResultCardComponent`, `JourneySummaryComponent`, `StatusBadgeComponent`). There are no `@Output`/`EventEmitter`/`output()`. Unrelated pages share `JourneyStateService` and `BookingStateService` signals. Navigation query params also pass data.

### 16. How do you handle errors in the frontend and backend?

- **Simple answer:** Backend throws business exceptions with status code and message; frontend shows the message in the page and handles auth/network errors globally.
- **In this project:** Backend `ApiException` + `ExceptionMiddleware` -> `{ message }`; frontend `getErrorMessage`; component error signals; interceptor handles 401/403; status 0 sets uncertain state in booking, payment, cancel, delete.

### 17. How does booking status change from `PendingPayment` to `Confirmed`?

- **Simple answer:** ReservationService creates booking as `PendingPayment`; after payment success, PaymentService calls ReservationService, which updates status to `Confirmed`.
- **In this project:** `TicketService.BookTicket` sets `BookingStatuses.PendingPayment`; PaymentService `Confirm` with `IsSuccess=true` updates Payment to `Success` and sends `PaymentStatus=Success` to `POST /api/tickets/payment-update`; `TicketService.UpdatePayment` sets `Confirmed` and sends email. Frontend `PaymentComponent` navigates to `/booking-confirmation`.

### 18. What happens if payment fails?

- **Simple answer:** Payment becomes `Failed`, booking becomes `PaymentFailed`, and reserved seats are restored.
- **In this project:** `PaymentService.Confirm` sets Payment `Failed`; sends `PaymentStatus=Failed`; `TicketService.UpdatePayment` sets booking `PaymentFailed` and calls `RestoreSeatsStrictAsync` -> TrainManagement `POST /api/seats/restore`. Frontend shows failed state. Cancelling a PaymentFailed booking does not restore seats again because they were already restored.

### 19. How does one Angular frontend work with multiple microservices?

- **Simple answer:** The frontend talks only to one API Gateway URL; the gateway routes each path to the right microservice.
- **In this project:** Frontend always calls `/gateway/...`; YARP has six routes (`passenger`, `train`, `fare`, `seats`, `reservation`, `payment`) to four services. Frontend does not need to know individual ports for normal user operations.

### 20. What happens on cancellation?

- **Simple answer:** Booking is marked cancelled; confirmed payments are refunded; seats are returned.
- **In this project:** `TicketService.CancelTicket` handles each status:
  - `Confirmed` -> refund (`PaymentService.Refund` to `Refunded`) + restore seats.
  - `PendingPayment` -> restore seats.
  - `PaymentFailed` -> no restore (already done).
  - Sets `Cancelled`.
  - Frontend updates status and refreshes payment/ticket.

### 21. How does the Admin delete guard work?

- **Simple answer:** Before deleting a train, train service asks reservation service whether any booking exists.
- **In this project:** `TrainService.DeleteTrain` calls `ReservationClient.HasBookingsForTrain` -> `GET /internal/trains/{trainId}/bookings/exists` with forwarded Authorization. If yes -> 409; if ReservationService unavailable -> 500 with message.

### 22. Why is the payment update callback protected by a service key?

- **Simple answer:** Only the trusted PaymentService should be able to change booking payment status.
- **In this project:** `ReservationService/Controllers/TicketsController.cs` `UpdatePayment` checks `X-Service-Key` against `InternalAuth:ServiceKey` using fixed-time comparison before calling `TicketService.UpdatePayment`; `PaymentService/Clients/ReservationClient.cs` sends that header.

---

# PART 15 — HTML, CSS and JavaScript Questions

## 15.1 HTML attribute vs DOM property

- **Attribute:** initial value written in HTML, e.g. `<input type="email" id="login-email">` (`login.component.html:46-51`).
- **Property:** current value on the DOM element object, e.g. `input.value`, `input.disabled`.
- Angular property binding `[disabled]="submitting()"` updates the DOM property.
- Angular attribute binding `[attr.aria-expanded]="menuOpen()"` sets an HTML attribute (used for ARIA attributes).
- Sometimes they share a name but are not identical; for custom elements/ARIA, attribute binding `[attr.*]` is needed.

## 15.2 `id` vs `class`

- `id` must be unique and identifies one element. Used for labels: `<label for="login-email">` and `<input id="login-email">`; also `id="main-content"` for skip link target in `app.component.html:2-4`.
- `class` groups elements for CSS styling; multiple elements can share it, e.g. `class="btn"`, `class="form-error"`, `class="card"`.

## 15.3 Input types used

- `type="text"`
- `type="email"`
- `type="password"` (switchable to `text`)
- `type="date"`
- `type="number"`
- `type="datetime-local"`
- `type="time"`
- `type="checkbox"` (run days)
- `type="radio"` (payment simulated success/failure)
- `type="submit"`, `type="button"`

## 15.4 Form elements used

- `<form>`
- `<input>`
- `<select>`
- `<button>`
- `<label>`
- `<fieldset>` and `<legend>` (passenger cards in booking form)
- `<textarea>` — not prominent in current templates.

## 15.5 `required`, `minlength`, `maxlength`

- Angular validators like `Validators.required`, `trimmedMaxLengthValidator`, `nonBlankValidator` enforce form validity in this project.
- HTML `required` is not what blocks submit because forms use `novalidate`.
- `maxlength="40"` is used on payment transaction reference input to limit typing; Angular still checks trimmed length.
- `min`, `max`, `step` are used on number/date inputs as browser hints; Angular custom validators enforce ranges.

## 15.6 `disabled` vs `readonly`

- **disabled:** input cannot be edited and is not submitted; also not focusable. Angular uses `[disabled]="submitting()"` on submit buttons, `[disabled]="isAdmin()"` on class buttons, `[disabled]="!canConfirm()"` on payment button.
- **readonly:** user cannot edit but value is still submitted and focusable. `readonly` is not a primary pattern in this project's forms; display-only data is shown in `<dl>` / `<dd>` / table cells and disabled controls are used for unavailable actions and in-flight requests.

## 15.7 Semantic HTML

Used in templates:

- `<header>`, `<nav>`, `<main>`, `<footer>`, `<section>`, `<article>`, `<aside>`, `<fieldset>`, `<legend>`, `<dl>/<dt>/<dd>` for metadata and journey facts.
- `<button>` for actions; `<a>` for navigation.
- Skip link `href="#main-content"` at `app.component.html:2` jumps to `<main id="main-content" ...>` line 4.
- ARIA attributes: `aria-label`, `aria-labelledby`, `aria-expanded`, `aria-controls`, `aria-hidden`, `aria-invalid`, `aria-describedby`, `aria-current`, `role="alert"/"status"`.

## 15.8 Flexbox

Used in `frontend/src/styles.css` and component CSS:

- `.btn` at `styles.css:243-265` uses `display: inline-flex; align-items: center; justify-content: center; gap: 0.5rem;`.
- Navbar/nav lists and action rows use flexbox.
- `.details-classes` at `styles.css:779-783` uses flex wrap.
- `.flow-main`/`.flow-aside` at `styles.css:879-893` use flex column layout for main content and side summary.

Flexbox is for one-dimensional layout (row or column).

## 15.9 CSS Grid

- `.flow-layout` at `styles.css:872-877`:

```css
display: grid;
grid-template-columns: minmax(0, 1fr) 330px;
align-items: start;
gap: 1.25rem;
```

Two-column layout: main content + 330px sticky summary aside.

- `.details-meta` at `styles.css:760-763` uses `grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));`.
- Admin layout grid uses sidebar + content columns (`styles.css:506`).
- Various card grids use `repeat(auto-fit, minmax(...))`.

Grid is for two-dimensional layout.

## 15.10 Responsive design and media queries

- `styles.css` has `@media (max-width: 1080px)` at lines 986–994: `.flow-layout` becomes one column and `.flow-aside` becomes static.
- `@media (max-width: 900px)` at line 516 adjusts admin layout.
- `@media (prefers-reduced-motion: reduce)` at line 163 respects reduced motion.
- `@media print` at line 996+ hides navbar/footer/buttons and formats the ticket for printing.
- Layout grids use `auto-fit`/`minmax` and body has `min-width: 320px` reset (`styles.css:57-79`).

## 15.11 Margin vs padding

- **Margin:** space outside the element border.
- **Padding:** space inside the element border, between border and content.
- Design tokens and components use consistent padding (cards, buttons, panels) and margins for spacing sections.

## 15.12 CSS box model

Every element has content, padding, border and margin.

`frontend/src/styles.css:58-62`:

```css
*, *::before, *::after {
  box-sizing: border-box;
}
```

With `border-box`, declared `width`/`height` includes padding and border, making layouts predictable.

## 15.13 JavaScript event handling in Angular

- Angular templates bind events with `(click)`, `(change)`, `(input)`, `(ngSubmit)`, `(submit)`.
- Example `train-search-form.component.html:46`: `(click)="swapStations()"`.
- Example `my-bookings.component.html`: `(change)="onStatusFilterChange($event)"` reads the event target value in TypeScript.
- Example `payment.component.html`: `(submit)="$event.preventDefault(); confirmPayment()"` prevents page reload.
- Navbar keyboard event uses `@HostListener('document:keydown.escape')`.

## 15.14 TypeScript

- Angular app is written in TypeScript (`frontend/package.json` TypeScript ~6.0.2).
- Types: interfaces for DTOs, classes for components/services, generic `Observable<T>`, union types (`BookingStatus`, `UserRole`, `BookingPhase`), strict TypeScript config.

## 15.15 JavaScript vs TypeScript

| JavaScript | TypeScript |
|---|---|
| Dynamically typed | Adds static types |
| Runs directly in browser | Compiled to JavaScript |
| No interfaces/generics | Interfaces, generics, access modifiers, types |
| This project's compiled output | Source written in TS (`*.ts`, `*.html`, `*.css`) |

TypeScript types disappear at runtime. Angular compiles templates and TypeScript via `@angular/build`.

---

# PART 16 — CI/CD Pipelines

## 16.1 What is CI?

**Continuous Integration** automatically runs build and tests when code changes are pushed. It catches errors early.

Typical CI steps:

1. Checkout code.
2. Install dependencies.
3. Build backend/frontend.
4. Run tests.
5. Report results/artifacts.

## 16.2 What is CD?

**Continuous Delivery / Deployment** automatically prepares or deploys tested builds.

- Continuous Delivery: build is always release-ready; deployment may need approval.
- Continuous Deployment: every passing change deploys automatically.

## 16.3 Pipeline

A **pipeline** is an automated sequence of stages and jobs.

Typical stages:

1. **Build** — compile backend (`dotnet build`) and frontend (`npm ci`, `npm run build`).
2. **Test** — backend tests (`dotnet test`) and frontend tests (`npm test`).
3. **Package** — publish artifacts (`dotnet publish`, Angular `dist/`).
4. **Deploy** — deploy services/databases/frontend to hosting.
5. **Verify** — smoke tests.

## 16.4 What is actually present in this project?

No CI/CD configuration file is present in the repository.

Checked and **not found**:

- No `.github/workflows/*.yml` GitHub Actions workflow.
- No `azure-pipelines.yml`.
- No `Jenkinsfile`.
- No `Dockerfile` or `docker-compose.yml`.
- No deployment scripts or IaC files.

> Therefore CI/CD is **not implemented** in this project. It is a concept that could be added.

## 16.5 Manual build/test commands that do exist

### Frontend (`frontend/package.json` scripts)

- `npm start` / `ng serve` — dev server with proxy on port 4200.
- `npm run build` / `ng build` — production build output in `dist/`.
- `npm test` / `ng test` — Vitest unit tests.

### Backend

From project root:

```bash
dotnet build OnlineRailwayReservationSystem.sln
dotnet test Railway.Tests/Railway.Tests.csproj
```

A typical run starts the four services and the gateway, then the Angular dev server:

```bash
dotnet run --project PassengerService
dotnet run --project TrainManagementService
dotnet run --project ReservationService
dotnet run --project PaymentService
dotnet run --project ApiGateway
cd frontend && npm start
```

Ports used: 5001, 5002, 5003, 5004, 5000 and 4200.

## 16.6 How this project could be built in CI (proposed, not implemented)

Example GitHub Actions concept:

```yaml
jobs:
  backend:
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '10.x'
      - run: dotnet build OnlineRailwayReservationSystem.sln
      - run: dotnet test Railway.Tests/Railway.Tests.csproj

  frontend:
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '24'
      - working-directory: frontend
        run: npm ci
      - working-directory: frontend
        run: npm test
      - working-directory: frontend
        run: npm run build
```

Deployment would also need:

- SQL Server/database connections or LocalDB replacement.
- JWT key/admin credentials/service key/SMTP secrets injected as environment variables/user-secrets/vault.
- Gateway and environment URLs configured for production.
- Angular production base URL/proxy or same-origin static hosting.

These are not currently automated.

## 16.7 Manual build vs automated pipeline

| Manual | Automated pipeline |
|---|---|
| Developer runs `dotnet build`, `npm test` locally | Server runs on every push/PR |
| Easy to forget | Enforced checks |
| Results only on developer machine | Shared logs/artifacts |
| Slow for multi-service + frontend | Parallel jobs |
| This project currently uses manual commands | Not configured here |

---

# PART 17 — Code Reference Index

| Topic | Actual file path | Important class / method | What to show |
|---|---|---|---|
| Component decorator | `frontend/src/app/features/auth/login/login.component.ts` | `LoginComponent` lines 10–16 | `@Component`, `selector`, `imports`, `templateUrl`, `styleUrl` |
| Selector usage | `frontend/src/app/app.component.html` lines 1–8 | `<app-navbar />`, `<router-outlet />`, `<app-footer />` | Root shell and selector tags |
| Child component selector usage | `frontend/src/app/features/train-results/train-results.component.html` | `<app-train-result-card [train]...>` | Parent passing inputs |
| Reactive Form | `frontend/src/app/features/auth/login/login.component.ts` lines 22–25 | `loginForm = formBuilder.nonNullable.group(...)` | FormBuilder, FormGroup, FormControl, Validators |
| Dynamic FormArray | `frontend/src/app/features/booking/booking.component.ts` lines 111–113, 374–386 | `bookingForm`, `createPassengerGroup()` | `FormArray`, `FormControl`, passenger validation |
| Custom validators | `frontend/src/app/core/utils/form-validators.util.ts` lines 1–198 | `trimmedEmailValidator`, `strongPasswordValidator`, `passwordsMatchValidator`, `stationsDifferentValidator` | Validator function signature and rules |
| Group validators | `frontend/src/app/features/auth/register/register.component.ts` lines 26–34 | `passwordsMatchValidator` | Cross-field validation |
| Interpolation | `frontend/src/app/shared/components/navbar/navbar.component.html` lines 122–124; `journey-summary.component.html:2`; `admin-sidebar.component.html:77` | `{{ authService.currentUser()?.email }}`, `{{ heading() }}` | Signal value in template |
| Property binding | `frontend/src/app/features/train-results/train-results.component.html`; `login.component.html:77` | `[train]="train"`, `[type]="showPassword() ? 'text' : 'password'"` | Data passing and DOM property |
| Event binding | `frontend/src/app/shared/components/train-search-form/train-search-form.component.html:1,46` | `(ngSubmit)="onSubmit()"`, `(click)="swapStations()"` | User event to method |
| Attribute/class binding | `frontend/src/app/shared/components/navbar/navbar.component.html:31,61`; `status-badge.component.ts:39` | `[attr.aria-expanded]`, `[class.is-open]`, `[class]` | Dynamic attributes/classes |
| Modern control flow `@if` | `frontend/src/app/shared/components/navbar/navbar.component.html:35,65,118`; `train-results.component.html:13,26` | `@if (menuOpen())`, `@if (results().criteria; as criteria)` | Conditional rendering |
| Modern control flow `@for` | `frontend/src/app/shared/components/booking-steps/booking-steps.component.html:3`; `admin-sidebar.component.html:28`; `booking.component.html`; `my-bookings.component.html` | `@for (item of navItems; track item.route)` | Loops with `track` |
| Modern control flow `@switch` | `frontend/src/app/shared/components/admin-sidebar/admin-sidebar.component.html:48`; `payment.component.html`; `train-results.component.html` | `@switch (statusView())` | Multi-state UI |
| Directives not used | Project-wide | No `*ngIf`, `*ngFor`, `ngClass`, `ngStyle`, `ngModel` | State that modern control flow/class binding is used |
| Pipes | `frontend/src/app/core/utils/currency-format.util.ts:9-14,21-24`; `date-format.util.ts:72-81` | `formatInr`, `formatDateOnlyForDisplay` | No Angular pipes; utility functions |
| Service and DI | `frontend/src/app/core/auth/auth.service.ts:19-30` | `AuthService`, `inject(HttpClient)`, `signal`, `computed` | `@Injectable`, root singleton, DI |
| API service | `frontend/src/app/core/api/train-api.service.ts:20-89` | `TrainApiService.searchTrains`, `getFareQuote`, etc. | Service methods and URLs |
| HttpClient configuration | `frontend/src/app/app.config.ts:1-13` | `provideHttpClient(withInterceptors([authInterceptor]))` | Global HttpClient + interceptor |
| API base URL | `frontend/src/environments/environment.ts:1-4` | `apiBaseUrl: '/gateway'` | Frontend base URL |
| Proxy configuration | `frontend/proxy.conf.json:1-7` | `/gateway` -> `http://localhost:5000` | Dev proxy target |
| Gateway routes | `ApiGateway/appsettings.json:3-80` | Routes `passenger`, `train`, `fare`, `seats`, `reservation`, `payment` | Path rewrites and cluster ports |
| Gateway startup | `ApiGateway/Program.cs` | `AddReverseProxy().LoadFromConfig`, `MapReverseProxy` | YARP configuration |
| Interceptor | `frontend/src/app/core/auth/auth.interceptor.ts:8-44` | `authInterceptor` | Token attach, clone headers, 401/403 handling |
| Interceptor registration | `frontend/src/app/app.config.ts:11` | `withInterceptors([authInterceptor])` | Where interceptor is registered |
| Auth guard | `frontend/src/app/core/auth/auth.guard.ts:15-25` | `authGuard`, `sanitizeReturnUrl` | Login redirect with returnUrl |
| Role guard | `frontend/src/app/core/auth/role.guard.ts:12-37` | `roleGuard`, `readRequiredRoles` | Role-based access and `/forbidden` |
| Guest guard | `frontend/src/app/core/auth/guest.guard.ts:11-30` | `guestGuard` | Logged-in redirect from login/register |
| Routing | `frontend/src/app/app.routes.ts:23-195` | Route definitions, `loadComponent`, `canActivate`, `data.roles` | Public/Passenger/Admin routes |
| Route params | `frontend/src/app/features/booking-detail/booking-detail.component.ts`; `bookings-details/:pnr` route | `route.paramMap`, `params.get('pnr')`, `isValidPnr` | Path param |
| Query params | `frontend/src/app/features/train-results/train-results.component.ts`; `train-search-form.component.ts:95-102` | `queryParamMap`, `router.navigate(['/trains'], { queryParams })` | Search criteria in URL |
| Signals | `frontend/src/app/core/auth/auth.service.ts:26-30`; `my-bookings.component.ts:21-...` | `signal`, `computed`, `.asReadonly`, `.set`, `.update` | Writable and computed signals |
| Signal input | `frontend/src/app/features/train-results/train-result-card.component.ts` | `input.required<TrainSearchItem>()` | Parent to child |
| Signal effect | `frontend/src/app/shared/components/train-search-form/train-search-form.component.ts:61-70` | `effect(() => ...)` | Sync inputs into form |
| RxJS | `frontend/src/app/features/train-results/train-results.component.ts` (constructor stream); `auth.service.ts:40-44` | `switchMap`, `concat`, `forkJoin`, `tap`, `catchError`, `takeUntilDestroyed` | Observable usage |
| Component communication | `frontend/src/app/core/services/journey-state.service.ts`; `booking-state.service.ts`; `train-results.component.html` | Shared state signals; `[train]` input | Inputs + shared services; no outputs |
| JWT frontend decode | `frontend/src/app/core/auth/auth.service.ts:151-221` | `decodeJwtPayload`, `parseJwtPayload`, `isExpired` | Payload decode and expiry check |
| JWT backend creation | `PassengerService/Helpers/SecurityHelper.cs:33-57` | `CreateToken` | Claims `UserId`, `Email`, `Role`, HMAC signing |
| JWT validation backend | `PassengerService/Program.cs:35-53` (same pattern in all services) | `AddJwtBearer` options | Validate issuer/audience/key/lifetime, `RoleClaimType = "Role"` |
| Password hashing | `PassengerService/Helpers/SecurityHelper.cs` | `HashPassword`, `VerifyPassword` | PBKDF2 + salt + fixed-time compare |
| Backend controller | `ReservationService/Controllers/TicketsController.cs:1-77` | `BookTicket`, `GetMyTickets`, `GetTicket`, `CancelTicket`, `UpdatePayment` | `[ApiController]`, routes, `[Authorize]` |
| Backend controller | `TrainManagementService/Controllers/TrainsController.cs:1-85` | GET/POST/PUT/DELETE train, stations, classes | Role-based authorization |
| Backend controller | `PassengerService/Controllers/AccountController.cs:1-36` | `Register`, `Login` | Auth endpoints |
| Backend controller | `PaymentService/Controllers/PaymentsController.cs:1-47` | `Initiate`, `Confirm`, `GetPayment`, `Refund` | Payment endpoints |
| Backend service | `ReservationService/Services/TicketService.cs` | `BookTicket` (54–173), `CancelTicket` (194–250), `UpdatePayment` (252–315) | Booking state machine, PNR, seats, refund/restore |
| Backend service | `TrainManagementService/Services/TrainService.cs` | `Search` (198–267), `GetQuote` (321–348), `AddTrain` (57–91), `ValidateSeatRequest` (514–529) | Search, fare formula, validation |
| Backend service | `PaymentService/Services/PaymentService.cs` | `Initiate` (35–74), `Confirm` (76–120), `Refund` (140–165) | Payment flow and ownership |
| Backend service | `PassengerService/Services/AccountService.cs` | `Register`, `Login` | Validation and JWT issuance |
| Repository | `ReservationService/Repositories/BookingRepo.cs` | `GetByUser`, `GetByPnr`, `GetTakenSeats`, `HasBookingsForTrain` | EF queries |
| Repository | `TrainManagementService/Repositories/TrainRepo.cs` | `GetTrain`, `GetTrainsWithSchedule`, `GetSeats`, `TryReduceSeats`, `TryRestoreSeats` | EF queries + atomic seat updates |
| Repository | `PassengerService/Repositories/PassengerRepo.cs` | `GetByEmail`, `Add`, `AdminExists` | User queries |
| Repository | `PaymentService/Repositories/PaymentRepo.cs` | `Add`, `GetById`, `GetByBookingId`, `Update` | Payment persistence |
| DbContext | `PassengerService/Data/PassengerDbContext.cs` | `DbSet<Passenger>`, unique email index | EF mapping |
| DbContext | `TrainManagementService/Data/TrainDbContext.cs` | Trains/Stations/TrainClasses/Fares/Availabilities, constraints/indexes | EF mapping and DB rules |
| DbContext | `ReservationService/Data/ReservationDbContext.cs` | Bookings/BookingPassengers, status constraints | EF mapping |
| DbContext | `PaymentService/Data/PaymentDbContext.cs` | Payments, unique BookingId, status constraints | EF mapping |
| DB configuration | Each service `Program.cs` | `AddDbContext<...>(options => options.UseSqlServer(GetConnectionString("...")))` | SQL Server connection by name |
| EF migrations | Each service `Migrations/` | `InitialCreate`, Train `AddTrainCheckConstraints` | Schema creation |
| Backend error handling | Each service `Helpers/ExceptionMiddleware.cs`, `Helpers/ApiException.cs` | `ApiException`, middleware `{ message }` | Consistent API errors |
| Internal service client | `ReservationService/Clients/TrainClient.cs` | `GetTrain`, `GetQuote`, `ReduceSeats`, `RestoreSeats` | Service-to-service HTTP with forwarded token |
| Internal service client | `ReservationService/Clients/PaymentClient.cs` | `Initiate`, `Refund` | Reservation -> Payment calls |
| Payment callback client | `PaymentService/Clients/ReservationClient.cs` | `GetBookingOwner`, `SendPaymentUpdate` | Ownership check and `X-Service-Key` callback |
| Internal endpoints | `ReservationService/Controllers/InternalController.cs` | `TrainHasBookings`, `GetBookingOwner` | Backend-only endpoints outside gateway routes |
| Backend tests | `Railway.Tests/` | `GatewayRouteConfigTests`, `TrainServiceTests`, `Reservation*Tests`, `PaymentServiceTests` | Existing test suite |

---

# PART 18 — Final Preparation Questions

## 18.1 40 Most Important Angular Viva Questions

### 1. What is Angular?

A TypeScript-based frontend framework for building SPAs using components, templates, services, routing, forms and HTTP.

### 2. What version of Angular is used here?

Angular 22.2.3, with RxJS ~7.8.0 and TypeScript ~6.0.2.

### 3. What is a component?

A reusable UI piece with a class, template, styles and selector.

### 4. What is a selector?

The custom HTML tag name for a component, e.g. `'app-login'`.

### 5. What is a standalone component?

A component that declares its own dependencies in `imports` and does not need an NgModule.

### 6. Are NgModules used in this project?

No. The app uses standalone components and `bootstrapApplication(AppComponent, appConfig)`.

### 7. What is template binding?

Connecting component data/events with the HTML template.

### 8. What is interpolation?

Rendering component data as text with `{{ expression }}`.

### 9. What is property binding?

Setting a DOM or component property with `[property]="value"`.

### 10. What is event binding?

Listening to events with `(event)="handler()"`.

### 11. What is two-way binding?

Binding both ways with `[(ngModel)]`. Not used here; Reactive Forms are used instead.

### 12. What are Angular directives?

Classes that change DOM/template behavior. Types: component, structural, attribute.

### 13. What modern control flow is used here?

`@if`, `@else if`, `@else`, `@for (...; track ...)`, `@switch`.

### 14. Are `*ngIf` and `*ngFor` used?

No.

### 15. What is a pipe?

A template value transformer using `|`. No pipes are used in this project.

### 16. What formatting utilities are used instead?

`formatInr`, `formatDateOnlyForDisplay`, `formatTimeForDisplay` in `core/utils`.

### 17. What is a service?

A class for reusable logic/state/API calls, shared through DI.

### 18. What does `providedIn: 'root'` mean?

Angular creates one shared singleton instance for the app.

### 19. How is dependency injection done in this project?

Using `inject(ServiceName)` in components, services, guards and the interceptor.

### 20. Difference between component and service?

Component has a view/template; service has no view and holds logic/state/API integration.

### 21. What are Reactive Forms?

Forms whose model (`FormGroup`/`FormControl`) is built in TypeScript and bound with `ReactiveFormsModule`.

### 22. Why Reactive Forms here?

Complex validation, dynamic booking passengers, testable form model, cross-field validators.

### 23. What is a FormGroup and FormControl?

`FormGroup` groups controls; `FormControl` represents one field value and its validation state.

### 24. What is a FormArray?

An array of controls/groups, used for dynamic passenger rows in `BookingComponent`.

### 25. How do you stop invalid form submission?

Mark all touched, check `form.invalid`, return before calling the API.

### 26. How are errors displayed?

Using `@if` with `control.touched && control.invalid` and `hasError('required')`, `hasError('nonBlank')`, etc.

### 27. What is a custom validator?

A function returning `ValidationErrors | null`. Example: `strongPasswordValidator`.

### 28. What is a group validator?

A validator that compares multiple controls, e.g. `passwordsMatchValidator`, `stationsDifferentValidator`.

### 29. What is `HttpClient`?

Angular's service for HTTP requests, returning Observables.

### 30. Why Observable instead of Promise for HTTP?

Observables are lazy, cancellable and work with RxJS operators.

### 31. What is an interceptor?

A service that modifies outgoing requests or handles responses globally.

### 32. What does `authInterceptor` do?

Adds `Authorization: Bearer <token>` to gateway requests except login/register, and redirects on 401/403.

### 33. What is a route guard?

A function that decides whether navigation to a route is allowed.

### 34. Difference between `authGuard` and `roleGuard`?

`authGuard` checks valid login; `roleGuard` checks the user's role against route `data.roles`.

### 35. What does `guestGuard` do?

Allows anonymous users on login/register; redirects already logged-in users away.

### 36. What is lazy loading?

Loading a route component's code only when that route is visited (`loadComponent`).

### 37. What is a Signal?

A reactive value container read with `()`, updated with `.set`/`.update`.

### 38. What is `computed()`?

A read-only signal derived from other signals; updates automatically.

### 39. What is `effect()`?

Runs side effects when signals it reads change. Used in `TrainSearchFormComponent`.

### 40. Why use both Signals and RxJS?

Signals for simple reactive UI/shared state; RxJS for async streams and HTTP/route events.

## 18.2 20 Project-Specific Angular Questions

### 1. Where is the app bootstrapped?

`frontend/src/main.ts`: `bootstrapApplication(AppComponent, appConfig)`.

### 2. Where are providers configured?

`frontend/src/app/app.config.ts`.

### 3. What is the root selector?

`app-root` in `AppComponent`.

### 4. Where are routes defined?

`frontend/src/app/app.routes.ts`.

### 5. Name all Passenger-protected pages.

`/booking`, `/payment`, `/booking-confirmation`, `/my-bookings`, `/booking-details/:pnr`.

### 6. Name all Admin pages.

`/admin/dashboard`, `/admin/trains`, `/admin/trains/add`, `/admin/trains/edit/:id`, `/admin/trains/:id`, `/admin/stations`, `/admin/classes`, `/admin/fares`, `/admin/availability-check`.

### 7. Which component handles the reusable search form?

`TrainSearchFormComponent` (`app-train-search-form`).

### 8. Which service stores the selected journey?

`JourneyStateService`.

### 9. Which service stores the pending booking/payment context?

`BookingStateService`.

### 10. Where is the JWT stored?

`sessionStorage` key `railconnect.auth.token`.

### 11. Which key stores journey state?

`railconnect.journey.state`.

### 12. Which key stores booking state?

`railconnect.booking.state`.

### 13. Where are JWT claims decoded in the frontend?

`decodeJwtPayload` in `AuthService` (`auth.service.ts:155-175`).

### 14. Which component allows payment simulation?

`PaymentComponent` with `simulateSuccess` radio and optional transaction reference.

### 15. Which component handles cancellation?

`BookingDetailComponent` (`frontend/src/app/features/booking-detail/booking-detail.component.ts`).

### 16. Which component shows printable ticket?

`BookingConfirmationComponent` with `printTicket()` calling `window.print()`.

### 17. How does Admin manage stations for a specific train?

`StationManagementComponent` reads `trainId` query param, loads train, adds/updates stations.

### 18. How does Admin check seat availability?

`AvailabilityCheckComponent` calls `TrainApiService.checkSeatAvailability`.

### 19. Which admin components use `AdminLayoutComponent`?

Admin dashboard, train list, train form, train details, stations, classes, fares, availability check pages.

### 20. How is the navbar mobile menu controlled?

`menuOpen` signal in `NavbarComponent`, toggled by button, closed by Escape via `@HostListener`.

## 18.3 15 Backend Integration Questions

### 1. What is YARP and where is it configured?

A reverse proxy library. Configured in `ApiGateway/Program.cs` and `ApiGateway/appsettings.json`.

### 2. What are the gateway routes?

`passenger`, `train`, `fare`, `seats`, `reservation`, `payment`.

### 3. What port is the gateway on?

5000.

### 4. What ports are the microservices on?

Passenger 5001, TrainManagement 5002, Reservation 5003, Payment 5004.

### 5. Which service handles JWT creation?

`PassengerService` via `SecurityHelper.CreateToken`.

### 6. How is a password stored?

PBKDF2 hash + random salt in `Passenger` table; never plain text.

### 7. How are roles enforced in backend?

`[Authorize(Roles = "Admin")]`, `[Authorize(Roles = "Passenger")]`, `[Authorize]` in controllers.

### 8. How does booking talk to train service?

`ReservationService/Clients/TrainClient.cs` using `HttpClient` and forwarded Authorization header.

### 9. How does booking start payment?

`ReservationService/Clients/PaymentClient.cs` `Initiate` -> `POST /api/payments/initiate`.

### 10. How does PaymentService update booking?

`PaymentService/Clients/ReservationClient.cs` `SendPaymentUpdate` -> `POST /api/tickets/payment-update` with Authorization + `X-Service-Key`.

### 11. How is payment ownership verified?

PaymentService calls ReservationService `GET /internal/bookings/{bookingId}/owner`; compares userId (Admin allowed).

### 12. How is train deletion blocked when bookings exist?

`TrainService.DeleteTrain` calls ReservationService internal endpoint `HasBookingsForTrain`.

### 13. How is seat deduction made concurrency-safe?

`TrainRepo.TryReduceSeats` uses conditional `ExecuteUpdateAsync` requiring `SeatsAvailable >= count`; affected rows must be 1.

### 14. Why are check constraints used?

Database-level safety for rules like positive distance, valid status/class, unique indexes.

### 15. What is `ExceptionMiddleware`?

Middleware that turns `ApiException` into JSON `{ message }` with status code and catches unexpected errors with generic 500 message.

## 18.4 10 HTML/CSS Questions

### 1. What is semantic HTML? Give examples from this project.

Use of tags that describe meaning: `<header>`, `<nav>`, `<main>`, `<footer>`, `<aside>`, `<section>`, `<dl>`, `<fieldset>`, `<legend>`.

### 2. Why is `label for` used?

To connect a label to an input by `id`, improving accessibility and click behavior. Example: `for="login-email"` with `id="login-email"`.

### 3. Difference between `id` and `class`?

`id` is unique for one element; `class` can be shared by many for styling/selectors.

### 4. What is the CSS box model?

Content + padding + border + margin. Used with `box-sizing: border-box`.

### 5. Margin vs padding?

Margin is outside the border; padding is inside between border and content.

### 6. When do you use Flexbox?

One-dimensional row/column layouts. Example `.btn` uses inline-flex with center alignment and gap.

### 7. When do you use Grid?

Two-dimensional layouts with rows and columns. Example `.flow-layout` uses grid with main column and 330px aside.

### 8. What is a media query?

CSS rule that applies styles at certain viewport/device conditions. Example `@media (max-width: 1080px)` changes the booking layout to one column.

### 9. What does `aria-expanded` do?

Tells assistive technology whether a controlled element (menus/panels) is open. Used on navbar menu and modify search buttons.

### 10. How is print styling done for tickets?

`@media print` in `frontend/src/styles.css` hides navbar/footer/buttons and formats ticket area; `BookingConfirmationComponent` calls `window.print()`.

## 18.5 10 Tricky Follow-up Questions

### 1. If frontend guards protect routes, why do we still need `[Authorize]` in backend?

Anyone can call APIs directly with curl/Postman. Frontend guards are UX; backend `[Authorize]` is real security.

### 2. The browser decodes JWT payload. Is that secure?

Decoding is only for reading claims/expiry in UI. The signature is not verified in the browser; every backend validates the JWT signature and claims.

### 3. Why is `GET /api/tickets/{pnr}` not `[Authorize]`? Is ticket data exposed?

The controller method has no `[Authorize]`. The frontend only displays a PNR if it exists in the logged-in user's `/reservation/mine` list through `BookingDetailComponent` ownership check. For stronger public API protection, adding authorization/ownership validation on that endpoint would be advisable; describe current implementation accurately.

### 4. What happens if payment succeeds but booking update fails?

`PaymentService.Confirm` saves payment as `Success`, then calls ReservationService. If ReservationService is unreachable, it throws `500` with message `"Payment was recorded as Success, but the booking update failed because ReservationService is unavailable."` On the frontend, `PaymentComponent` has a "Refresh status" action and can call payment update recovery by refreshing payment + bookings.

### 5. What if booking succeeds but payment initiation fails?

`TicketService.BookTicket` catches payment initiation failure, marks booking `PaymentFailed`, restores seats best-effort, and throws `500` with message that the booking is `PaymentFailed` and seats were released.

### 6. What if seats are reduced but saving the booking fails?

`TicketService` catches the save error, attempts best-effort seat restore, and returns 500 asking that seats were released. There is a small chance restore itself fails; `RestoreSeatsStrictAsync` throws if restore fails so cancellation can report the failure instead of silently losing seats.

### 7. Why does the booking form call fare and seat APIs again before booking?

Journey state may be stale (fare changed or seats taken). Revalidation in `BookingComponent.revalidateAndBook` refreshes fare and availability; if fare changed, user must confirm updated fare.

### 8. Why does `BookingComponent` treat HTTP status 0 as uncertain outcome?

Status 0 usually means network failure; the server may still have processed the request. Retrying blindly could create duplicate bookings, so UI asks the user to check My Bookings.

### 9. Why does the app use `sessionStorage` instead of `localStorage`?

Token and journey/booking context last for the tab session; closing the tab clears login. `localStorage` is not used.

### 10. Why is `RouterLinkActive` not enough for Train Search active state?

Search can be active on both `/search` and `/trains`; `NavbarComponent` computes `searchAreaActive` from router events (`currentUrl`) and uses `[class.is-active]` plus `[attr.aria-current]` manually.

### 11. Why is there no `ngOnDestroy` in components?

Cleanup uses `DestroyRef.onDestroy` and `takeUntilDestroyed` for automatic RxJS cleanup.

### 12. Why does `forkJoin` fit booking revalidation?

It runs quote and seat checks in parallel and waits for both results together; both are needed before booking.

### 13. Why is `switchMap` used in train results?

When query parameters change, it switches to the new search and ignores outdated inner streams.

### 14. How does the frontend know a class is "Limited availability"?

`TrainResultCardComponent` maps available seat count to a state; `LIMITED_AVAILABILITY_THRESHOLD = 10` marks limited availability with badge classes.

### 15. Why can't a Passenger create an Admin account by registering?

`AccountService.Register` always sets `Role = "Passenger"`. Admin accounts are created by `AdminSeeder` from configuration only.

---

# Top 15 Topics to Revise First (If Time Is Limited)

1. **Request flow end-to-end:** Angular Component -> Service -> `HttpClient` -> `authInterceptor` -> Angular proxy -> YARP gateway -> Microservice Controller -> Service -> Repository -> EF Core -> SQL Server.
2. **Standalone Angular app:** `main.ts` `bootstrapApplication`, `app.config.ts` providers, no NgModules; `imports` array per component.
3. **Routing and guard scenarios:** `app.routes.ts`, lazy `loadComponent`, `authGuard`, `roleGuard` with `data.roles`, `guestGuard`; behavior for Admin vs Passenger vs anonymous.
4. **JWT flow:** login -> `SecurityHelper.CreateToken` -> stored in `sessionStorage` -> `authInterceptor` attaches Bearer -> backend `AddJwtBearer` validates -> 401/403 handling; frontend decode is UI-only.
5. **Reactive Forms:** `FormBuilder`, `FormGroup`, `FormControl`, `FormArray`, `Validators`, `markAllAsTouched`, `getRawValue`, `hasError`, `novalidate`; actual forms Login/Register/Search/Booking/Admin.
6. **Custom validators:** `form-validators.util.ts`, `passwordsMatchValidator`, `stationsDifferentValidator`, `strongPasswordValidator`, `passengerAgeValidator`.
7. **Modern control flow:** `@if/@else`, `@for` with `track`, `@switch`; explicitly say classic `*ngIf/*ngFor/ngClass/ngStyle` and pipes are not used.
8. **Services and DI:** `@Injectable({ providedIn: 'root' })`, `inject()`, singleton API/state services, component vs service.
9. **Signals vs RxJS:** `signal`, `computed`, `input`, `effect`, `toSignal`; `tap`, `switchMap`, `forkJoin`, `catchError`, `takeUntilDestroyed`; why both are used.
10. **Component communication:** `input()`/`input.required()` for parent->child, shared `JourneyStateService`/`BookingStateService` for cross-page state, route query params; no `@Output`/`EventEmitter`.
11. **Booking + payment state machine:** `PendingPayment` -> payment `Success` -> booking `Confirmed`; failure -> `PaymentFailed` + seat restore; cancel -> refund if Confirmed + restore seats; PNR and seat assignment.
12. **Gateway routes and ports:** six YARP routes, four microservices, 5000/5001/5002/5003/5004, Angular proxy 4200 -> 5000, `/gateway` base URL.
13. **Backend validation and errors:** manual service validation + `ApiException` + `ExceptionMiddleware` `{ message }` + DB check constraints; frontend vs backend differences.
14. **Service-to-service security:** forwarded Authorization header in `TrainClient`/`PaymentClient`; `X-Service-Key` for `payment-update`; internal endpoints outside gateway; ownership checks.
15. **Session/state storage and formatting utilities:** `sessionStorage` keys, no `localStorage`; `formatInr`, `formatDateOnlyForDisplay` instead of Angular pipes; no CI/CD configuration present (manual `dotnet build/test`, `npm build/test`).
