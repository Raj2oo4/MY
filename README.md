# ConsultHub - Full Production Platform

Complete production-ready tutoring/consultation platform with React Native mobile app, NestJS backend, and Next.js admin panel.

## 🏗️ Architecture Overview

```
consulthub/
├── backend/              # NestJS API Server
│   ├── prisma/        # Database schema and migrations
│   ├── src/
│   │   ├── common/      # Shared utilities (guards, interceptors, decorators)
│   │   ├── config/      # Configuration files
│   │   ├── lib/         # Prisma service
│   │   └── modules/     # Feature modules (auth, users, creators, etc.)
│   ├── Dockerfile
│   ├── docker-compose.yml
│   └── .github/workflows/  # CI/CD pipelines
│
├── mobile/              # React Native Expo App
│   ├── screens/        # Screen components
│   ├── components/     # Reusable components
│   ├── lib/
│   │   ├── api/       # API client layer with React Query
│   │   ├── types.ts   # TypeScript types
│   │   └── storage.ts # Local storage
│   └── navigation/    # React Navigation setup
│
├── admin-panel/        # Next.js Admin Dashboard
│   ├── app/           # Next.js app directory
│   ├── components/    # UI components
│   ├── hooks/         # React hooks (Zustand)
│   ├── lib/           # Utilities and API client
│   └── types/         # TypeScript types
│
└── docs/              # Documentation
    ├── DATABASE_SCHEMA.md
    ├── API.md
    ├── DEPLOYMENT.md
    └── ARCHITECTURE.md
```

## 🚀 Tech Stack

### Backend
- **Framework**: NestJS + TypeScript
- **ORM**: Prisma
- **Database**: PostgreSQL 15
- **Cache**: Redis 7
- **Authentication**: JWT + Passport
- **Real-time**: Socket.io with Redis adapter
- **Payments**: Stripe
- **Video**: Agora SDK
- **Storage**: AWS S3
- **Push Notifications**: Firebase FCM
- **API Docs**: Swagger/OpenAPI

### Mobile
- **Framework**: React Native + Expo 52
- **Language**: TypeScript
- **Navigation**: React Navigation 6
- **State Management**: React Query + AsyncStorage
- **HTTP Client**: Axios
- **Icons**: @expo/vector-icons

### Admin Panel
- **Framework**: Next.js 14 + TypeScript
- **UI**: Tailwind CSS + Lucide React
- **State**: Zustand
- **Charts**: Recharts
- **Tables**: TanStack Table

## 📋 Prerequisites

- Node.js 18+
- PostgreSQL 15+
- Redis 7+
- Docker & Docker Compose
- AWS Account (ECR, ECS, RDS, S3)
- Stripe Account
- Agora Account
- Firebase Project

## 🔧 Setup Instructions

### 1. Clone Repository

```bash
git clone <repository-url>
cd consulthub
```

### 2. Backend Setup

```bash
cd backend

# Install dependencies
npm install

# Copy environment variables
cp .env.example .env

# Edit .env with your configuration
nano .env

# Generate Prisma client
npx prisma generate

# Push database schema
npx prisma db push

# Seed database (optional)
npx prisma db seed

# Start development server
npm run start:dev
```

### 3. Mobile Setup

```bash
cd mobile

# Install dependencies
npm install

# Create .env file
echo "EXPO_PUBLIC_API_URL=http://localhost:3000/api/v1" > .env

# Start Expo
npm start
```

### 4. Admin Panel Setup

```bash
cd admin-panel

# Install dependencies
npm install

# Create .env file
echo "NEXT_PUBLIC_API_URL=http://localhost:3000/api/v1" > .env.local

# Start development server
npm run dev
```

### 5. Docker Setup

```bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f backend

# Stop services
docker-compose down
```

## 🌐 API Endpoints

### Authentication
```
POST   /api/v1/auth/register     - Register new user
POST   /api/v1/auth/login        - Login user
POST   /api/v1/auth/refresh      - Refresh access token
POST   /api/v1/auth/logout       - Logout user
```

### Users
```
GET    /api/v1/users/me          - Get current user
GET    /api/v1/users/:id         - Get user by ID
PATCH  /api/v1/users/:id         - Update user
GET    /api/v1/users/search      - Search users
```

### Creators
```
POST   /api/v1/creators          - Create creator profile
GET    /api/v1/creators          - List creators
GET    /api/v1/creators/:id      - Get creator details
PATCH   /api/v1/creators/:id      - Update creator
GET    /api/v1/creators/featured - Get featured creators
POST   /api/v1/creators/:id/tiers - Create subscription tier
```

