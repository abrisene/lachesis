# Lachesis Architecture Documentation

## Overview

Lachesis is a timer queue service built with Node.js, Express, and MongoDB. It provides a REST API for creating, managing, and executing time-based callbacks. The service maintains an in-memory queue of timers that are evaluated at 60 FPS, and persists timer state to MongoDB for reliability.

**Version**: 0.1.3
**License**: MIT
**Repository**: https://github.com/abrisene/lachesis

---

## Core Concepts

### What is Lachesis?

Lachesis is a distributed timer/scheduler service that:
- Accepts HTTP requests to create timers with specific durations
- Stores timers persistently in MongoDB
- Evaluates timers in an in-memory priority queue
- Fires HTTP callbacks with custom payloads when timers expire
- Can be used as a standalone server or embedded module

### Use Cases

- **Game Servers**: Cooldown timers, buff/debuff durations, scheduled events
- **Distributed Systems**: Delayed task execution, timeout management
- **Workflow Engines**: Time-based state transitions
- **Notifications**: Scheduled reminders and alerts
- **Rate Limiting**: Token bucket implementations with time-based refills

---

## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Client Applications                   │
└─────────────────────┬───────────────────────────────────────┘
                      │ HTTP REST API
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                     Express Server (server.js)               │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              Routes & Middleware                      │   │
│  │  - Body Parser                                        │   │
│  │  - Morgan Logging                                     │   │
│  │  - CORS Middleware                                    │   │
│  │  - Config Injection                                   │   │
│  └────────────────────┬─────────────────────────────────┘   │
└─────────────────────────┼───────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                    Controller Layer                          │
│  ┌────────────────────────────────────────────────────┐     │
│  │         TimerController (In-Memory Queue)          │     │
│  │  - Queue Management (sorted by endTS)              │     │
│  │  - 60 FPS Evaluation Loop                          │     │
│  │  - Timer CRUD Operations                           │     │
│  │  - Callback Execution                              │     │
│  └────────────┬─────────────────────┬─────────────────┘     │
│               │                     │                        │
│  ┌────────────▼──────────┐   ┌─────▼────────────────────┐  │
│  │  ClientController      │   │  HTTP Client (axios)     │  │
│  │  (Remote Lachesis)     │   │  (Callback Execution)    │  │
│  └────────────────────────┘   └──────────────────────────┘  │
└─────────────────────────┼───────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                      Model Layer (Mongoose)                  │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              Timer Model                              │   │
│  │  - Schema Definition                                  │   │
│  │  - Validation                                         │   │
│  │  - Instance Methods (redeem)                          │   │
│  │  - Virtual Properties (remaining)                     │   │
│  └────────────────────┬─────────────────────────────────┘   │
└─────────────────────────┼───────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                    MongoDB Database                          │
│  - Timer Persistence                                         │
│  - Index on endTS for efficient queries                      │
└─────────────────────────────────────────────────────────────┘
```

---

## Directory Structure

```
lachesis/
├── lib/                          # Main application code
│   ├── index.js                  # Module entry point & initialization
│   ├── server.js                 # Express server setup
│   │
│   ├── configs/                  # Configuration management
│   │   ├── index.js              # Config singleton class
│   │   ├── config.environment.js # Express & CORS setup
│   │   └── config.database.js    # MongoDB connection
│   │
│   ├── models/                   # Data models (Mongoose)
│   │   ├── index.js              # Model exports
│   │   └── model.timer.js        # Timer schema & methods
│   │
│   ├── controllers/              # Business logic
│   │   ├── index.js              # Controller exports
│   │   ├── controller.timer.js   # Timer queue management
│   │   └── controller.client.js  # HTTP client for remote timers
│   │
│   ├── routes/                   # Express routes
│   │   ├── index.js              # Route setup
│   │   ├── routes.timer.js       # Timer REST endpoints
│   │   └── middleware.common.js  # Shared middleware
│   │
│   └── common/                   # Utilities
│       ├── index.js              # Utility exports
│       └── utilities.js          # Helper functions
│
├── scripts/                      # Utility scripts
│   ├── start.js                  # Application entry point
│   └── wipe.js                   # Database cleanup (dev only)
│
├── .env                          # Environment configuration (gitignored)
├── .eslintrc                     # ESLint configuration
├── Dockerfile                    # Docker containerization
├── Procfile                      # Heroku deployment
├── package.json                  # Dependencies & scripts
└── readme.md                     # User documentation
```

---

## Core Components

### 1. Configuration Module (`lib/configs/`)

**Purpose**: Centralized configuration management using a singleton pattern.

**Key Responsibilities**:
- Load environment variables from `.env` file
- Initialize MongoDB connection
- Configure Express middleware
- Manage CORS settings

**Class**: `Config` (Singleton)

```javascript
// Usage
const config = require('./configs');
await config.init();
```

**Configuration Sources** (priority order):
1. Environment variables
2. `.env` file (via dotenv)
3. Default values

**Critical Settings**:
- `PORT`: HTTP server port
- `MONGODB_URL/URI`: Database connection string
- `CORS_URLS`: Allowed CORS origins (or `*` for all)

---

### 2. Timer Model (`lib/models/model.timer.js`)

**Purpose**: Mongoose schema defining timer structure and behavior.

**Schema Fields**:

| Field | Type | Description |
|-------|------|-------------|
| `startTS` | Number | Timer start timestamp (milliseconds) |
| `endTS` | Number | Timer expiration timestamp (milliseconds) |
| `callbackTS` | Number | Timestamp when callback was executed |
| `redeemTS` | Number | Timestamp when timer was redeemed |
| `redeemCount` | Number | Number of times callback was attempted |
| `payload` | Object | Data to send in callback |
| `callback.method` | String | HTTP method (default: POST) |
| `callback.url` | String | Callback URL |
| `callback.transport` | String | Transport type (default: http) |
| `tsCreated` | Number | Creation timestamp (auto) |
| `tsUpdated` | Number | Last update timestamp (auto) |

**Virtual Properties**:
- `remaining`: Computed time remaining (ms) = `endTS - Date.now()`

**Instance Methods**:
- `redeem()`: Execute callback via HTTP request

**Indexes**:
- `endTS` (ascending) - for efficient queue queries

---

### 3. Timer Controller (`lib/controllers/controller.timer.js`)

**Purpose**: Core business logic for timer queue management and evaluation.

#### Architecture

The TimerController maintains an **in-memory priority queue** sorted by `endTS` (expiration time). It evaluates this queue at 60 FPS (16.67ms intervals) to detect and fire expired timers.

```
┌────────────────────────────────────────────────┐
│         TimerController Instance                │
│                                                 │
│  ┌──────────────────────────────────────────┐  │
│  │  In-Memory Queue (Array)                 │  │
│  │  [timer1, timer2, timer3, ...]           │  │
│  │  Sorted by endTS (ascending)             │  │
│  │  Max size: 10,000 timers                 │  │
│  └──────────────────────────────────────────┘  │
│                                                 │
│  ┌──────────────────────────────────────────┐  │
│  │  Evaluation Loop (setInterval)           │  │
│  │  Rate: 60 FPS (16.67ms)                  │  │
│  │  1. Check first timer                    │  │
│  │  2. If expired, fire callback            │  │
│  │  3. Remove from queue                    │  │
│  │  4. Repeat                               │  │
│  └──────────────────────────────────────────┘  │
│                                                 │
│  Properties:                                    │
│  - queue: Timer[]        (in-memory queue)     │
│  - interval: NodeJS.Timer (evaluation loop)    │
│  - refreshRate: 1000/60  (ms per tick)         │
│  - step: number          (tick counter)        │
└────────────────────────────────────────────────┘
```

#### Key Methods

**`constructor()`**
- Initializes empty queue
- Sets up development logging (if `NODE_ENV !== production`)
- Starts evaluation loop

**`start()`**
- Loads first 10,000 timers from MongoDB (sorted by `endTS`)
- Starts 60 FPS evaluation interval

**`resetQueue()`**
- Clears in-memory queue
- Streams timers from MongoDB in sorted order
- Limits to 10,000 timers

**`evaluateQueue()`**
- Checks if first timer has expired (`Date.now() >= timer.endTS`)
- If expired:
  1. Remove from queue (`shift()`)
  2. Call `timer.redeem()` (fires HTTP callback)
  3. Delete timer from database

**`createTimer(params)`**
- Creates new timer in database
- Inserts into queue and re-sorts
- Returns created timer

**`updateTimer(params)`**
- Finds timer in queue or database
- Updates fields
- Re-sorts queue
- Saves to database

**`deleteTimer(id)`**
- Removes from queue
- Deletes from database
- Returns deleted timer

#### Queue Management Strategy

1. **Priority Queue**: Array sorted by `endTS` (earliest expiration first)
2. **Bounded Size**: 10,000 timer limit prevents memory issues
3. **Database as Source of Truth**: Queue reloads from DB on restart
4. **Lazy Evaluation**: Only checks first timer each tick (O(1) operation)

---

### 4. Client Controller (`lib/controllers/controller.client.js`)

**Purpose**: HTTP client for interacting with remote Lachesis instances.

**Methods**:
- `create(params)`: POST `/timer`
- `get(id)`: GET `/timer/:id`
- `update(id, params)`: PATCH `/timer/:id`
- `delete(id)`: DELETE `/timer/:id`

**Usage**:
```javascript
const client = new ClientController({
  timerUrl: 'http://timer-server:8080',
  callbackUrl: 'http://my-app:3000/callback'
});

