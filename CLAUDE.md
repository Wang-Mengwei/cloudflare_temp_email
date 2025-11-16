# CLAUDE.md - AI Assistant Guide for Cloudflare Temporary Email

This document provides comprehensive guidance for AI assistants working with the Cloudflare Temporary Email codebase.

## Project Overview

**Cloudflare Temporary Email** is a full-featured, serverless temporary email service built entirely on Cloudflare's free infrastructure. It enables users to create instant disposable email addresses for receiving emails with advanced features like user management, email forwarding, Telegram integration, and administrative controls.

**Version:** 1.0.3
**License:** MIT
**Primary Language:** TypeScript (Backend), Vue 3 (Frontend), Rust (Email Parser)
**Package Manager:** pnpm 10.10.0+
**Deployment:** Cloudflare Workers (Backend) + Cloudflare Pages (Frontend)

---

## Repository Structure

```
cloudflare_temp_email/
├── worker/                 # Backend API (Cloudflare Workers, TypeScript)
├── frontend/               # Web UI (Vue 3 + Vite + TypeScript)
├── mail-parser-wasm/       # Email parser (Rust → WASM)
├── pages/                  # Cloudflare Pages middleware functions
├── vitepress-docs/         # Documentation site (VitePress)
├── smtp_proxy_server/      # Optional SMTP/IMAP proxy (Python)
├── db/                     # Database schema and migrations
├── scripts/                # Build and deployment scripts
├── .github/workflows/      # CI/CD workflows
└── CHANGELOG.md           # Version history
```

---

## Core Architecture

### Technology Stack

#### Backend (worker/)
- **Framework:** Hono (lightweight web framework for Cloudflare Workers)
- **Language:** TypeScript with ES Modules
- **Database:** Cloudflare D1 (SQLite-based serverless database)
- **Storage:** Cloudflare KV (settings, webhooks) + R2/S3 (attachments)
- **Email Parsing:** Rust WASM (mail-parser) + postal-mime fallback
- **Authentication:** JWT, OAuth2, WebAuthn/Passkeys
- **Key Dependencies:**
  - `hono@^4.9.0` - Web framework with middleware support
  - `@simplewebauthn/server@10.0.1` - Passkey authentication
  - `telegraf@4.16.3` - Telegram Bot API (patched)
  - `resend@^4.8.0` - Email sending service
  - `@aws-sdk/client-s3@^3.863.0` - S3 storage integration
  - `mimetext@^3.0.27` - Email composition

#### Frontend (frontend/)
- **Framework:** Vue 3 with Composition API
- **Build Tool:** Vite
- **Language:** TypeScript + JavaScript
- **UI Library:** Naive UI
- **State Management:** Pinia (via Vue reactivity)
- **Routing:** Vue Router
- **i18n:** vue-i18n (English + Chinese)
- **Key Dependencies:**
  - `vue@^3.5.18`
  - `naive-ui@^2.42.0` - Component library
  - `axios@^1.11.0` - HTTP client
  - `@vueuse/core@^12.8.2` - Composition utilities
  - `@wangeditor/editor@^5.1.23` - Rich text editor
  - `vite-plugin-pwa@^1.0.2` - Progressive Web App support

#### Email Parser (mail-parser-wasm/)
- **Language:** Rust
- **Target:** WebAssembly (wasm32-unknown-unknown)
- **Main Crate:** `mail-parser` - RFC-compliant email parsing
- **Bindings:** `wasm-bindgen` - Rust-JavaScript interop

### System Architecture

```
Email Routing (Cloudflare)
    ↓
Worker (Email Handler)
    ↓
[Parse Email (WASM)] → [Spam Detection] → [Auto-Reply] → [Webhook]
    ↓
D1 Database (raw_mails, address, users)
    ↓
Frontend (Vue 3 SPA)
```

**Data Flow:**
1. Incoming email received via Cloudflare Email Routing
2. Worker's email handler triggered with raw email
3. Email parsed using Rust WASM parser
4. Spam/junk detection applied
5. Email stored in D1 database
6. Auto-reply sent if configured
7. Webhooks triggered (if enabled)
8. Frontend fetches via REST API

