# ExcelKidsHub Development Setup

## Complete Application Flow

This document explains the complete flow from the main website login to the Reading Studio, and how to run the entire application locally for development.

---

## Architecture Overview

ExcelKidsHub consists of three main components:

1. **Main Website** (excelkidshub.github.io) - Landing page, marketing, user login, dashboard
2. **Backend API** (excelkidshub-server) - Spring Boot REST API, authentication, subscription management
3. **Reading Studio** (excelkidshub-reading-studio) - Static HTML phonics workbook with course content

---

## Complete User Flow

### 1. User Discovery & Registration
- User visits: `https://excelkidshub.in/` (Main Website)
- User browses courses, pricing, and features
- User registers for an account via `/register.html`
- Backend creates user account in PostgreSQL database

### 2. User Login
- User visits: `https://excelkidshub.in/login.html`
- User enters email and password
- Frontend sends: `POST /api/auth/login` to Backend API
- Backend validates credentials, generates JWT token (24-hour expiry)
- Backend returns: `{ token, user, subscription }`
- Frontend stores JWT in `sessionStorage`

### 3. Dashboard Access
- User is redirected to: `https://excelkidshub.in/dashboard/index.html`
- Dashboard calls: `GET /api/auth/me` to fetch user details
- Dashboard calls: `GET /api/progress/summary` to fetch progress
- Dashboard displays: Available courses, subscription status, progress

### 4. Course Access
- User clicks on a course (e.g., "Level 1 Phonics")
- Dashboard generates URL with token: `https://read.excelkidshub.in/phonics/level-1/index.html?token=JWT_TOKEN`
- User is redirected to Reading Studio

### 5. Reading Studio Authorization (PHASE 1 OPTIMIZATION)
- Reading Studio auth-guard extracts token from URL parameter
- Token is stored in `sessionStorage` and URL is cleaned
- **First Page Load**: 
  - Auth-guard calls: `GET /api/courses/phonics/level-1/check`
  - Backend validates JWT and subscription
  - Backend returns: `{ allowed: true, courseId: 123, reason: null }`
  - **Phase 1 Enhancement**: Entitlement is cached in `sessionStorage` with 10-minute TTL
- **Subsequent Page Navigation**:
  - Auth-guard checks for valid cached entitlement
  - If cache valid: No API call, immediate page access
  - If cache expired: Fresh API call to `/api/courses/{slug}/check`
- **Progress Saving**:
  - Progress.js reuses cached courseId from entitlement
  - Calls: `POST /api/progress/save` with `{ courseId, pageNumber }`
  - Backend validates course access server-side
  - Backend saves progress to database

### 6. Logout
- User clicks logout in main website or dashboard
- Frontend clears: JWT token, user data, session storage
- Reading Studio clears: JWT, entitlement caches, course caches
- User is redirected to login page

---

## Local Development Setup

### Prerequisites

- **Node.js** (v18+) - for proxy server
- **Python** (v3.8+) - for static file servers
- **Java 21** - for Spring Boot backend
- **Maven 3.8+** - for building Spring Boot
- **PostgreSQL** - for database (local: excelkidshub, user: postgres, password: postgres)

---

## Step-by-Step Local Development Startup

### 1. Start Backend API (Spring Boot)

**Location**: `excelkidshub-server/`

**Port**: 9090 (dev configuration)

**Environment Variables**:
```bash
DATABASE_URL=jdbc:postgresql://localhost:5432/excelkidshub
DATABASE_USERNAME=postgres
DATABASE_PASSWORD=postgres
JWT_SECRET=devlocalonlysecret1234567890abcdef1234567890abcdef12345678901234
RAZORPAY_KEY_ID=rzp_test_TNCB78meaMQa4I
RAZORPAY_KEY_SECRET=w8mOWnevo1K6wTVEmXrOvkHz
RAZORPAY_WEBHOOK_SECRET=placeholder_webhook_secret
SPRING_PROFILES_ACTIVE=dev
```

**Start Command**:
```bash
cd excelkidshub-server
mvn clean compile spring-boot:run
```

**Or use provided script**:
```bash
cd ..
start-backend.bat  # Windows
start-backend.ps1  # PowerShell
```

**Verification**: Backend should start on `http://localhost:9090`

---

### 2. Start Main Website Proxy Server

**Location**: `excelkidshub.github.io/`

**Port**: 3000 (proxy to backend)

**Purpose**: Proxies API calls from main website to backend to avoid CORS

**Start Command**:
```bash
cd excelkidshub.github.io
node proxy-server.js
```

**Or use provided script**:
```bash
cd excelkidshub.github.io
start-server.bat
```

**Verification**: Proxy should start on `http://localhost:3000`

---

### 3. Start Main Website Static Server

**Location**: `excelkidshub.github.io/`