await client.create({ duration: 60, payload: { action: 'notify' } });
```

---

### 5. Routes & Middleware (`lib/routes/`)

#### REST API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/timer` | Create new timer |
| GET | `/timer/:id` | Retrieve timer by ID |
| PATCH | `/timer/:id` | Update existing timer |
| DELETE | `/timer/:id` | Delete timer |

#### Middleware Chain

```
Request
  ↓
Body Parser (JSON & URL-encoded)
  ↓
Morgan HTTP Logging
  ↓
Custom CORS Middleware
  ↓
Config Injection (req.config)
  ↓
Route Handler (async wrapper)
  ↓
Response
```

**Custom Middleware**:

1. **`asyncMiddleware(fn)`**: Wraps async route handlers for error handling
2. **CORS Middleware**: Supports wildcard (`*`) or specific URLs
3. **Config Injection**: Adds `config` instance to `req.config`

---

## Data Flow

### Creating a Timer

```
Client Request (POST /timer)
  │
  ├─ Body: { duration: 300, payload: {...}, callback: "http://..." }
  │
  ▼
Express Route Handler (routes.timer.js)
  │
  ├─ Parse parameters
  ├─ Call timerController.createTimer()
  │
  ▼
TimerController.createTimer()
  │
  ├─ Calculate endTS = startTS + (duration * 1000)
  ├─ Create new Timer model instance
  ├─ Save to MongoDB
  │
  ▼
MongoDB.save()
  │
  ├─ Persist timer document
  ├─ Return saved timer
  │
  ▼
TimerController Queue Update
  │
  ├─ Add timer to in-memory queue
  ├─ Re-sort queue by endTS
  │
  ▼
Response to Client
  │
  └─ Return timer JSON with _id
```