---

## Key Components

### Backend Structure (worker/src/)

```
worker/src/
├── worker.ts              # Main entry point, Hono app setup, middleware
├── common.ts              # Database operations, shared utilities
├── utils.ts               # JWT, settings, validation helpers
├── constants.ts           # Application constants
├── scheduled.ts           # Cron jobs (cleanup, maintenance)
├── types.d.ts             # TypeScript global type definitions
│
├── admin_api/             # Admin-only endpoints
│   ├── admin_user_api.ts  # User management (CRUD, roles)
│   ├── admin_mail_api.ts  # Email management
│   ├── cleanup_api.ts     # Data cleanup operations
│   ├── db_api.ts          # Database admin (init, stats)
│   ├── worker_config.ts   # System configuration
│   ├── oauth2_settings.ts # OAuth2 provider config
│   ├── webhook_settings.ts# Webhook management
│   └── send_mail.ts       # Admin email sending
│
├── user_api/              # User account endpoints
│   ├── user.ts            # Login, register, JWT refresh
│   ├── oauth2.ts          # OAuth2 authentication flow
│   ├── passkey.ts         # WebAuthn passkey operations
│   ├── settings.ts        # User preferences
│   ├── bind_address.ts    # Email address binding
│   └── user_mail_api.ts   # User inbox access
│
├── mails_api/             # Email operations
│   ├── auto_reply.ts      # Auto-reply configuration
│   ├── send_mail_api.ts   # Email sending (SMTP/Resend)
│   ├── s3_attachment.ts   # S3 attachment storage
│   └── webhook_settings.ts# Per-address webhooks
│
├── email/                 # Email processing
│   ├── index.ts           # Main email handler
│   ├── auto_reply.ts      # Auto-reply logic
│   ├── black_list.ts      # Sender blacklist
│   ├── check_junk.ts      # Spam detection
│   └── check_attachment.ts# Attachment validation
│
├── telegram_api/          # Telegram integration
│   ├── telegram.ts        # Telegram Bot commands
│   ├── miniapp.ts         # Telegram Mini App API
│   ├── settings.ts        # Bot configuration
│   └── common.ts          # Shared Telegram utilities
│
├── i18n/                  # Internationalization
│   ├── en.ts              # English translations
│   ├── zh.ts              # Chinese translations
│   └── index.ts           # Language manager
│
└── models/                # Data models
    ├── passkey.ts         # Passkey types
    ├── webhook.ts         # Webhook types
    └── cleanup.ts         # Cleanup settings types
```

### Frontend Structure (frontend/src/)

```
frontend/src/
├── main.js                # Vue app initialization
├── App.vue                # Root component
├── router/index.js        # Route definitions
├── store/index.js         # Global state (Pinia)
├── i18n.ts                # i18n setup (vue-i18n)
│
├── api/
│   └── index.js           # Axios HTTP client
│
├── views/                 # Page components
│   ├── Index.vue          # Main inbox view
│   ├── User.vue           # User account view
│   ├── Admin.vue          # Admin panel
│   ├── Header.vue         # Navigation header
│   ├── Footer.vue         # Page footer
│   │
│   ├── admin/             # Admin panel pages
│   │   ├── UserAdmin.vue  # User management
│   │   ├── MailAdmin.vue  # Email management
│   │   ├── DataBaseAdmin.vue
│   │   ├── Settings*.vue  # Various settings pages
│   │   └── CleanupAdmin.vue
│   │
│   ├── index/             # User inbox features
│   │   ├── AccountSettings.vue
│   │   ├── AddressSettings.vue
│   │   ├── AutoReplySettings.vue
│   │   ├── SendMail.vue
│   │   ├── WebhookSettings.vue
│   │   └── ...
│   │
│   ├── user/              # User account pages
│   │   ├── Login.vue
│   │   ├── Register.vue
│   │   ├── AddressBinding.vue
│   │   └── ...
│   │
│   ├── common/            # Shared pages
│   │   ├── AppearanceSettings.vue
│   │   └── ...
│   │
│   └── telegram/          # Telegram Mini App
│       └── Index.vue
│
├── components/            # Reusable components
│   ├── MailBox.vue        # Email display
│   ├── SendBox.vue        # Email composer
│   ├── Turnstile.vue      # CAPTCHA widget
│   ├── WebhookComponent.vue
│   └── ShadowHtmlComponent.vue  # Sandboxed HTML
│
├── utils/                 # Utilities
│   ├── composables.js     # Vue composables
│   ├── email-parser.js    # Client-side parsing
│   └── index.ts           # Helper functions
│
├── models/                # TypeScript types
├── constant/              # App constants
└── public/                # Static assets
```