### Sessions
```
POST   /api/v1/sessions          - Book session
GET    /api/v1/sessions          - List sessions
GET    /api/v1/sessions/:id      - Get session details
POST   /api/v1/sessions/:id/start - Start session
POST   /api/v1/sessions/:id/end   - End session
POST   /api/v1/sessions/:id/cancel - Cancel session
POST   /api/v1/sessions/:id/rate   - Rate session
POST   /api/v1/sessions/:id/token - Regenerate Agora token
```

### Messages (REST + WebSocket)
```
POST   /api/v1/messages           - Send message (REST)
GET    /api/v1/messages/conversations - List conversations
GET    /api/v1/messages/conversation/:userId - Get conversation

WebSocket Events:
- send_message    - Send message
- mark_read       - Mark as read
- typing          - Typing indicator
- join_conversation - Join conversation
- leave_conversation - Leave conversation
```

### Posts
```
POST   /api/v1/posts              - Create post
GET    /api/v1/posts/feed         - Get user feed
GET    /api/v1/posts              - List posts
PATCH   /api/v1/posts/:id          - Update post
DELETE  /api/v1/posts/:id          - Delete post
POST   /api/v1/posts/:id/like     - Toggle like
POST   /api/v1/posts/:id/comments - Add comment
DELETE  /api/v1/posts/comments/:commentId - Delete comment
```

### Payments
```
POST   /api/v1/payments/create-intent - Create payment
POST   /api/v1/payments/tips          - Send tip
POST   /api/v1/payments/subscriptions - Subscribe
GET    /api/v1/payments/transactions   - Get transactions
GET    /api/v1/payments/subscriptions - Get subscriptions
GET    /api/v1/payments/tips          - Get tips
DELETE  /api/v1/payments/subscriptions/:id - Cancel subscription
POST   /webhooks/stripe                   - Stripe webhook
```

### Notifications
```
GET    /api/v1/notifications      - Get notifications
GET    /api/v1/notifications/unread-count - Get unread count
PATCH  /api/v1/notifications/:id/read - Mark as read
PATCH  /api/v1/notifications/read-all - Mark all as read
DELETE  /api/v1/notifications/:id - Delete notification
DELETE  /api/v1/notifications - Delete all
```

### Admin
```
GET    /api/v1/admin/dashboard    - Dashboard stats
GET    /api/v1/admin/creators    - List creators
PATCH  /api/v1/admin/creators/:id/approve - Approve creator
PATCH  /api/v1/admin/creators/:id/reject - Reject creator
GET    /api/v1/admin/users        - List users
PATCH  /api/v1/admin/users/:id/status - Update user status
GET    /api/v1/admin/sessions     - List sessions
GET    /api/v1/admin/transactions  - List transactions
GET    /api/v1/admin/reports      - Get content reports
POST   /api/v1/admin/payouts     - Process payouts
GET    /api/v1/admin/analytics    - Get platform analytics
```

### Media
```
POST   /api/v1/media/upload/image - Upload image
POST   /api/v1/media/upload/video - Upload video
POST   /api/v1/media/upload/file  - Upload file
DELETE  /api/v1/media               - Delete file
```

## 🔐 Security Features

- **Rate Limiting**: Configurable per-route limits with NestJS Throttler
- **Input Validation**: class-validator on all DTOs
- **SQL Injection Prevention**: Prisma parameterized queries
- **XSS Protection**: Input sanitization and secure headers
- **CORS**: Configured for allowed origins
- **JWT Authentication**: Secure token-based auth with refresh tokens
- **Role-Based Access**: Admin, Creator, User roles
- **Password Hashing**: bcrypt with salt rounds
- **Secure File Uploads**: S3 presigned URLs with type validation
- **HTTPS Enforcement**: Enforced in production

## 🧪 Testing Strategy

### Backend
```bash
# Unit tests
npm run test

# Test coverage
npm run test:cov

# E2E tests
npm run test:e2e

# Linting
npm run lint
```

### Mobile
```bash
# Run tests (if configured)
npm test
```

### Admin Panel
```bash
# Run tests
npm test
```

## 📦 Deployment

### Backend (AWS ECS)

```bash
cd backend

# Build Docker image
docker build -t consulthub-backend .

# Push to ECR
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <account-id>.dkr.ecr.us-east-1.amazonaws.com
docker tag consulthub-backend <account-id>.dkr.ecr.us-east-1.amazonaws.com/consulthub-backend:latest
docker push <account-id>.dkr.ecr.us-east-1.amazonaws.com/consulthub-backend:latest

# Update ECS service
aws ecs update-service --cluster consulthub --service backend --force-new-deployment
```

