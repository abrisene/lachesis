# Lachesis Modernization & Refactoring Roadmap

## Executive Summary

This document outlines a comprehensive plan to modernize Lachesis from a standalone proof-of-concept into a production-ready, monorepo-integrated service. The refactoring will address technical debt, improve reliability, add essential features, and prepare the codebase for enterprise use.

**Current State**: Early-stage Node.js timer service (v0.1.3)
**Target State**: Production-ready, TypeScript-based microservice with comprehensive testing, monitoring, and retry logic
**Timeline**: 8-12 weeks (phased approach)
**Risk Level**: Medium (active refactoring of core logic)

---

## Table of Contents

1. [Current State Assessment](#current-state-assessment)
2. [Goals & Success Criteria](#goals--success-criteria)
3. [Modernization Strategy](#modernization-strategy)
4. [Monorepo Integration Plan](#monorepo-integration-plan)
5. [Phased Implementation](#phased-implementation)
6. [Technical Improvements](#technical-improvements)
7. [Migration Path](#migration-path)
8. [Risk Assessment & Mitigation](#risk-assessment--mitigation)
9. [Resource Requirements](#resource-requirements)
10. [Success Metrics](#success-metrics)

---

## Current State Assessment

### Strengths ✅

1. **Clean Architecture**: Well-organized MVC-like structure with clear separation of concerns
2. **Modular Design**: Can be used as standalone server or embedded module
3. **Documented**: Comprehensive README with API documentation
4. **Linting**: ESLint configured with Airbnb style guide
5. **Working Prototype**: Core functionality proven in game server context

### Critical Gaps ⚠️

| Category | Issue | Impact |
|----------|-------|--------|
| **Testing** | No tests despite Jest installed | High - No quality assurance |
| **Type Safety** | Plain JavaScript, no TypeScript | High - Runtime errors likely |
| **Reliability** | No callback retry logic | High - Data loss on failures |
| **Security** | No authentication/authorization | Critical - Open to abuse |
| **Scalability** | 10k timer hardcoded limit | Medium - Growth constrained |
| **Monitoring** | No metrics or health checks | Medium - No observability |
| **Dependencies** | Outdated (2018-2019 versions) | Medium - Security vulnerabilities |
| **Error Handling** | Incomplete error propagation | Medium - Silent failures |

### Technical Debt

```
Total Lines of Code: ~1,029
Estimated Technical Debt: 4-6 weeks of work
Debt-to-Code Ratio: ~38%
```

**Top 5 Debt Items**:
1. Missing test suite (Jest installed but unused)
2. No TypeScript (type safety critical for queue service)
3. Deprecated Mongoose methods (`.remove()` → `.deleteOne()`)
4. Hardcoded configuration values (queue size, refresh rate)
5. No retry mechanism for failed callbacks

---

## Goals & Success Criteria

### Primary Goals

1. **Production Readiness**
   - ✅ 80%+ test coverage
   - ✅ Zero critical security vulnerabilities
   - ✅ Health check and monitoring endpoints
   - ✅ Graceful shutdown and restart

2. **Developer Experience**
   - ✅ Full TypeScript support with strict mode
   - ✅ Comprehensive API documentation (OpenAPI/Swagger)
   - ✅ Local development with Docker Compose
   - ✅ Clear contribution guidelines

3. **Operational Excellence**
   - ✅ Structured logging (JSON format)
   - ✅ Application metrics (Prometheus format)
   - ✅ Distributed tracing support
   - ✅ Automated deployment pipeline

4. **Monorepo Integration**
   - ✅ Integrate as service in existing monorepo
   - ✅ Shared tooling (lint, test, build)
   - ✅ Versioned package for npm consumption
   - ✅ Consistent CI/CD with other services

### Success Criteria

- [ ] All existing functionality preserved
- [ ] Test coverage ≥ 80%
- [ ] TypeScript strict mode enabled
- [ ] API response time < 50ms (p95)
- [ ] Timer accuracy within ±100ms
- [ ] Support 100k+ concurrent timers
- [ ] Zero data loss on callback failures (with retry)
- [ ] Documentation completeness score > 90%

---

## Modernization Strategy

### Approach: **Incremental Refactoring**

We'll use a **phased, backwards-compatible approach** to minimize risk:

1. **Foundation Phase**: TypeScript migration, testing infrastructure
2. **Feature Parity Phase**: Modernize existing code, add missing features
3. **Enhancement Phase**: Performance, scalability, advanced features
4. **Integration Phase**: Monorepo integration, CI/CD, deployment

**Key Principles**:
- ✅ Maintain API compatibility during migration
- ✅ Test-driven development for new features
- ✅ Deprecate rather than remove (with migration guides)
- ✅ Feature flags for new functionality
- ✅ Comprehensive rollback procedures

---

## Monorepo Integration Plan

### Recommended Structure

```
monorepo/
├── packages/
│   ├── lachesis-core/          # Core timer logic (shared library)
│   │   ├── src/
│   │   │   ├── controllers/
│   │   │   ├── models/
│   │   │   ├── queue/
│   │   │   └── types/
│   │   ├── tests/
│   │   └── package.json
│   │
│   ├── lachesis-service/       # Standalone service (REST API)
│   │   ├── src/
│   │   │   ├── routes/
│   │   │   ├── middleware/
│   │   │   └── server.ts
│   │   ├── tests/
│   │   ├── Dockerfile
│   │   └── package.json
│   │
│   ├── lachesis-client/        # TypeScript client SDK
│   │   ├── src/
│   │   │   ├── client.ts
│   │   │   └── types.ts
│   │   ├── tests/
│   │   └── package.json
│   │
│   └── [other-services]/
│
├── apps/                        # Applications using lachesis
│   └── game-server/
│       └── package.json         # depends on @monorepo/lachesis-core
│
└── tools/                       # Shared build tools
    ├── tsconfig/
    ├── eslint-config/
    └── jest-config/
```

### Package Split Strategy

**`@monorepo/lachesis-core`** (TypeScript library)
- Timer queue logic
- MongoDB models
- In-memory queue manager
- Retry logic
- **No HTTP dependencies**
- Can be embedded in any Node.js app

**`@monorepo/lachesis-service`** (Standalone microservice)
- Express REST API
- Health checks
- Metrics endpoints
- Docker deployment
- Depends on `@monorepo/lachesis-core`

**`@monorepo/lachesis-client`** (SDK)
- TypeScript client for REST API
- Type-safe timer creation
- Promise-based API
- Retry logic for requests

### Shared Tooling

```json
{
  "dependencies": {
    "@monorepo/eslint-config": "workspace:*",
    "@monorepo/tsconfig": "workspace:*",
    "@monorepo/jest-config": "workspace:*"
  }
}
```

### Monorepo Tools Recommendation

**Option 1: Turborepo** (Recommended)
- Fast, incremental builds
- Intelligent caching
- Simple setup
- Great for TypeScript monorepos

**Option 2: Nx**
- More features (code generation, dependency graphs)
- Better for large organizations
- Steeper learning curve

**Option 3: Lerna + pnpm Workspaces**
- Lightweight
- Good pnpm integration
- Less automation

---

## Phased Implementation

### Phase 1: Foundation (Weeks 1-3)

**Goal**: Establish testing and TypeScript infrastructure

#### Tasks

**Week 1: Testing Infrastructure**
- [ ] Set up Jest with TypeScript support
- [ ] Add test utilities (mocks, fixtures)
- [ ] Write tests for existing code (baseline coverage)
- [ ] Set up coverage reporting (Istanbul/NYC)
- [ ] Configure CI to run tests

**Week 2: TypeScript Migration**
- [ ] Add `tsconfig.json` with strict mode
- [ ] Install type definitions (`@types/*`)
- [ ] Convert models to TypeScript (start with simplest)
- [ ] Convert controllers to TypeScript
- [ ] Convert routes to TypeScript
- [ ] Fix all type errors

**Week 3: Tooling & Documentation**
- [ ] Set up ESLint + Prettier for TypeScript
- [ ] Add pre-commit hooks (husky + lint-staged)
- [ ] Generate API documentation (TypeDoc)
- [ ] Add OpenAPI/Swagger spec
- [ ] Create CONTRIBUTING.md

**Deliverables**:
- ✅ 50%+ test coverage
- ✅ 100% TypeScript conversion
- ✅ Automated testing in CI
- ✅ Generated API docs

---

### Phase 2: Feature Parity & Modernization (Weeks 4-6)

**Goal**: Modernize dependencies and fix known issues

#### Tasks

**Week 4: Dependency Updates**
- [ ] Update all dependencies to latest stable
  - Express 4.16 → 4.18+
  - Mongoose 5.3 → 8.x
  - Axios 0.18 → 1.6+
  - Others (check for breaking changes)
- [ ] Replace deprecated Mongoose methods
  - `.remove()` → `.deleteOne()`
  - Update query syntax
- [ ] Update Node.js target (10.x → 20.x LTS)
- [ ] Fix all breaking changes

**Week 5: Retry Logic**
- [ ] Design retry mechanism (exponential backoff)
- [ ] Add retry configuration options
- [ ] Implement callback retry logic
- [ ] Add dead letter queue for failed callbacks
- [ ] Update timer schema (add retry metadata)
- [ ] Write comprehensive tests

**Week 6: Security Hardening**
- [ ] Add API authentication (JWT/API keys)
- [ ] Implement rate limiting (express-rate-limit)
- [ ] Add input validation (Joi/Zod)
- [ ] Sanitize callback URLs (prevent SSRF)
- [ ] Add CORS security headers
- [ ] Run security audit (`npm audit`, Snyk)

**Deliverables**:
- ✅ All dependencies up-to-date
- ✅ Callback retry mechanism working
- ✅ Security audit passing
- ✅ 70%+ test coverage

---

### Phase 3: Scalability & Performance (Weeks 7-9)

**Goal**: Remove hardcoded limits and improve performance

#### Tasks

**Week 7: Queue Scalability**
- [ ] Replace hardcoded 10k limit with configurable value
- [ ] Implement queue pagination (load timers incrementally)
- [ ] Add Redis-backed queue option (for multi-instance)
- [ ] Benchmark queue performance (1k, 10k, 100k, 1M timers)
- [ ] Optimize database queries (explain plans)
- [ ] Add database indexes as needed

**Week 8: Monitoring & Observability**
- [ ] Add structured logging (winston or pino)
- [ ] Add Prometheus metrics
  - `lachesis_queue_size`
  - `lachesis_timers_created_total`
  - `lachesis_timers_expired_total`
  - `lachesis_callback_duration_seconds`
  - `lachesis_callback_failures_total`
- [ ] Add health check endpoint (`/health`)
- [ ] Add readiness endpoint (`/ready`)
- [ ] Add distributed tracing (OpenTelemetry)
- [ ] Create Grafana dashboard template

**Week 9: Performance Optimization**
- [ ] Profile timer evaluation loop
- [ ] Optimize queue sorting (heap-based priority queue?)
- [ ] Implement callback execution worker pool
- [ ] Add connection pooling for HTTP callbacks
- [ ] Load testing (k6 or Artillery)
- [ ] Performance regression tests

**Deliverables**:
- ✅ Support 100k+ timers
- ✅ Metrics exposed (Prometheus format)
- ✅ P95 latency < 50ms
- ✅ Load test reports

---

### Phase 4: Monorepo Integration (Weeks 10-12)

**Goal**: Integrate into monorepo with CI/CD

#### Tasks

**Week 10: Package Restructuring**
- [ ] Split into 3 packages (core, service, client)
- [ ] Set up monorepo tooling (Turborepo/Nx)
- [ ] Configure workspace dependencies
- [ ] Update build scripts for monorepo
- [ ] Test local development workflow
- [ ] Update documentation

**Week 11: CI/CD Pipeline**
- [ ] Set up monorepo CI (GitHub Actions / GitLab CI)
- [ ] Configure parallel job execution
- [ ] Add Docker image building
- [ ] Set up artifact publishing (npm registry)
- [ ] Add deployment workflows (staging, prod)
- [ ] Configure environment-specific secrets

**Week 12: Deployment & Documentation**
- [ ] Create Kubernetes manifests (Deployment, Service, ConfigMap)
- [ ] Add Helm chart (optional)
- [ ] Write deployment runbook
- [ ] Create migration guide (v0.1.x → v1.0.0)
- [ ] Update README for monorepo context
- [ ] Record demo video / tutorial
- [ ] Publish v1.0.0 release

**Deliverables**:
- ✅ Monorepo integration complete
- ✅ Automated CI/CD working
- ✅ Deployment documentation
- ✅ v1.0.0 released

---

## Technical Improvements

### 1. TypeScript Migration

**Benefits**:
- Type safety for queue operations
- Better IDE autocomplete
- Catch errors at compile time
- Self-documenting interfaces

**Key Types**:

```typescript
// Timer types
interface TimerCreateInput {
  startTS?: number;
  endTS?: number;
  duration?: number;
  durationType?: 's' | 'ms';
  payload: Record<string, unknown>;
  callback: string | CallbackConfig;
}

interface CallbackConfig {
  url: string;
  method?: 'POST' | 'GET' | 'PUT' | 'PATCH';
  headers?: Record<string, string>;
  timeout?: number;
  retries?: number;
}

interface TimerDocument {
  _id: string;
  startTS: number;
  endTS: number;
  callbackTS?: number;
  redeemTS?: number;
  redeemCount: number;
  retryCount: number;
  payload: Record<string, unknown>;
  callback: CallbackConfig;
  status: 'pending' | 'firing' | 'completed' | 'failed';
  tsCreated: number;
  tsUpdated: number;
}

// Controller types
interface QueueConfig {
  maxSize: number;
  refreshRate: number;
  enableRedis: boolean;
  redisUrl?: string;
}

interface RetryConfig {
  maxRetries: number;
  backoffStrategy: 'exponential' | 'linear' | 'constant';
  initialDelay: number;
  maxDelay: number;
}
```

---

### 2. Testing Strategy

**Test Pyramid**:

```
        E2E Tests (5%)
       /              \
    Integration (20%)
   /                    \
  Unit Tests (75%)
```

#### Unit Tests

**Coverage Targets**:
- `TimerController`: 90%+ (critical business logic)
- `Timer Model`: 85%+
- Utilities: 80%+

**Example Unit Test**:

```typescript
describe('TimerController', () => {
  let controller: TimerController;
  let mockTimer: jest.Mocked<Timer>;

  beforeEach(() => {
    controller = new TimerController();
    mockTimer = createMockTimer();
  });

  describe('createTimer', () => {
    it('should create timer with correct endTS', async () => {
      const input = { duration: 60, payload: {}, callback: 'http://test' };
      const timer = await controller.createTimer(input);

      expect(timer.endTS).toBe(timer.startTS + 60000);
    });

    it('should add timer to queue in sorted order', async () => {
      // Create 3 timers with different durations
      await controller.createTimer({ duration: 300, ...defaultParams });
      await controller.createTimer({ duration: 100, ...defaultParams });
      await controller.createTimer({ duration: 200, ...defaultParams });

      // Verify queue is sorted by endTS
      expect(controller.queue[0].duration).toBe(100);
      expect(controller.queue[1].duration).toBe(200);
      expect(controller.queue[2].duration).toBe(300);
    });
  });

  describe('evaluateQueue', () => {
    it('should fire callback when timer expires', async () => {
      const callbackSpy = jest.spyOn(mockTimer, 'redeem');
      mockTimer.endTS = Date.now() - 1000; // Already expired

      controller.queue = [mockTimer];
      await controller.evaluateQueue();

      expect(callbackSpy).toHaveBeenCalledTimes(1);
    });

    it('should retry failed callbacks', async () => {
      // Test retry logic
    });
  });
});
```

#### Integration Tests

Test interactions between components:

```typescript
describe('Timer API Integration', () => {
  let app: Express;
  let db: mongoose.Connection;

  beforeAll(async () => {
    db = await setupTestDatabase();
    app = await initializeApp();
  });

  afterAll(async () => {
    await db.close();
  });

  it('should create, retrieve, and delete timer via API', async () => {
    // POST /timer
    const createRes = await request(app)
      .post('/timer')
      .send({ duration: 60, payload: { test: true }, callback: 'http://test' });

    expect(createRes.status).toBe(201);
    const timerId = createRes.body._id;

    // GET /timer/:id
    const getRes = await request(app).get(`/timer/${timerId}`);
    expect(getRes.status).toBe(200);
    expect(getRes.body.payload).toEqual({ test: true });

    // DELETE /timer/:id
    const deleteRes = await request(app).delete(`/timer/${timerId}`);
    expect(deleteRes.status).toBe(200);
  });
});
```

#### End-to-End Tests

Test complete timer lifecycle with real callbacks:

```typescript
describe('Timer Callback E2E', () => {
  it('should fire callback after timer expires', async (done) => {
    const callbackServer = express();
    let callbackReceived = false;

    callbackServer.post('/callback', (req, res) => {
      callbackReceived = true;
      expect(req.body.payload).toEqual({ test: true });
      res.status(200).send();
      done();
    });

    const server = callbackServer.listen(3001);

    // Create timer with 1 second duration
    await timerClient.create({
      duration: 1,
      payload: { test: true },
      callback: 'http://localhost:3001/callback'
    });

    // Wait 2 seconds, callback should have fired
    setTimeout(() => {
      expect(callbackReceived).toBe(true);
      server.close();
    }, 2000);
  });
});
```

---

### 3. Retry Logic Implementation

**Design**:

```typescript
interface RetryStrategy {
  maxRetries: number;
  backoff: 'exponential' | 'linear' | 'constant';
  initialDelay: number;  // ms
  maxDelay: number;      // ms
  retryableStatuses: number[];  // HTTP status codes to retry
}

class CallbackExecutor {
  async executeWithRetry(
    timer: TimerDocument,
    strategy: RetryStrategy
  ): Promise<CallbackResult> {
    let lastError: Error | null = null;
    let delay = strategy.initialDelay;

    for (let attempt = 0; attempt <= strategy.maxRetries; attempt++) {
      try {
        const result = await this.executeCallback(timer);

        if (result.status >= 200 && result.status < 300) {
          return { success: true, status: result.status };
        }

        if (!strategy.retryableStatuses.includes(result.status)) {
          return { success: false, status: result.status, error: 'Non-retryable status' };
        }
      } catch (error) {
        lastError = error as Error;
      }

      // Wait before retry
      if (attempt < strategy.maxRetries) {
        await this.sleep(delay);
        delay = this.calculateNextDelay(delay, strategy);
      }
    }

    // All retries exhausted
    return {
      success: false,
      error: lastError?.message || 'Max retries exceeded',
      retries: strategy.maxRetries
    };
  }

  private calculateNextDelay(currentDelay: number, strategy: RetryStrategy): number {
    switch (strategy.backoff) {
      case 'exponential':
        return Math.min(currentDelay * 2, strategy.maxDelay);
      case 'linear':
        return Math.min(currentDelay + strategy.initialDelay, strategy.maxDelay);
      case 'constant':
        return currentDelay;
    }
  }
}
```

**Database Schema Update**:

```typescript
const timerSchema = new Schema({
  // ... existing fields ...

  retryCount: { type: Number, default: 0 },
  retryConfig: {
    maxRetries: { type: Number, default: 3 },
    backoff: { type: String, enum: ['exponential', 'linear', 'constant'], default: 'exponential' },
    initialDelay: { type: Number, default: 1000 },
    maxDelay: { type: Number, default: 30000 }
  },
  lastError: { type: String },
  status: {
    type: String,
    enum: ['pending', 'firing', 'completed', 'failed', 'dead-letter'],
    default: 'pending'
  }
});
```

---

### 4. Authentication & Authorization

**Recommended Approach: API Keys**

```typescript
// Middleware
const authenticateApiKey = async (
  req: Request,
  res: Response,
  next: NextFunction
) => {
  const apiKey = req.headers['x-api-key'];

  if (!apiKey) {
    return res.status(401).json({ error: 'API key required' });
  }

  const isValid = await validateApiKey(apiKey);

  if (!isValid) {
    return res.status(403).json({ error: 'Invalid API key' });
  }

  // Optionally attach user/tenant info
  req.apiKeyInfo = await getApiKeyInfo(apiKey);
  next();
};

// Apply to routes
app.use('/timer', authenticateApiKey);
```

**Advanced: Multi-Tenancy**

```typescript
interface ApiKey {
  key: string;
  tenantId: string;
  permissions: string[];
  rateLimit: number;  // requests per minute
}

// Scope timers to tenant
const createTimer = async (req: Request, res: Response) => {
  const timer = await TimerController.createTimer({
    ...req.body,
    tenantId: req.apiKeyInfo.tenantId  // Automatically add tenant
  });

  res.json(timer);
};

// Prevent cross-tenant access
const getTimer = async (req: Request, res: Response) => {
  const timer = await Timer.findOne({
    _id: req.params.id,
    tenantId: req.apiKeyInfo.tenantId  // Enforce tenant isolation
  });

  if (!timer) {
    return res.status(404).json({ error: 'Timer not found' });
  }

  res.json(timer);
};
```

---

### 5. Redis-Backed Queue (Optional)

**Benefits**:
- Multi-instance support (horizontal scaling)
- Persistent queue state
- Atomic operations

**Implementation**:

```typescript
class RedisQueue implements ITimerQueue {
  private client: RedisClient;
  private queueKey = 'lachesis:timer-queue';

  async add(timer: TimerDocument): Promise<void> {
    // Use sorted set with endTS as score
    await this.client.zadd(this.queueKey, timer.endTS, timer._id);
  }

  async getNext(): Promise<string | null> {
    // Get timer with lowest endTS (earliest expiration)
    const now = Date.now();
    const result = await this.client.zrangebyscore(
      this.queueKey,
      '-inf',
      now,
      'LIMIT',
      0,
      1
    );

    return result[0] || null;
  }

  async remove(timerId: string): Promise<void> {
    await this.client.zrem(this.queueKey, timerId);
  }

  async size(): Promise<number> {
    return await this.client.zcard(this.queueKey);
  }
}
```

---

### 6. Configuration Management

**Environment-Based Config**:

```typescript
// config/index.ts
import { z } from 'zod';

const configSchema = z.object({
  server: z.object({
    port: z.number().default(8080),
    cors: z.object({
      origins: z.array(z.string()).or(z.literal('*')),
    }),
  }),
  database: z.object({
    url: z.string().url(),
    poolSize: z.number().default(10),
  }),
  queue: z.object({
    maxSize: z.number().default(10000),
    refreshRate: z.number().default(1000 / 60),
    enableRedis: z.boolean().default(false),
    redisUrl: z.string().url().optional(),
  }),
  retry: z.object({
    maxRetries: z.number().default(3),
    backoffStrategy: z.enum(['exponential', 'linear', 'constant']).default('exponential'),
    initialDelay: z.number().default(1000),
    maxDelay: z.number().default(30000),
  }),
  logging: z.object({
    level: z.enum(['debug', 'info', 'warn', 'error']).default('info'),
    format: z.enum(['json', 'pretty']).default('json'),
  }),
  metrics: z.object({
    enabled: z.boolean().default(true),
    port: z.number().default(9090),
  }),
});

export type Config = z.infer<typeof configSchema>;

export const loadConfig = (): Config => {
  const raw = {
    server: {
      port: parseInt(process.env.PORT || '8080', 10),
      cors: {
        origins: process.env.CORS_URLS?.split(',') || '*',
      },
    },
    database: {
      url: process.env.MONGODB_URL || process.env.MONGODB_URI || '',
      poolSize: parseInt(process.env.DB_POOL_SIZE || '10', 10),
    },
    // ... other config
  };

  return configSchema.parse(raw);  // Validates and returns typed config
};
```

---

## Migration Path

### For Existing Users

**Step 1: Pre-Migration Checklist**
- [ ] Backup MongoDB database
- [ ] Document current timer count and queue size
- [ ] Note any custom configurations
- [ ] Test callback endpoints

**Step 2: Upgrade to v1.0.0**

```bash
# Option A: In-place upgrade (standalone)
npm install lachesis@1.0.0
npm run migrate  # Run migration script

# Option B: Install from monorepo
npm install @monorepo/lachesis-service@1.0.0
```

**Step 3: Update Configuration**

```diff
# .env (before)
PORT=8080
MONGODB_URL=mongodb://localhost:27017/lachesis
CORS_URLS=*

# .env (after)
PORT=8080
MONGODB_URL=mongodb://localhost:27017/lachesis
CORS_URLS=*

# New required settings
+ API_KEY=your-secret-api-key-here

# New optional settings (with defaults)
+ QUEUE_MAX_SIZE=100000
+ QUEUE_REFRESH_RATE=16.67
+ RETRY_MAX_RETRIES=3
+ RETRY_BACKOFF=exponential
+ LOG_LEVEL=info
+ METRICS_ENABLED=true
```

**Step 4: Update API Calls**

```diff
// Before (v0.1.x)
fetch('http://timer-server/timer', {
  method: 'POST',
  body: JSON.stringify({ duration: 60, payload: {}, callback: 'http://...' })
})

// After (v1.0.0)
fetch('http://timer-server/timer', {
  method: 'POST',
+ headers: { 'X-API-Key': 'your-api-key' },
  body: JSON.stringify({
    duration: 60,
    payload: {},
    callback: 'http://...',
+   retryConfig: { maxRetries: 3 }  // Optional
  })
})
```

**Step 5: Verify Migration**

```bash
# Check health
curl http://timer-server/health

# Check metrics
curl http://timer-server/metrics

# Create test timer
curl -X POST http://timer-server/timer \
  -H "X-API-Key: your-key" \
  -d '{"duration": 10, "payload": {"test": true}, "callback": "http://callback-url"}'
```

---

## Risk Assessment & Mitigation

### High-Risk Areas

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| **Breaking changes during TypeScript migration** | High | High | Maintain backward-compatible API, comprehensive tests |
| **Data loss during MongoDB schema update** | Medium | Critical | Migration script with rollback, database backups |
| **Performance regression from new features** | Medium | High | Benchmark before/after, load testing |
| **Queue desync after Redis integration** | Low | High | Thorough integration tests, gradual rollout |
| **Security vulnerabilities in dependencies** | Medium | High | Automated security scanning, regular updates |

### Mitigation Strategies

1. **Feature Flags**: Enable new features incrementally
   ```typescript
   if (config.features.enableRetryLogic) {
     await this.executeWithRetry(timer);
   } else {
     await this.executeCallback(timer);  // Old behavior
   }
   ```

2. **Canary Deployments**: Roll out to small percentage of traffic first

3. **Database Migrations**: Version-controlled migration scripts
   ```bash
   npm run migrate:up    # Apply migration
   npm run migrate:down  # Rollback migration
   ```

4. **Rollback Plan**: Document rollback procedure for each phase
   - Keep v0.1.x branch active
   - Tag releases for easy reversion
   - Maintain database backups

---

## Resource Requirements

### Development Time

| Phase | Duration | Effort (person-weeks) |
|-------|----------|----------------------|
| Phase 1 (Foundation) | 3 weeks | 3 weeks |
| Phase 2 (Feature Parity) | 3 weeks | 3 weeks |
| Phase 3 (Scalability) | 3 weeks | 2-3 weeks |
| Phase 4 (Integration) | 3 weeks | 2 weeks |
| **Total** | **12 weeks** | **10-11 weeks** |

**Assumptions**: 1 full-time developer, familiar with Node.js/TypeScript

### Infrastructure

**Development**:
- MongoDB 6.0+ instance
- Redis 7.0+ instance (optional)
- Node.js 20.x LTS

**Production**:
- Kubernetes cluster (or equivalent)
- Monitoring stack (Prometheus + Grafana)
- Logging aggregation (Loki, ELK, etc.)

---

## Success Metrics

### Quantitative Metrics

| Metric | Baseline (v0.1.x) | Target (v1.0.0) |
|--------|-------------------|-----------------|
| **Test Coverage** | 0% | 80%+ |
| **Max Timers** | 10,000 | 100,000+ |
| **API Latency (p95)** | ~100ms | <50ms |
| **Timer Accuracy** | ±500ms | ±100ms |
| **Callback Success Rate** | ~70% (no retries) | >95% (with retries) |
| **Security Vulnerabilities** | Unknown | 0 critical, 0 high |
| **Documentation Coverage** | 60% | 90%+ |

### Qualitative Metrics

- [ ] Developers can set up locally in < 10 minutes
- [ ] API is self-documenting (OpenAPI spec)
- [ ] Logs are structured and searchable
- [ ] Incidents can be debugged with distributed tracing
- [ ] New features can be added without breaking changes

---

## Next Steps

### Immediate Actions (Week 1)

1. **Review this roadmap** with stakeholders
2. **Set up project board** (GitHub Projects, Jira, etc.)
3. **Create git branch** for Phase 1 work
4. **Set up CI pipeline** for running tests
5. **Begin TypeScript migration** (start with models)

### Decision Points

Before starting each phase, confirm:
- [ ] Previous phase deliverables met
- [ ] No blocking issues from previous phase
- [ ] Resources allocated for upcoming phase
- [ ] Stakeholders approve moving forward

### Communication Plan

- **Weekly**: Progress updates (async, written)
- **Bi-weekly**: Demo of completed features
- **End of phase**: Retrospective and planning for next phase

---

## Appendix

### A. Recommended Dependencies

**Core**:
- `typescript` ^5.3.0
- `ts-node` ^10.9.0
- `express` ^4.18.0
- `mongoose` ^8.0.0
- `axios` ^1.6.0

**Validation**:
- `zod` ^3.22.0 (TypeScript-first schema validation)

**Logging**:
- `pino` ^8.16.0 (high-performance JSON logger)
- `pino-pretty` ^10.2.0 (dev pretty-printing)

**Metrics**:
- `prom-client` ^15.0.0 (Prometheus client)

**Testing**:
- `jest` ^29.7.0
- `@types/jest` ^29.5.0
- `ts-jest` ^29.1.0
- `supertest` ^6.3.0 (HTTP API testing)
- `@faker-js/faker` ^8.3.0 (test data generation)

**Security**:
- `helmet` ^7.1.0 (security headers)
- `express-rate-limit` ^7.1.0
- `express-mongo-sanitize` ^2.2.0

**Optional**:
- `ioredis` ^5.3.0 (Redis client)
- `bull` ^4.11.0 (Redis-based queue, alternative to custom queue)

### B. Monorepo Tool Comparison

| Feature | Turborepo | Nx | Lerna |
|---------|-----------|----|----|
| **Build Caching** | ✅ Excellent | ✅ Excellent | ❌ None |
| **Task Orchestration** | ✅ Simple | ✅ Advanced | ⚠️ Basic |
| **Learning Curve** | Low | Medium-High | Low |
| **Performance** | Fast | Fast | Slow |
| **Code Generation** | ❌ None | ✅ Yes | ❌ None |
| **Dependency Graph** | ⚠️ Basic | ✅ Advanced | ⚠️ Basic |
| **Best For** | TypeScript projects | Large orgs | Legacy projects |

**Recommendation**: **Turborepo** for simplicity and performance

### C. Database Migration Script Template

```typescript
// migrations/001-add-retry-fields.ts
import mongoose from 'mongoose';

export const up = async () => {
  const db = mongoose.connection.db;
  const timers = db.collection('timers');

  await timers.updateMany(
    { retryCount: { $exists: false } },
    {
      $set: {
        retryCount: 0,
        status: 'pending',
        retryConfig: {
          maxRetries: 3,
          backoff: 'exponential',
          initialDelay: 1000,
          maxDelay: 30000
        }
      }
    }
  );

  console.log('Migration 001 complete: Added retry fields');
};

export const down = async () => {
  const db = mongoose.connection.db;
  const timers = db.collection('timers');

  await timers.updateMany(
    {},
    {
      $unset: {
        retryCount: '',
        status: '',
        retryConfig: ''
      }
    }
  );

  console.log('Migration 001 rolled back: Removed retry fields');
};
```

### D. Useful Resources

**TypeScript**:
- [TypeScript Deep Dive](https://basarat.gitbook.io/typescript/)
- [Effective TypeScript](https://effectivetypescript.com/)

**Testing**:
- [Jest Documentation](https://jestjs.io/)
- [Testing Node.js Applications](https://testingjavascript.com/)

**Monorepos**:
- [Turborepo Handbook](https://turbo.build/repo/docs/handbook)
- [Nx Documentation](https://nx.dev/)

**MongoDB**:
- [Mongoose 8 Migration Guide](https://mongoosejs.com/docs/migrating_to_8.html)

**DevOps**:
- [Kubernetes Best Practices](https://kubernetes.io/docs/concepts/configuration/overview/)
- [The Twelve-Factor App](https://12factor.net/)

---

## Conclusion

This roadmap provides a comprehensive path to modernize Lachesis from a proof-of-concept into a production-ready, enterprise-grade timer service. By following the phased approach, you'll:

1. ✅ Eliminate technical debt
2. ✅ Add critical missing features (tests, types, retry logic)
3. ✅ Improve scalability and performance
4. ✅ Integrate seamlessly into your monorepo
5. ✅ Establish a solid foundation for future enhancements

**Estimated Timeline**: 12 weeks
**Estimated Effort**: 10-11 person-weeks
**Risk Level**: Medium (mitigated by phased approach)

The modernized Lachesis will be a **reliable, scalable, and maintainable** service suitable for production use in game servers, distributed systems, and workflow engines.

**Ready to begin? Start with Phase 1, Week 1: Testing Infrastructure.**