### Database Schema (db/schema.sql)

**Core Tables:**

| Table | Purpose | Key Columns |
|-------|---------|-------------|
| `raw_mails` | Stores raw email messages | `id`, `message_id`, `source`, `address`, `raw`, `created_at` |
| `address` | Email addresses created by users | `id`, `name` (unique), `created_at` |
| `users` | Registered user accounts | `id`, `user_email` (unique), `password`, `user_info` |
| `users_address` | Links users to addresses | `user_id`, `address_id` (unique) |
| `user_roles` | User role assignments | `user_id`, `role_text` |
| `user_passkeys` | WebAuthn passkeys | `user_id`, `passkey_id`, `passkey`, `counter` |
| `auto_reply_mails` | Auto-reply configurations | `address`, `subject`, `message`, `enabled` |
| `address_sender` | Sender access control | `address`, `balance`, `enabled` |
| `sendbox` | Sent email records | `address`, `raw`, `created_at` |
| `settings` | System configuration | `key`, `value` |

**Important Indexes:**
- All tables have indexed foreign keys
- `address.name`, `users.user_email` are unique and indexed
- `raw_mails.address` indexed for fast lookups

---

## Development Workflows

### Local Development Setup

**Prerequisites:**
- Node.js 20+
- pnpm 10.10.0+
- Wrangler CLI (`npm install -g wrangler`)
- Cloudflare account with Workers/D1/Pages enabled

**Backend (Worker):**
```bash
cd worker
pnpm install
cp wrangler.toml.example wrangler.toml  # Configure your settings
npm run dev  # Starts local dev server on http://localhost:8787
```

**Frontend:**
```bash
cd frontend
pnpm install
cp wrangler.toml.example wrangler.toml  # If deploying to Pages
npm run dev  # Starts Vite dev server on http://localhost:5173
```

**Email Parser (if modifying):**
```bash
cd mail-parser-wasm
cargo install wasm-pack
wasm-pack build --target web
```

### Build Commands

**Worker:**
```bash
npm run build   # Dry-run build to dist/ with minification
npm run deploy  # Deploy to Cloudflare Workers
npm run lint    # ESLint code quality check
```

**Frontend:**
```bash
npm run build              # Production build (requires backend URL)
npm run build:pages        # Cloudflare Pages build
npm run build:telegram     # Telegram Mini App variant
npm run preview            # Preview production build
npm run deploy             # Deploy to Cloudflare Pages
npm run deploy:telegram    # Deploy Telegram Mini App
```

### Git Workflow

**Branch Strategy:**
- `main` - Production-ready code
- Feature branches follow pattern: `claude/claude-md-*` or user-specific patterns
- Tags trigger production deployments (e.g., `v1.0.3`)

**Commit Conventions:**
- Use conventional commits format: `feat:`, `fix:`, `docs:`, etc.
- Include scope when relevant: `feat: telegram check address exists`
- Reference issues/PRs when applicable

**Deployment Triggers:**
- Tags matching `v*` trigger production deployments
- `workflow_dispatch` allows manual deployments
- See `.github/workflows/` for detailed CI/CD configuration

---

## Key Conventions and Patterns

### Code Style

**TypeScript/JavaScript:**
- **Module System:** ES Modules (`import`/`export`)
- **Indentation:** Tabs (detected in existing code)
- **Quotes:** Single quotes preferred
- **Semicolons:** Used consistently
- **Naming:**
  - `camelCase` for variables and functions
  - `PascalCase` for classes and Vue components
  - `UPPER_SNAKE_CASE` for constants