### Timer Expiration Flow

```
Evaluation Loop (60 FPS)
  │
  ├─ Check: Date.now() >= queue[0].endTS ?
  │
  ▼
Timer Expired
  │
  ├─ Remove from queue (shift)
  │
  ▼
timer.redeem()
  │
  ├─ HTTP POST to callback.url
  ├─ Body: { payload, endTS, _id, ... }
  │
  ▼
Callback Server Response
  │
  ├─ Status: 200 OK
  │
  ▼
Timer Cleanup
  │
  ├─ timer.remove() from MongoDB
  │
  └─ Update redeemTS, redeemCount
```

---

## Deployment Models

### 1. Standalone Server

```bash
git clone https://github.com/abrisene/lachesis
npm install
touch .env  # Add MONGODB_URL, PORT, etc.
npm start
```

**Use Case**: Dedicated timer service for multiple applications.

---

### 2. Embedded Module

```javascript
const lachesis = require('lachesis');

const start = async () => {
  const { timerController } = await lachesis.init(true, 8080);

  // Direct controller access
  await timerController.createTimer({
    duration: 300,
    payload: { message: 'Timer expired!' },
    callback: 'http://localhost:3000/callback'
  });
};
```

**Use Case**: Embedded within existing Node.js application.

---

### 3. Client Mode (No Server)