**Port**: 8000 (static HTML/CSS/JS)

**Start Command**:
```bash
cd excelkidshub.github.io
python -m http.server 8000
```

**Or use provided script** (starts both proxy and static server):
```bash
cd excelkidshub.github.io
start-server.bat
```

**Verification**: Main website available at `http://localhost:8000`

---

### 4. Start Reading Studio Server

**Location**: `excelkidshub-reading-studio/`

**Port**: 3001 (static HTML/CSS/JS)

**Start Command**:
```bash
cd excelkidshub-reading-studio
python server.py
```

**Or use provided script**:
```bash
cd excelkidshub-reading-studio
start.bat
```

**Verification**: Reading Studio available at `http://localhost:3001`

---

## Local Development URLs

| Component | Local URL | Purpose |
|-----------|-----------|---------|
| Main Website | http://localhost:8000 | Landing page, login, dashboard |
| Website Proxy | http://localhost:3000 | API proxy to backend |
| Backend API | http://localhost:9090 | Spring Boot REST API |
| Reading Studio | http://localhost:3001 | Phonics workbook content |

---

## Configuration Files

### Backend Configuration

**File**: `excelkidshub-server/src/main/resources/application-dev.yml`

**Key Settings**:
- `server.port: 9090` - Backend API port
- `spring.datasource.url` - PostgreSQL connection
- `app.jwt.secret` - JWT signing secret
- `app.frontend.read-url` - Reading Studio URL (http://localhost:8081)
- `app.cors.allowed-origins` - CORS allowed origins

### Main Website Configuration

**File**: `excelkidshub.github.io/config.js`

**Key Settings**:
- `API_BASE_URL` - Backend API URL (http://localhost:3000 for dev)
- `READ_BASE_URL` - Reading Studio URL (http://localhost:8081 for dev)
- `REDIRECT_AFTER_LOGIN` - Post-login redirect

**File**: `excelkidshub.github.io/proxy-server.js`

**Key Settings**:
- `PORT: 3000` - Proxy server port
- `TARGET_API` - Backend API target (http://localhost:9090/api for dev)

### Reading Studio Configuration

**File**: `excelkidshub-reading-studio/shared/js/studio-config.js`

**Key Settings**:
- `API_BASE_URL` - Backend API URL (http://localhost:9090/api for dev)
- `MAIN_SITE_URL` - Main website URL (http://localhost:8000 for dev)
- `ENTITLEMENT_TTL` - Cache TTL (10 minutes = 600000ms)

---

## Testing the Complete Flow

### 1. Test Main Website
1. Open browser to `http://localhost:8000`
2. Verify landing page loads
3. Navigate to `http://localhost:8000/login.html`
4. Log in with test credentials
5. Verify redirect to dashboard

### 2. Test Dashboard
1. Verify dashboard loads with user data
2. Check that subscription status is displayed
3. Verify progress summary is shown
4. Click on a course to access Reading Studio

### 3. Test Reading Studio Authorization (PHASE 1)
1. Verify redirect to Reading Studio with token
2. Open DevTools Network tab
3. Verify first page load calls `/api/courses/{slug}/check`
4. Navigate to subsequent pages
5. **Verify NO additional `/api/courses/{slug}/check` calls** (cache working)
6. Check Console for `[auth-guard] Using cached entitlement` messages
7. Verify progress saves without additional course checks

### 4. Test Cache Isolation
1. Access Level 1, verify cache works
2. Navigate to Level 2
3. Verify fresh `/api/courses/{slug}/check` call (Level 1 cache doesn't authorize Level 2)

### 5. Test Logout
1. Logout from main website
2. Verify sessionStorage cleared
3. Verify Reading Studio caches cleared
4. Verify redirect to login page

---

## Development Scripts

### Quick Start All Services

**Windows**:
```bash
# Terminal 1: Backend
cd excelkidshub-server
start-backend.bat

# Terminal 2: Main Website
cd excelkidshub.github.io
start-server.bat

# Terminal 3: Reading Studio
cd excelkidshub-reading-studio
start.bat
```

### Stop All Services

Press `Ctrl+C` in each terminal window to stop individual services.

---

## Database Setup

### Local PostgreSQL Database

**Database Name**: `excelkidshub`

**Username**: `postgres`

**Password**: `postgres`

**Connection URL**: `jdbc:postgresql://localhost:5432/excelkidshub`

### Flyway Migrations

Spring Boot automatically runs Flyway migrations on startup when `spring.flyway.enabled: true` in `application-dev.yml`.

Migrations are located in: `excelkidshub-server/src/main/resources/db/migration/`

---

## Phase 1 Implementation Details

### Entitlement Caching

**Purpose**: Reduce database calls during Reading Studio page navigation

**Implementation**:
- Cache entitlement in `sessionStorage` with key `studio_entitlement_{courseSlug}`
- Cache structure: `{ allowed, reason, courseId, courseSlug, expiresAt, cachedAt }`
- TTL: 10 minutes (configurable via `ENTITLEMENT_TTL`)
- Course isolation: Each course has separate cache key

**Files Modified**:
- `excelkidshub-reading-studio/shared/js/studio-config.js` - Added TTL configuration
- `excelkidshub-reading-studio/shared/js/auth-guard.js` - Added cache management
- `excelkidshub-reading-studio/shared/js/progress.js` - Reuses cached entitlement

**Expected Impact**:
- 60-70% reduction in database queries during page navigation
- Faster page loads (no server round-trip for authorization)
- Server authority maintained for all protected operations

---

## Troubleshooting

### Backend Won't Start

**Issue**: Java 21 not found or JAVA_HOME not set

**Solution**:
```bash
set JAVA_HOME=C:\Program Files\Java\jdk-21
set PATH=C:\Program Files\Java\jdk-21\bin;%PATH%
```

### Proxy Server Won't Start

**Issue**: Node.js not installed

**Solution**: Install Node.js from https://nodejs.org/

### Port Already in Use

**Issue**: Port 9090, 3000, 8000, or 8081 already in use

**Solution**: Kill the process using the port:
```bash
netstat -ano | findstr :9090
taskkill /PID <PID> /F
```

### CORS Errors

**Issue**: Frontend cannot connect to backend

**Solution**: Ensure proxy server is running and CORS headers are set correctly in backend configuration.

### Reading Studio Won't Load

**Issue**: Auth-guard redirect loops

**Solution**: Check that JWT token is valid and backend is accessible. Verify network tab for failed API calls.

---

## Production Configuration

### Production URLs

| Component | Production URL |
|-----------|----------------|
| Main Website | https://excelkidshub.in |
| Backend API | https://api.excelkidshub.in/api |
| Reading Studio | https://read.excelkidshub.in |

### Environment Variables (Production)

Set these in production environment (not in code):
- `DATABASE_URL` - Production PostgreSQL connection
- `DATABASE_USERNAME` - Production database user
- `DATABASE_PASSWORD` - Production database password
- `JWT_SECRET` - Production JWT signing secret (use strong random string)
- `RAZORPAY_KEY_ID` - Production Razorpay key
- `RAZORPAY_KEY_SECRET` - Production Razorpay secret
- `RAZORPAY_WEBHOOK_SECRET` - Production webhook secret

### Deployment

**Main Website**: Deployed to Vercel via Git integration
**Backend API**: Deployed to Oracle Cloud VPS
**Reading Studio**: Deployed to Vercel as static site

---

## Security Considerations

### JWT Security

- JWT tokens are stored in `sessionStorage` (cleared on tab close)
- JWT expires after 24 hours
- Backend validates JWT signature on every request
- JWT secret must be kept secret and use strong random strings

### Entitlement Cache Security

- Client-side cache is optimization, not authority
- Server validates all protected operations (progress save, activity completion)
- Cache has short TTL (10 minutes) to limit stale entitlement risk
- Course-specific cache keys prevent cross-course authorization
- All sensitive data cleared on logout

### HTTPS in Production

- All production URLs use HTTPS
- SSL/TLS certificates managed by hosting providers
- Never commit production secrets to Git

---

## Monitoring and Debugging

### Backend Logs

Spring Boot logs to console with level DEBUG in dev configuration.

### Frontend Logs

Browser Console (F12) shows:
- `[auth-guard]` messages for authorization flow
- `[progress]` messages for progress tracking
- Network tab shows API calls and responses

### Database Queries

Enable SQL logging in `application-dev.yml`:
```yaml
spring:
  jpa:
    show-sql: true
    properties:
      hibernate:
        format_sql: true
```

---

## Contributing

### Code Style

- Backend: Follow Spring Boot conventions
- Frontend: Follow project coding standards (see AGENTS.md)
- Use meaningful variable and function names
- Add comments for complex logic

### Testing

- Test locally before committing
- Verify all user flows work correctly
- Check console for errors
- Test on multiple browsers if possible

### Documentation

- Update this file when architecture changes
- Update README.md for component-specific changes
- Document any new environment variables

---

## Support

For issues or questions:
1. Check this START.md file
2. Check component-specific README files
3. Check architect.md for architecture decisions
4. Review code comments and JSDoc

---

## Summary

The ExcelKidsHub application consists of three components that work together:

1. **Main Website** (Port 8000) - User interface, login, dashboard
2. **Backend API** (Port 9090) - Authentication, authorization, data management
3. **Reading Studio** (Port 8081) - Course content with Phase 1 entitlement caching

Start all three components for complete local development, test the complete flow from login to Reading Studio access, and verify the Phase 1 caching optimization is working correctly.