- **No ESLint config:** Follow existing patterns closely

**Vue 3:**
- **Composition API** preferred over Options API
- **Script setup** syntax: `<script setup>`
- **TypeScript** in `.vue` files: `<script setup lang="ts">`
- **Components:** Single-file components (`.vue`)
- **Props/Emits:** Define with TypeScript for type safety

**Database:**
- Use parameterized queries to prevent SQL injection
- Always use indexes on foreign keys and frequently queried columns
- Timestamps use SQLite's `DATETIME DEFAULT CURRENT_TIMESTAMP`

### Authentication & Authorization

**JWT Tokens:**
- Stored in `x-user-token` header
- Generated via `Jwt.sign()` with `JWT_SECRET` environment variable
- Expiration checked in middleware
- Auto-refresh when token expires within 7 days

**Admin Access:**
- Protected by `ADMIN_PASSWORDS` environment variable (comma-separated)
- Additional `PASSWORDS` for user-level access (if site is private)
- Middleware: `checkAdminAuth()` validates admin password

**OAuth2:**
- Supported providers: GitHub, Authentik, custom
- Configuration stored in `settings` table with `oauth2_` prefix
- JSONPath support for extracting user info from provider responses

**Passkeys (WebAuthn):**
- SimpleWebAuthn library for server/client operations
- Stored in `user_passkeys` table with counter for replay protection

### API Design

**Endpoint Structure:**
- `/api/*` - Public endpoints (email operations, address creation)
- `/user_api/*` - User account operations (requires JWT)
- `/admin/*` - Admin-only operations (requires admin password)
- `/telegram/*` - Telegram Bot/Mini App endpoints
- `/external/*` - External integrations (webhooks)
- `/open_api/*` - Public read-only APIs

**Response Format:**
```typescript
// Success
{ success: true, data: {...} }

// Error
{ error: "Error message" }
// OR
c.text("Error message", 400)  // Plain text with status code
```

**Pagination:**
```typescript
// List queries support offset/limit
const { offset, limit } = c.req.query();
// Use helper: handleListQuery(db, query, offset, limit)
```

### Middleware Patterns

**Global Middleware (worker.ts):**
1. CORS handling
2. Static asset serving (if `ASSETS` binding exists)
3. Language detection (`x-lang` header → context)
4. Rate limiting on sensitive endpoints
5. Database/KV availability checks
6. JWT secret validation

**JWT Middleware:**
```typescript
// Applied to protected routes
app.use('/api/*', jwt({ secret: c.env.JWT_SECRET }))
```

**Admin Authentication:**
```typescript
// Check admin password from header
const auth = await checkAdminAuth(c);
if (!auth) return c.text(c.get("lang") === "zh" ? "未授权" : "Unauthorized", 401);
```

### Internationalization (i18n)

**Backend:**
- Messages defined in `src/i18n/en.ts` and `src/i18n/zh.ts`
- Access via `i18n.getMessages(lang)`
- Language from `x-lang` header or `DEFAULT_LANG` env variable

**Frontend:**
- Uses `vue-i18n`
- Locale files in `src/locales/`
- Language switcher in UI
- Stored in browser localStorage

**Adding New Translations:**
1. Add key to both `en.ts` and `zh.ts`
2. Use descriptive keys: `EmailNotFoundMsg`, `InvalidPasswordMsg`
3. Backend: Access via `msgs.KeyName`
4. Frontend: Use `$t('key.name')` in templates

### Email Processing Pipeline

**Incoming Email Handler (email/index.ts):**
```typescript
1. Receive raw email from Cloudflare Email Routing
2. Parse with WASM parser (fallback to postal-mime)
3. Extract: from, to, subject, text, html, attachments
4. Check spam/junk (blacklist, keywords)
5. Store in raw_mails table
6. Process attachments (S3/R2 if configured)
7. Trigger auto-reply (if configured)
8. Send webhooks (if configured)
9. Telegram notification (if enabled)
```

**Email Sending (mails_api/send_mail_api.ts):**
```typescript
// Supports multiple backends:
- SMTP (via worker-mailer)
- Resend API (via resend SDK)

// DKIM signing supported
// Rate limiting via address_sender table (balance system)
```