```javascript
const lachesis = require('lachesis');

const { timerController } = await lachesis.init(false); // No server
```

**Use Case**: Use TimerController directly without REST API.

---

## Configuration

### Environment Variables

```bash
# Server
PORT=8080

# Database (choose one)
MONGODB_URL=mongodb://localhost:27017/lachesis
# OR
MONGODB_URI=mongodb://user:pass@host:27017/db
# OR (Heroku)
PROD_MONGODB=mongodb://...

# Security
CORS_URLS=http://localhost:3000,http://example.com
# OR allow all
CORS_URLS=*
```

### MongoDB Connection

The config attempts to parse MongoDB credentials in this order:

1. `MONGODB` JSON object (parsed from env)
2. `MONGODB_URL`
3. `MONGODB_URI`
4. `PROD_MONGODB` (Heroku addon)

**Password Encoding**: Special characters in passwords are URL-encoded.

---

## Performance Characteristics

### Scalability

| Metric | Value | Notes |
|--------|-------|-------|
| Max Queue Size | 10,000 timers | Hardcoded limit in `resetQueue()` |
| Evaluation Rate | 60 FPS | 16.67ms per tick |
| Precision | ~17ms | Due to 60 FPS evaluation |
| Callback Timeout | None | No timeout configured for axios |

### Bottlenecks

1. **Queue Size**: Limited to 10,000 in-memory timers
   - Timers beyond this limit won't be evaluated until queue shrinks
   - Database may contain millions, but only first 10k are active

2. **Single-Threaded**: Node.js event loop handles all evaluations
   - No parallelization of callback execution
   - Long-running callbacks block queue evaluation

3. **No Retry Logic**: Failed callbacks are not retried
   - Timer is deleted regardless of callback success
   - TODO comment indicates this is known issue (line 99)

4. **Database Queries**: Queue reset requires full cursor scan
   - Inefficient on large datasets
   - No pagination

---

## Security Considerations

### Current Security

✅ **CORS Protection**: Configurable allowed origins
✅ **Environment Variables**: Credentials not hardcoded
✅ **Input Validation**: Basic type checking in routes

### Vulnerabilities

⚠️ **No Authentication**: Anyone with network access can create timers
⚠️ **No Authorization**: No user isolation or multi-tenancy
⚠️ **SSRF Risk**: Callback URLs not validated (can target internal services)
⚠️ **No Rate Limiting**: Unlimited timer creation
⚠️ **No Input Sanitization**: Payloads not sanitized
⚠️ **Cleartext Credentials**: MongoDB credentials in environment variables

---

## Known Limitations & TODOs

### Documented Limitations (from README)

1. **No Callback Retry**: Timers fire once and are deleted, even if callback fails
   - *Planned*: Check HTTP status before removal

2. **CORS-Only Auth**: No robust authentication mechanism
   - *Planned*: Custom route authentication

3. **No Filtering**: Cannot query timers by criteria
   - *Planned*: Timer search/filter API

### Code-Level TODOs

**`controller.timer.js:99`**
```javascript
// TODO: Check status before removing.
// if (redeem === 200) timer.remove();
```

Currently, timers are always removed after callback attempt, regardless of success.

