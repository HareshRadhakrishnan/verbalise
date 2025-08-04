# Verbalise Browser Extension - Product Requirements Document (PRD)

## Table of Contents
1. [Project Overview](#project-overview)
2. [Technical Stack](#technical-stack)
3. [Project Structure](#project-structure)
4. [Core Functionalities](#core-functionalities)
5. [User Authentication & Authorization](#user-authentication--authorization)
6. [Backend API Specifications](#backend-api-specifications)
7. [Browser Extension Specifications](#browser-extension-specifications)
8. [Web Application Specifications](#web-application-specifications)
9. [Database Schema](#database-schema)
10. [Security Requirements](#security-requirements)
11. [Performance Requirements](#performance-requirements)
12. [User Experience Requirements](#user-experience-requirements)
13. [Error Handling & Fallbacks](#error-handling--fallbacks)
14. [Testing Requirements](#testing-requirements)
15. [Deployment & DevOps](#deployment--devops)

## Project Overview

**Product Name:** Verbalise  
**Product Type:** Browser Extension with Web Application  
**Primary Goal:** Enhance text input and content creation workflows by providing AI-powered text rewriting with customizable tones

### Vision Statement
Empower users to transform their writing instantly by selecting text within any editable field, right-clicking, and choosing from predefined or custom tones to rewrite content using AI-powered copywriting in seconds.

### Success Metrics
- User engagement: Daily active users using tone rewriting
- Performance: Text rewriting response time < 2 seconds
- User satisfaction: Extension rating > 4.5 stars
- Conversion: Freemium to paid plan conversion rate

## Technical Stack

### Backend
- **Framework:** NestJS
- **Database:** PostgreSQL
- **ORM:** Prisma
- **Authentication:** JWT tokens
- **API Integration:** OpenAI API
- **Hosting:** Cloud platform (AWS/GCP/Azure)

### Web Application
- **Framework:** Next.js 14+ (App Router)
- **UI Components:** shadcn/ui
- **Styling:** Tailwind CSS
- **Icons:** Lucide React
- **State Management:** React Context/Zustand
- **Authentication:** NextAuth.js

### Browser Extension
- **Manifest:** Manifest V3
- **Framework:** Vanilla JavaScript/TypeScript
- **Build Tool:** Webpack/Vite
- **Supported Browsers:** Chrome, Firefox, Safari, Edge

## Project Structure

```
Verbalise/
│
├── verbalise-backend/
│   ├── src/
│   │   ├── auth/
│   │   │   ├── auth.controller.ts
│   │   │   ├── auth.service.ts
│   │   │   ├── auth.module.ts
│   │   │   ├── guards/
│   │   │   └── strategies/
│   │   ├── users/
│   │   │   ├── users.controller.ts
│   │   │   ├── users.service.ts
│   │   │   ├── users.module.ts
│   │   │   └── dto/
│   │   ├── tones/
│   │   │   ├── tones.controller.ts
│   │   │   ├── tones.service.ts
│   │   │   ├── tones.module.ts
│   │   │   └── dto/
│   │   ├── rewrite/
│   │   │   ├── rewrite.controller.ts
│   │   │   ├── rewrite.service.ts
│   │   │   ├── rewrite.module.ts
│   │   │   └── dto/
│   │   ├── subscriptions/
│   │   │   ├── subscriptions.controller.ts
│   │   │   ├── subscriptions.service.ts
│   │   │   ├── subscriptions.module.ts
│   │   │   └── dto/
│   │   ├── openai/
│   │   │   ├── openai.service.ts
│   │   │   └── openai.module.ts
│   │   ├── common/
│   │   │   ├── decorators/
│   │   │   ├── filters/
│   │   │   ├── guards/
│   │   │   ├── interceptors/
│   │   │   └── pipes/
│   │   ├── config/
│   │   │   ├── database.config.ts
│   │   │   ├── openai.config.ts
│   │   │   └── auth.config.ts
│   │   ├── app.module.ts
│   │   └── main.ts
│   ├── prisma/
│   │   ├── schema.prisma
│   │   ├── migrations/
│   │   └── seed.ts
│   ├── test/
│   ├── package.json
│   ├── nest-cli.json
│   ├── tsconfig.json
│   └── .env.example
│
├── verbalise-extension/
│   ├── manifest.json
│   ├── src/
│   │   ├── background/
│   │   │   └── background.js
│   │   ├── content/
│   │   │   ├── content.js
│   │   │   ├── context-menu.js
│   │   │   ├── text-selection.js
│   │   │   └── ui-injection.js
│   │   ├── popup/
│   │   │   ├── popup.html
│   │   │   ├── popup.js
│   │   │   └── popup.css
│   │   ├── options/
│   │   │   ├── options.html
│   │   │   ├── options.js
│   │   │   └── options.css
│   │   ├── utils/
│   │   │   ├── api.js
│   │   │   ├── auth.js
│   │   │   ├── storage.js
│   │   │   └── constants.js
│   │   └── assets/
│   │       ├── icons/
│   │       ├── styles/
│   │       └── images/
│   ├── dist/
│   ├── webpack.config.js
│   ├── package.json
│   └── tsconfig.json
│
└── verbalise-webapp/
    ├── app/
    │   ├── (auth)/
    │   │   ├── login/
    │   │   ├── register/
    │   │   └── layout.tsx
    │   ├── (dashboard)/
    │   │   ├── dashboard/
    │   │   ├── tones/
    │   │   ├── usage/
    │   │   ├── billing/
    │   │   └── layout.tsx
    │   ├── api/
    │   │   ├── auth/
    │   │   └── webhook/
    │   ├── globals.css
    │   ├── layout.tsx
    │   └── page.tsx
    ├── components/
    │   ├── ui/ (shadcn components)
    │   ├── auth/
    │   ├── dashboard/
    │   ├── tones/
    │   └── common/
    ├── lib/
    │   ├── auth.ts
    │   ├── db.ts
    │   ├── utils.ts
    │   └── validations.ts
    ├── hooks/
    ├── types/
    ├── public/
    ├── package.json
    ├── next.config.js
    ├── tailwind.config.js
    └── tsconfig.json
```

## Core Functionalities

### 1. Text Selection and Context Menu

**Requirement ID:** CF-001  
**Priority:** P0 (Critical)

#### Functionality
- Users can select text within any editable field (textareas, input fields, content-editable divs)
- Right-click on selected text triggers custom context menu
- Context menu displays available tones for text rewriting

#### Acceptance Criteria
- ✅ Text selection works across all major websites and web applications
- ✅ Context menu appears within 100ms of right-click
- ✅ Context menu is visually distinct and branded
- ✅ Menu items are loaded dynamically from user's available tones
- ✅ Menu dismisses appropriately when clicking outside or pressing ESC

#### Technical Requirements
- Content script injection across all websites
- Event listeners for text selection and right-click events
- DOM manipulation for context menu rendering
- Cross-site compatibility testing required

### 2. Tone Management System

**Requirement ID:** CF-002  
**Priority:** P0 (Critical)

#### Functionality
- Predefined tones available out-of-the-box
- Users can create custom tones with specific prompts
- Tones stored as Name-Prompt pairs in database
- Real-time synchronization between web app and extension

#### Default Tones
1. **Professional** - "Rewrite this text in a professional, business-appropriate tone"
2. **Casual** - "Rewrite this text in a casual, friendly conversational tone"
3. **Formal** - "Rewrite this text in a formal, academic tone"
4. **Persuasive** - "Rewrite this text to be more persuasive and compelling"
5. **Concise** - "Rewrite this text to be more concise while maintaining meaning"
6. **Friendly** - "Rewrite this text in a warm, friendly tone"
7. **Creative** - "Rewrite this text in a creative, engaging manner"

#### Acceptance Criteria
- ✅ Default tones are available immediately after signup
- ✅ Users can create unlimited custom tones (based on plan)
- ✅ Tone names are unique per user
- ✅ Prompts can be up to 500 characters
- ✅ Changes sync across all user devices within 30 seconds
- ✅ Tones can be edited, deleted, and reordered

### 3. AI-Powered Text Rewriting

**Requirement ID:** CF-003  
**Priority:** P0 (Critical)

#### Functionality
- Selected text + chosen tone triggers API call to backend
- Backend processes request using OpenAI API
- Rewritten text replaces original text automatically
- Process completes within 2 seconds for optimal UX

#### Acceptance Criteria
- ✅ API response time < 2 seconds for 95% of requests
- ✅ Original text is preserved in case of failure
- ✅ Visual loading indicator during processing
- ✅ Graceful error handling with user-friendly messages
- ✅ Undo functionality available for 30 seconds post-rewrite
- ✅ Character limits: min 10 chars, max 2000 chars per request

#### Technical Implementation
- Queue system for handling multiple simultaneous requests
- Rate limiting based on user subscription plan
- Token usage tracking and billing integration
- Caching for similar requests to improve performance

## User Authentication & Authorization

### 4. Authentication System

**Requirement ID:** UAA-001  
**Priority:** P0 (Critical)

#### Functionality
- Extension installation triggers first-time setup flow
- Users redirected to web application for authentication
- JWT-based session management
- Seamless experience between extension and web app

#### Authentication Flow
1. User installs browser extension
2. Extension detects no authentication token
3. Extension opens web application in new tab
4. User completes signup/login process
5. Web app communicates auth token back to extension
6. Extension stores token and begins functioning

#### Acceptance Criteria
- ✅ First-time users are immediately prompted for authentication
- ✅ Returning users are automatically authenticated
- ✅ Token expiry handled gracefully with re-authentication
- ✅ Secure token storage in extension
- ✅ Cross-browser compatibility for auth flow

### 5. Subscription Management

**Requirement ID:** UAA-002  
**Priority:** P1 (High)

#### Subscription Tiers

**Free Tier**
- 50 rewrites per month
- Access to 7 default tones
- Basic support

**Pro Tier ($9.99/month)**
- 500 rewrites per month
- Unlimited custom tones
- Priority support
- Advanced analytics

**Business Tier ($19.99/month)**
- Unlimited rewrites
- Team tone sharing
- Admin dashboard
- Custom integrations
- Priority support

#### Acceptance Criteria
- ✅ Usage tracking and enforcement
- ✅ Graceful degradation when limits exceeded
- ✅ Clear upgrade prompts and billing integration
- ✅ Real-time usage display in extension popup

## Backend API Specifications

### API Authentication
- **Method:** Bearer JWT tokens
- **Token Expiry:** 7 days
- **Refresh Token:** 30 days
- **Rate Limiting:** Per endpoint, based on subscription tier

### Core Endpoints
#### Swagger UI  must be configured for all the endpoints
#### Authentication Endpoints
```
POST /auth/register
POST /auth/login
POST /auth/refresh
POST /auth/logout
GET  /auth/profile
```

#### Tone Management Endpoints
```
GET    /tones              # Get user's tones
POST   /tones              # Create new tone
PUT    /tones/:id          # Update tone
DELETE /tones/:id          # Delete tone
GET    /tones/default      # Get default tones
```

#### Rewrite Endpoints
```
POST   /rewrite            # Process text rewriting
GET    /rewrite/history    # Get rewrite history
POST   /rewrite/undo       # Undo recent rewrite
```

#### User Management Endpoints
```
GET    /users/profile      # Get user profile
PUT    /users/profile      # Update profile
GET    /users/usage        # Get usage statistics
GET    /users/subscription # Get subscription details
```

### API Response Format
```json
{
  "success": boolean,
  "data": object | array | null,
  "message": string,
  "error": {
    "code": string,
    "details": object
  } | null,
  "meta": {
    "timestamp": string,
    "requestId": string,
    "pagination": object | null
  }
}
```

## Browser Extension Specifications

### Extension Architecture

#### Manifest V3 Configuration
- **Permissions:** activeTab, contextMenus, storage, identity
- **Host Permissions:** <all_urls> for content script injection
- **Content Security Policy:** Strict CSP for security

#### Content Script Functionality
- Text selection detection and handling
- Context menu injection and management
- DOM manipulation for text replacement
- Communication with background script

#### Background Script Functionality
- API communication with backend
- Token management and refresh
- Context menu registration
- Extension lifecycle management

#### Popup Interface
- Quick access to user account info
- Usage statistics display
- Settings and preferences
- Quick tone management

### Extension Features

#### Context Menu Integration
- Dynamic menu items based on available tones
- Visual indicators for loading states
- Keyboard shortcuts support (Ctrl+Shift+R for last used tone)

#### Text Replacement
- Smooth animation for text replacement
- Undo functionality with visual indicator
- Conflict resolution for simultaneous edits
- Support for rich text formatting preservation

## Web Application Specifications

### Application Architecture

#### Authentication Pages
- **Login Page:** Email/password, social login options
- **Registration Page:** Email verification, plan selection
- **Password Reset:** Secure reset flow with email verification

#### Dashboard Pages
- **Main Dashboard:** Usage overview, recent activity
- **Tone Management:** Create, edit, delete custom tones
- **Usage Analytics:** Detailed usage statistics and trends
- **Billing:** Subscription management, payment history
- **Settings:** Account preferences, extension settings

#### Responsive Design
- Mobile-first approach
- Tablet and desktop optimizations
- Accessibility compliance (WCAG 2.1 AA)

### UI/UX Requirements

#### Design System
- **Color Palette:** Modern, professional with accessibility considerations
- **Typography:** Clean, readable fonts with proper hierarchy
- **Components:** Consistent shadcn/ui implementation
- **Animations:** Subtle, purposeful micro-interactions
- **Loading States:** Skeleton screens and progress indicators

## Database Schema

### User Table
```sql
Users {
  id              String   @id @default(cuid())
  email           String   @unique
  name            String?
  passwordHash    String
  emailVerified   DateTime?
  image           String?
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  
  subscription    Subscription?
  tones          Tone[]
  rewriteHistory RewriteHistory[]
  usage          UsageRecord[]
}
```

### Subscription Table
```sql
Subscription {
  id              String          @id @default(cuid())
  userId          String          @unique
  user            User            @relation(fields: [userId], references: [id], onDelete: Cascade)
  plan            SubscriptionPlan
  status          SubscriptionStatus
  currentPeriodStart DateTime
  currentPeriodEnd   DateTime
  cancelAtPeriodEnd  Boolean     @default(false)
  createdAt       DateTime        @default(now())
  updatedAt       DateTime        @updatedAt
}
```

### Tone Table
```sql
Tone {
  id          String   @id @default(cuid())
  name        String
  prompt      String   @db.Text
  isDefault   Boolean  @default(false)
  userId      String?
  user        User?    @relation(fields: [userId], references: [id], onDelete: Cascade)
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  
  rewriteHistory RewriteHistory[]
  
  @@unique([name, userId])
}
```

### RewriteHistory Table
```sql
RewriteHistory {
  id              String   @id @default(cuid())
  userId          String
  user            User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  toneId          String
  tone            Tone     @relation(fields: [toneId], references: [id])
  originalText    String   @db.Text
  rewrittenText   String   @db.Text
  tokensUsed      Int
  responseTime    Int      // in milliseconds
  createdAt       DateTime @default(now())
}
```

### UsageRecord Table
```sql
UsageRecord {
  id              String   @id @default(cuid())
  userId          String
  user            User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  month           Int
  year            Int
  rewriteCount    Int      @default(0)
  tokensUsed      Int      @default(0)
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  
  @@unique([userId, month, year])
}
```

### Enums
```sql
enum SubscriptionPlan {
  FREE
  PRO
  BUSINESS
}

enum SubscriptionStatus {
  ACTIVE
  CANCELED
  PAST_DUE
  UNPAID
}
```

## Security Requirements

### Data Protection
- **Encryption:** All sensitive data encrypted at rest and in transit
- **API Security:** Rate limiting, input validation, SQL injection prevention
- **Authentication:** Secure JWT implementation with refresh tokens
- **Extension Security:** Content Security Policy, secure communication channels

### Privacy Requirements
- **Data Minimization:** Only collect necessary user data
- **Data Retention:** Automatic deletion of old rewrite history (90 days)
- **User Rights:** Data export and deletion capabilities
- **Compliance:** GDPR and CCPA compliance

### Extension Security
- **Permissions:** Minimal required permissions
- **Content Isolation:** Secure communication between content and background scripts
- **Token Storage:** Secure storage using extension storage APIs
- **Cross-Site Security:** Protection against XSS and CSRF attacks

## Performance Requirements

### Response Time Requirements
- **Text Rewriting:** < 2 seconds for 95% of requests
- **Context Menu:** < 100ms appearance time
- **API Responses:** < 500ms for non-AI endpoints
- **Extension Startup:** < 200ms initialization time

### Scalability Requirements
- **Concurrent Users:** Support 10,000+ simultaneous users
- **API Throughput:** 1,000+ requests per second
- **Database Performance:** Sub-100ms query response times
- **OpenAI Integration:** Efficient token usage and rate limit management

### Resource Optimization
- **Extension Size:** < 2MB total package size
- **Memory Usage:** < 50MB RAM usage in browser
- **CPU Usage:** Minimal impact on browser performance
- **Network Usage:** Efficient API calls with request batching

## User Experience Requirements

### Onboarding Experience
1. **Extension Installation:** Clear installation instructions and permissions explanation
2. **Account Setup:** Streamlined registration with immediate value demonstration
3. **First Use:** Interactive tutorial showcasing key features
4. **Plan Selection:** Clear pricing and feature comparison

### Daily Usage Experience
- **Seamless Integration:** Works naturally within existing workflows
- **Visual Feedback:** Clear loading states and success confirmations
- **Error Recovery:** Graceful error handling with actionable solutions
- **Accessibility:** Keyboard navigation and screen reader support

### Performance Expectations
- **Speed:** Near-instantaneous text replacement feel
- **Reliability:** 99.9% uptime for core functionality
- **Consistency:** Identical experience across all supported browsers
- **Responsiveness:** Immediate feedback for all user actions

## Error Handling & Fallbacks

### Extension Error Handling
- **Network Failures:** Offline mode with cached tones
- **Authentication Errors:** Automatic re-authentication flow
- **API Timeouts:** Graceful degradation with retry mechanisms
- **Browser Compatibility:** Feature detection and polyfills

### Backend Error Handling
- **OpenAI API Failures:** Fallback processing and error reporting
- **Database Failures:** Connection pooling and automatic retry
- **Rate Limiting:** Clear messaging and upgrade prompts
- **Service Outages:** Status page and automatic recovery

### User Communication
- **Error Messages:** Clear, actionable error descriptions
- **Status Updates:** Real-time service status communication
- **Recovery Instructions:** Step-by-step problem resolution guides
- **Support Channels:** Easy access to help and documentation

## Testing Requirements

### Extension Testing
- **Cross-Browser Testing:** Chrome, Firefox, Safari, Edge
- **Website Compatibility:** Top 100 websites and web applications
- **Performance Testing:** Memory usage and CPU impact analysis
- **Security Testing:** XSS, CSRF, and data leakage prevention

### Backend Testing
- **Unit Testing:** 80%+ code coverage
- **Integration Testing:** API endpoint testing
- **Load Testing:** Performance under expected user load
- **Security Testing:** Vulnerability scanning and penetration testing

### End-to-End Testing
- **User Flow Testing:** Complete user journey automation
- **Regression Testing:** Automated testing for all releases
- **Accessibility Testing:** WCAG 2.1 compliance verification
- **Mobile Testing:** Responsive design across devices

## Deployment & DevOps

### Infrastructure Requirements
- **Backend Hosting:** Scalable cloud infrastructure (AWS/GCP/Azure)
- **Database:** Managed PostgreSQL with automated backups
- **CDN:** Global content delivery for static assets
- **Monitoring:** Comprehensive logging and alerting system

### CI/CD Pipeline
- **Automated Testing:** All tests run on pull requests
- **Build Process:** Automated builds for all environments
- **Deployment:** Blue-green deployment for zero downtime
- **Rollback:** Quick rollback capabilities for critical issues

### Monitoring & Analytics
- **Performance Monitoring:** Real-time application performance
- **Error Tracking:** Comprehensive error logging and alerting
- **User Analytics:** Usage patterns and feature adoption
- **Business Metrics:** Conversion rates and revenue tracking

### Release Management
- **Version Control:** Semantic versioning for all components
- **Release Notes:** Detailed changelog for each release
- **Feature Flags:** Gradual feature rollout capabilities
- **Hotfix Process:** Emergency deployment procedures

---

## Appendices

### A. Browser Extension Store Requirements
- Chrome Web Store compliance and review process
- Firefox Add-ons store requirements
- Safari App Store extension guidelines
- Microsoft Edge Add-ons store policies

### B. Legal and Compliance
- Terms of Service and Privacy Policy requirements
- GDPR and CCPA compliance checklist
- OpenAI API terms and usage policies
- Intellectual property considerations

### C. Future Enhancements
- Team collaboration features
- Advanced AI model integrations
- Mobile app development
- Third-party integrations (Slack, Discord, etc.)

---

**Document Version:** 1.0  
**Last Updated:** [Current Date]  
**Next Review:** [30 days from current date]  
**Document Owner:** Product Team  
**Technical Review:** Engineering Team