### Security Considerations

**CRITICAL - Always Follow These:**

1. **SQL Injection Prevention:**
   ```typescript
   // GOOD
   await db.prepare("SELECT * FROM users WHERE email = ?").bind(email).first();

   // BAD - Never do this
   await db.exec(`SELECT * FROM users WHERE email = '${email}'`);
   ```

2. **XSS Prevention:**
   - Never render raw HTML without sanitization
   - Use `ShadowHtmlComponent.vue` for email HTML display (isolates styles)
   - Escape user input in Vue templates (automatic in `{{ }}`)

3. **CSRF Protection:**
   - JWT tokens required for state-changing operations
   - No cookie-based auth (CSRF not applicable)

4. **Rate Limiting:**
   - Enabled on `/api/new_address`, `/api/send_mail`, `/user_api/register`
   - Uses Cloudflare Rate Limiter binding
   - Key: `${path}|${clientIP}`

5. **Environment Variables:**
   - **Never commit** `wrangler.toml` files (git-ignored)
   - Secrets stored in Cloudflare Workers secrets, not code
   - Access via `c.env.VARIABLE_NAME`

6. **Attachment Security:**
   - Validate MIME types
   - Check file sizes
   - Use signed URLs for S3 (time-limited access)

7. **Spam Protection:**
   - Blacklist senders (email/black_list.ts)
   - Keyword filtering
   - Cloudflare Turnstile CAPTCHA support

### Configuration Management

**Environment Variables (wrangler.toml):**

**Required:**
- `JWT_SECRET` - JWT signing key
- `DATABASE` - D1 database binding
- `DEFAULT_LANG` - Default language (`en` or `zh`)

**Optional:**
- `ADMIN_PASSWORDS` - Comma-separated admin passwords
- `PASSWORDS` - Comma-separated user passwords (private mode)
- `ENABLE_USER_CREATE_EMAIL` - Allow users to create addresses
- `ENABLE_AUTO_JUNK_MAIL` - Auto-detect spam
- `ENABLE_WEBHOOK` - Enable webhook functionality
- `PREFIX` - Required prefix for email addresses
- `DOMAINS` - Comma-separated allowed domains
- `TURNSTILE_SECRET_KEY` - Cloudflare Turnstile secret
- `RESEND_API_KEY` - Resend API key for sending
- `S3_*` - S3 configuration (endpoint, region, bucket, etc.)

**Dynamic Settings (stored in D1 `settings` table):**
- Accessed via `getStringValue()`, `getBooleanValue()`, etc.
- Keys include: `oauth2_*`, `webhook_*`, `telegram_*`, `cleanup_*`
- Modified via admin panel or API

---

## Testing and Quality Assurance

**Current State:**
- No formal unit/integration tests
- Code quality maintained via:
  - ESLint linting (`npm run lint`)
  - TypeScript type checking
  - Manual testing in staging environments
  - CI/CD deployment checks

**When Making Changes:**
1. **Lint your code:** Run `npm run lint` before committing
2. **Test locally:** Use `npm run dev` and verify functionality
3. **Check TypeScript:** Ensure no type errors during build
4. **Test email flow:** If touching email logic, test with real emails
5. **Test all user roles:** Verify as anonymous, user, and admin
6. **Cross-browser testing:** Test UI in Chrome, Firefox, Safari

**Deployment Verification:**
- After deployment, check:
  - Email receiving works
  - Email sending works (if enabled)
  - User registration/login
  - Admin panel accessible
  - Telegram bot responsive (if enabled)

---

## Common Tasks and Patterns

### Adding a New API Endpoint

**Backend (worker/src/):**

1. **Choose the right module:**
   - Public API → `mails_api/` or new file in `src/`
   - User API → `user_api/`
   - Admin API → `admin_api/`