---

## Dependencies

### Production Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| express | 4.16.4 | Web server framework |
| mongoose | 5.3.15 | MongoDB ODM |
| mongodb | 3.1.10 | MongoDB driver |
| axios | 0.18.0 | HTTP client for callbacks |
| body-parser | 1.18.3 | Request body parsing |
| morgan | 1.9.1 | HTTP request logging |
| dotenv | 6.2.0 | Environment config |
| chalk | 2.4.1 | Colored console output |
| draftlog | 1.0.12 | Live updating console logs |
| ip | 1.1.5 | IP address detection |
| nodemon | 1.18.8 | Dev auto-restart |
| jest | 23.6.0 | Testing framework (unused) |

### Development Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| eslint | 5.5.0 | Code linting |
| eslint-config-airbnb-base | 13.1.0 | Airbnb style guide |
| eslint-plugin-import | 2.14.0 | Import/export linting |

---

## Testing

### Current State

⚠️ **No tests exist** despite Jest being installed.

### Test Coverage Needed

- [ ] Unit tests for TimerController methods
- [ ] Integration tests for REST API
- [ ] Timer expiration accuracy tests
- [ ] Callback execution tests (mocked HTTP)
- [ ] Queue management tests
- [ ] Error handling tests
- [ ] Database persistence tests
- [ ] Concurrent timer creation tests
- [ ] Edge cases (negative duration, invalid callbacks, etc.)

---

## Monitoring & Observability

### Current Logging

**Development Mode** (`NODE_ENV=development`):
- Live console dashboard showing:
  - Queue size
  - Next 10 timers with remaining time
  - Updates 60 times per second

**Production Mode**:
- Morgan HTTP access logs (Apache combined format)
- Basic console error logging

### Missing Observability

- [ ] Structured logging (JSON)
- [ ] Application metrics (queue size, timer count, latency)
- [ ] Health check endpoint
- [ ] Error tracking/aggregation
- [ ] Performance monitoring
- [ ] Distributed tracing

---

## Comparison to Alternatives

| Feature | Lachesis | Redis TTL | Bull/BullMQ | AWS EventBridge |
|---------|----------|-----------|-------------|-----------------|
| **Persistence** | MongoDB | In-memory | Redis | Managed |
| **Precision** | ~17ms | Seconds | Seconds | Minutes |
| **Callbacks** | HTTP | Pub/Sub | Jobs | Lambda/SNS |
| **Scalability** | 10k timers | Millions | Millions | Unlimited |
| **Retry Logic** | None | None | Built-in | Built-in |
| **Hosting** | Self-hosted | Self-hosted | Self-hosted | AWS only |
| **Cost** | Free (OSS) | Free (OSS) | Free (OSS) | Pay-per-use |

---

## Future Considerations

### Potential Enhancements

1. **Redis Queue**: Replace in-memory queue with Redis sorted set
   - Better scalability
   - Multi-instance support
   - Persistence

2. **Worker Pool**: Separate timer evaluation from callback execution
   - Non-blocking callbacks
   - Parallel execution

3. **Retry Logic**: Exponential backoff for failed callbacks
   - Dead letter queue
   - Configurable retry policies

4. **Sharding**: Partition timers by time range
   - Horizontal scaling
   - Distribute load across instances

5. **GraphQL API**: Alternative to REST
   - Real-time subscriptions
   - Better query flexibility

6. **Admin Dashboard**: Web UI for monitoring
   - Timer visualization
   - Queue metrics
   - Manual timer management

---

## Conclusion

Lachesis provides a **simple, well-structured timer queue service** suitable for moderate-scale applications. Its strengths lie in its clarity, modularity, and ease of integration. However, it requires significant enhancements for production use:

- Add comprehensive test coverage
- Implement retry logic
- Add authentication/authorization
- Improve scalability beyond 10k timers
- Enhance monitoring and observability

The codebase is **clean and maintainable**, making it an excellent candidate for refactoring and modernization.