### Mobile (Expo)

```bash
cd mobile

# Build for iOS
eas build --platform ios

# Build for Android
eas build --platform android

# Export for web
npx expo export --platform all
```

### Admin Panel (Vercel)

```bash
cd admin-panel

# Deploy to Vercel
vercel --prod
```

## 📊 Database Schema

### Key Tables
- **users** - User accounts
- **creators** - Creator profiles
- **subscription_tiers** - Subscription plans
- **sessions** - Booking and video calls
- **messages** - Real-time messaging
- **posts** - Social feed
- **comments** - Post comments
- **likes** - Post likes
- **transactions** - Payment records
- **subscriptions** - User subscriptions
- **tips** - Tip transactions
- **notifications** - Push notifications

See `backend/prisma/schema.prisma` for complete schema.

## 🔄 CI/CD Pipeline

### GitHub Actions

- **Test**: Runs on every push and PR
- **Build**: Creates Docker image
- **Deploy**: Deploys to ECS on main branch
- **Staging**: Deploys to staging on develop branch

See `backend/.github/workflows/ci.yml` for details.

## 📈 Monitoring & Logging

- **Logs**: CloudWatch Logs
- **Metrics**: CloudWatch Metrics
- **Errors**: Sentry integration (recommended)
- **APM**: Application Performance Monitoring (recommended)

## 🚦 Getting Started

1. **Local Development**
   ```bash
   # Start backend
   cd backend && docker-compose up -d
   
   # Start mobile
   cd mobile && npm start
   
   # Start admin
   cd admin-panel && npm run dev
   ```

2. **Create Admin User**
   - Backend will auto-create admin on first run
   - Email: admin@consulthub.com
   - Password: Admin123!

3. **Test API**
   - Visit http://localhost:3000/api/docs for Swagger docs
   - Register a new user via `/api/v1/auth/register`
   - Create creator profile via `/api/v1/creators`

## 🎯 Features Implemented

### Authentication ✅
- User registration
- Login with email/password
- JWT tokens
- Refresh tokens
- Role management (user/creator/admin)

### User Profiles ✅
- Update profile
- Upload avatar
- Bio and expertise

### Creator Profiles ✅
- Creator onboarding
- Pricing configuration
- Ratings and reviews
- Subscription tiers

### Feed System ✅
- Create posts
- Upload media
- Like posts
- Comment system
- PPV content option

### Messaging ✅
- Real-time chat
- Conversation list
- Unread indicators
- Media attachments
- Typing indicators

### Sessions ✅
- Book 1-on-1 calls
- Schedule sessions
- Session status tracking
- Join video calls with Agora
- Session recording

### Subscriptions ✅
- Creator subscription tiers
- Monthly billing
- Subscription management
- Session allowances

### Tipping ✅
- Send tips with messages
- Transaction tracking
- Creator earnings

### Notifications ✅
- New message alerts
- Session reminders
- Subscription updates
- Push notifications via Firebase

### Admin Panel ✅
- User management
- Creator approval
- Content moderation
- Session monitoring
- Payout management
- Analytics dashboard

## 📝 Documentation

- [Backend README](backend/README.md)
- [Database Schema](backend/prisma/schema.prisma)
- [API Documentation](http://localhost:3000/api/docs)
- [Deployment Guide](backend/DEPLOYMENT.md)

## 🔧 Environment Variables

### Backend (.env)
```env
NODE_ENV=development
PORT=3000
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/consulthub
REDIS_HOST=localhost
REDIS_PORT=6379
JWT_SECRET=your-super-secret-jwt-key
JWT_EXPIRES_IN=7d
STRIPE_SECRET_KEY=sk_test_xxxxx
STRIPE_WEBHOOK_SECRET=whsec_xxxxx
AGORA_APP_ID=your-agora-app-id
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-key
AWS_S3_BUCKET=consulthub-media
FIREBASE_PROJECT_ID=consulthub-app
FIREBASE_PRIVATE_KEY=-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n
```

### Mobile (.env)
```env
EXPO_PUBLIC_API_URL=http://localhost:3000/api/v1
EXPO_PUBLIC_AGORA_APP_ID=your-agora-app-id
```

### Admin Panel (.env.local)
```env
NEXT_PUBLIC_API_URL=http://localhost:3000/api/v1
```

## 📄 License

UNLICENSED - All rights reserved

## 🆘 Support

For support, email support@consulthub.com or open an issue.

---

Built with ❤️ for tutoring and consultation community.