2. **Create endpoint:**
   ```typescript
   // In appropriate file, e.g., user_api/my_feature.ts
   import { Hono } from 'hono';

   export const api = new Hono<HonoCustomType>();

   api.post('/my_endpoint', async (c) => {
       const { param } = await c.req.json();
       const db = c.env.DB;

       // Validation
       if (!param) {
           return c.json({ error: "Missing parameter" }, 400);
       }

       // Database operation
       const result = await db.prepare(
           "SELECT * FROM table WHERE col = ?"
       ).bind(param).first();

       return c.json({ success: true, data: result });
   });
   ```

3. **Register in main router (worker.ts):**
   ```typescript
   import { api as myApi } from './my_feature';
   app.route('/api', myApi);
   ```

**Frontend (frontend/src/):**

1. **Add API call (api/index.js):**
   ```javascript
   export const myEndpoint = (param) => {
       return axios.post('/api/my_endpoint', { param });
   };
   ```

2. **Use in component:**
   ```vue
   <script setup>
   import { myEndpoint } from '../api';

   const handleClick = async () => {
       try {
           const { data } = await myEndpoint(value);
           // Handle response
       } catch (error) {
           console.error(error);
       }
   };
   </script>
   ```

### Adding Database Migrations

1. **Create migration file in `db/`:**
   ```bash
   # Name: db/2025_01_15_add_new_feature.sql
   ```

2. **Write SQL:**
   ```sql
   -- Add column to existing table
   ALTER TABLE users ADD COLUMN new_field TEXT;

   -- Create new table
   CREATE TABLE IF NOT EXISTS new_table (
       id INTEGER PRIMARY KEY,
       user_id INTEGER NOT NULL,
       created_at DATETIME DEFAULT CURRENT_TIMESTAMP
   );

   CREATE INDEX IF NOT EXISTS idx_new_table_user_id ON new_table(user_id);
   ```

3. **Apply migration:**
   ```bash
   # Using Wrangler
   wrangler d1 execute <DATABASE_NAME> --file=db/2025_01_15_add_new_feature.sql --remote
   ```

4. **Update `schema.sql`** to reflect the new state.

### Adding Internationalization

**Backend:**

1. **Add to both language files:**
   ```typescript
   // src/i18n/en.ts
   export const en = {
       // ...existing
       MyNewFeatureMsg: "My feature message",
   };

   // src/i18n/zh.ts
   export const zh = {
       // ...existing
       MyNewFeatureMsg: "我的功能消息",
   };
   ```

2. **Use in code:**
   ```typescript
   const msgs = i18n.getMessages(c.get("lang"));
   return c.text(msgs.MyNewFeatureMsg);
   ```

**Frontend:**

1. **Add to locale files:**
   ```javascript
   // Typically in component or centralized locale file
   {
       en: { myFeature: "My Feature" },
       zh: { myFeature: "我的功能" }
   }
   ```

2. **Use in template:**
   ```vue
   <template>
       <h1>{{ $t('myFeature') }}</h1>
   </template>
   ```

### Working with Cloudflare Bindings

**D1 Database:**
```typescript
const db = c.env.DB;
const results = await db.prepare("SELECT * FROM table").all();
```

**KV Storage:**
```typescript
const kv = c.env.KV;
await kv.put("key", "value");
const value = await kv.get("key");
```

**R2 Storage:**
```typescript
const r2 = c.env.R2;
await r2.put("filename", fileData);
const file = await r2.get("filename");
```

**Rate Limiter:**
```typescript
const limiter = c.env.RATE_LIMITER;
const { success } = await limiter.limit({ key: clientIP });
```

---

## Deployment Guide

### Manual Deployment

**Backend:**
```bash
cd worker
pnpm install
npm run deploy  # Requires Cloudflare API token
```

**Frontend:**
```bash
cd frontend
pnpm install
npm run build:pages
wrangler pages deploy ./dist --project-name=<PROJECT_NAME>
```

### CI/CD (GitHub Actions)

**Triggered by:**
- Tags matching `v*.*.*` (e.g., `v1.0.3`)
- Manual workflow dispatch

**Workflows:**

1. **backend_deploy.yaml** - Deploys Worker
   - Installs dependencies
   - Optionally builds frontend assets
   - Deploys via Wrangler
   - Secrets required: `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`

2. **frontend_deploy.yaml** - Deploys frontend to Pages
   - Builds main app and Telegram Mini App variant
   - Deploys to Cloudflare Pages
   - Secrets required: `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`

3. **docs_deploy.yml** - Deploys documentation
4. **smtp_proxy_server.yml** - Builds Docker image for SMTP proxy

**Required GitHub Secrets:**
- `CLOUDFLARE_API_TOKEN`
- `CLOUDFLARE_ACCOUNT_ID`
- Any environment-specific secrets referenced in workflows

### Environment-Specific Builds

**Frontend Build Modes:**
- `prod` - Production build for self-hosted deployments
- `example` - Example/demo build
- `pages` - Cloudflare Pages build
- Telegram variants use `VITE_IS_TELEGRAM=true`

**Backend Configurations:**
- Production uses environment variables from Cloudflare Workers dashboard
- Local development uses `wrangler.toml` (git-ignored)

---

## Troubleshooting Common Issues

### Worker Deployment Fails

**Issue:** Wrangler deployment fails with "Script startup exceeded CPU time limit"

**Solution:**
- Check for large dependencies
- Verify WASM modules are properly compiled
- Use `--minify` flag for production builds

### Email Not Received

**Checklist:**
1. Email routing configured in Cloudflare dashboard?
2. Worker email handler bound to routing?
3. Database accessible (`c.env.DB` exists)?
4. Check email address exists in `address` table
5. Review Worker logs in Cloudflare dashboard

### JWT Authentication Fails

**Common Causes:**
- `JWT_SECRET` not set or mismatched
- Token expired (check `exp` claim)
- Token not sent in `x-user-token` header
- Invalid token format

**Debug:**
```typescript
// In worker, add logging
console.log('JWT Secret exists:', !!c.env.JWT_SECRET);
console.log('Token:', c.req.header('x-user-token'));
```

### Frontend Can't Connect to Backend

**Check:**
1. Backend URL configured correctly (Vite env variables)
2. CORS enabled in worker (should be by default)
3. API endpoints match (e.g., `/api/endpoint`)
4. Network tab shows requests hitting correct URL

### Database Locked Errors

**Cause:** D1 concurrent write operations

**Solution:**
- Wrap related operations in transactions
- Avoid parallel writes to same table
- Use prepared statements for better performance

### Telegram Bot Not Responding

**Checklist:**
1. `TELEGRAM_BOT_TOKEN` set in environment
2. Webhook URL configured correctly
3. Telegram API reachable from Worker
4. Check Worker logs for errors
5. Verify bot commands registered with BotFather

---

## Advanced Topics

### Custom Email Domains

**Setup:**
1. Add domain to Cloudflare
2. Configure Email Routing for domain
3. Add domain to `DOMAINS` environment variable
4. Update frontend domain selector if needed

### S3/R2 Attachment Storage

**Configuration:**
```toml
# wrangler.toml
[vars]
S3_ENDPOINT = "https://s3.amazonaws.com"
S3_REGION = "us-east-1"
S3_BUCKET = "my-email-attachments"
S3_ACCESS_KEY_ID = "..."  # Use secret for production
S3_SECRET_ACCESS_KEY = "..."  # Use secret for production
```

**Access Pattern:**
- Uploads generate signed URLs (1-hour expiration)
- Files stored with key: `{address}/{message_id}/{filename}`

### Webhook System

**Backend Implementation:**
- Webhooks stored in KV: `webhook:{address}`
- Triggered after email processing
- Retries on failure (configurable)
- Supports custom headers and payloads

**Payload Format:**
```json
{
    "event": "email.received",
    "address": "user@domain.com",
    "from": "sender@example.com",
    "subject": "Email subject",
    "timestamp": "2025-01-15T10:00:00Z"
}
```

### OAuth2 Integration

**Adding New Provider:**

1. **Register OAuth2 app** with provider
2. **Configure in admin panel:**
   - Client ID
   - Client Secret
   - Authorization URL
   - Token URL
   - User Info URL
   - Scopes
   - JSONPath for extracting email/name

3. **User flow:**
   - User clicks "Login with Provider"
   - Redirected to provider authorization
   - Callback to `/user_api/oauth2/callback`
   - User created/logged in automatically

### Telegram Mini App

**Special Build:**
```bash
npm run build:telegram
```

**Differences from main app:**
- Telegram-specific UI adjustments
- Uses Telegram user authentication
- Integration with Telegram Bot commands
- Deployed to separate Pages project

---

## Best Practices for AI Assistants

### When Making Code Changes

1. **Read before writing:** Always read the file you're modifying
2. **Follow existing patterns:** Match indentation, naming, structure
3. **Test database changes:** Verify SQL syntax before deploying
4. **Update both languages:** If adding i18n messages
5. **Consider backwards compatibility:** Don't break existing APIs
6. **Security first:** Validate input, use parameterized queries
7. **Check dependencies:** Ensure new packages are necessary and well-maintained

### Code Review Checklist

- [ ] SQL queries use parameter binding (`?` placeholders)
- [ ] User input validated before use
- [ ] Error messages internationalized
- [ ] TypeScript types defined for new data structures
- [ ] API responses follow existing format
- [ ] No secrets hardcoded in code
- [ ] Database indexes added for new query patterns
- [ ] Frontend components use Composition API
- [ ] Accessibility considered (ARIA labels, keyboard nav)
- [ ] Mobile responsive (if UI changes)

### Communication Best Practices

When explaining changes to users:
- **Be specific:** Reference file paths and line numbers
- **Show examples:** Include code snippets for clarity
- **Explain trade-offs:** Discuss alternative approaches
- **Link to docs:** Reference official Cloudflare/Vue docs when relevant
- **Test instructions:** Provide clear steps to verify changes

---

## Quick Reference

### Useful Commands

```bash
# Worker development
cd worker && npm run dev

# Frontend development
cd frontend && npm run dev

# Build worker
cd worker && npm run build

# Deploy worker
cd worker && npm run deploy

# Build frontend
cd frontend && npm run build:pages

# Deploy frontend
cd frontend && wrangler pages deploy ./dist

# Lint code
npm run lint

# D1 database operations
wrangler d1 execute <DB_NAME> --command="SELECT * FROM users"
wrangler d1 execute <DB_NAME> --file=db/schema.sql --remote

# Check Wrangler version
wrangler --version

# Login to Cloudflare
wrangler login
```

### Key Files Reference

| File | Purpose |
|------|---------|
| `worker/src/worker.ts` | Main backend entry point |
| `worker/src/email/index.ts` | Email processing handler |
| `frontend/src/main.js` | Frontend app initialization |
| `frontend/src/router/index.js` | Route definitions |
| `db/schema.sql` | Database schema |
| `CHANGELOG.md` | Version history |
| `.github/workflows/backend_deploy.yaml` | Backend CI/CD |
| `.github/workflows/frontend_deploy.yaml` | Frontend CI/CD |

### Important URLs

- **Documentation:** https://temp-mail-docs.awsl.uk
- **GitHub:** https://github.com/dreamhunter2333/cloudflare_temp_email
- **Cloudflare Workers Docs:** https://developers.cloudflare.com/workers/
- **Hono Docs:** https://hono.dev/
- **Vue 3 Docs:** https://vuejs.org/
- **Naive UI Docs:** https://www.naiveui.com/

---

## Version History

**Current Version:** 1.0.3 (as of this document)

**Recent Changes:**
- v1.0.3: Fixed GitHub Actions deployment, Telegram random domain
- v1.0.2: Fixed OAuth2 login issues
- v1.0.1: Added minimalist homepage mode, OAuth2 default role fix
- v1.0.0: User inbox viewing, advanced cleanup features, IMAP proxy fixes

See [CHANGELOG.md](CHANGELOG.md) for complete history.

---

## Support and Community

- **Telegram Community:** https://t.me/cloudflare_temp_email
- **Issues:** Report bugs and request features on GitHub
- **Documentation:** Full deployment guides at https://temp-mail-docs.awsl.uk

---

**Last Updated:** 2025-01-15
**Document Version:** 1.0
**Maintained by:** AI assistants working with this codebase should keep this document updated when significant architectural changes occur.
