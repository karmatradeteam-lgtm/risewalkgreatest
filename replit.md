# Boost X — Premium Business Social Platform

## Overview
Boost X is a full-stack premium social media platform for Indian entrepreneurs. It combines Instagram-like social features with business growth tools, a jobs/earnings section, and a premium subscription tier.

## Architecture

### Stack
- **Frontend**: React + Vite (TypeScript), Tailwind CSS v4, Framer Motion, shadcn/ui components
- **Backend**: Express.js API server (TypeScript)
- **Database**: PostgreSQL with Drizzle ORM
- **Auth**: Firebase Authentication (Google OAuth + Email/Password)
- **Monorepo**: pnpm workspace

### Artifacts
- `artifacts/boost-x` → Frontend (React+Vite) at `/` (port 8081, external port 80)
- `artifacts/api-server` → Express API at `/api` (port 8080)

### Shared Libraries
- `lib/db` → Drizzle ORM schema + PostgreSQL client (`@workspace/db`)
- `lib/api-spec` → OpenAPI specification YAML (`@workspace/api-spec`)
- `lib/api-zod` → Zod validation schemas generated from OpenAPI (`@workspace/api-zod`)
- `lib/api-client-react` → TanStack Query hooks generated from OpenAPI (`@workspace/api-client-react`)

## Features

### Social Feed
- Instagram-like unified feed (no content categories — single stream)
- Story bubbles at top → tap to open full-screen story viewer
- Reel/video posts in feed → tap to open full-screen reel viewer
- Like, save, comment, share functionality
- Filter by content type (All/Posts/Reels/Videos)
- Trending posts and hashtags in Explore
- Explore has People/Posts/Videos search tabs

### Business Growth Boost (Ads)
- Full campaign flow: Business Details → Duration & Budget → QR Payment → UTR Entry → Admin Review
- Daily budget: ₹100/day fixed rate; user selects number of days (min 100)
- QR code display for UPI payment, user enters UTR (transaction ID) for admin verification
- Status flow: pending → approved/rejected
- UTR code stored in DB for admin review

### Jobs & Earnings
- Users apply for work-from-home job opportunities via simple form (name, age, phone, experience, skills)
- Document upload placeholders (coming soon)
- Track earnings once approved
- Withdrawal request system (bank transfer)

### Premium Subscription
- ₹299/month for Boost X Pro
- Benefits: Verified tick, priority support, unlimited boosts, millionaire business mentor calls, webinars, analytics

### Chat/Messaging
- Real-time conversations between users (powered by Firestore)
- Conversation list with DMs / Groups / Channels tabs
- "+" button opens contextual sheet: New Message (DM), New Group, or New Channel
- Group chats: multi-member, create via search+select
- Channels: broadcast-only, admin-posts, created with one tap
- Photo/video sending in messages, emoji reactions (long-press), edit/delete own messages
- Reel sharing via ShareReelSheet — shares reel card into any DM
- Profile photo shown in conversation header

### Full-Screen Reels Viewer (/reels)
- Vertical-scroll TikTok-style viewer at `/reels?index=N`
- Double-tap heart animation, like/comment/share/mute controls
- AnimatePresence transitions between reels
- Swipe/scroll or touch to navigate
- Works for both Postgres-backed and Firestore-only reels

### Full-Screen Story Viewer (/story/:uid)
- Full-screen story viewer with progress bars per story
- Support for image and video stories
- Press-and-hold to pause, tap left/right to navigate
- Like, comment reply, and share controls
- Auto-advances through stories and across users

### Notifications
- Bell icon with notification feed (Firestore-backed, real-time)
- Mark as read / mark all as read functionality
- Types: follow, job_approved, job_rejected, ad_approved, ad_rejected, withdrawal_approved, withdrawal_rejected, general
- Admin approve/reject actions automatically send notifications to the user
- Unread badge count on Bell icon in both BottomNav and DesktopSideNav
- No composite Firestore index needed — queries filter by uid only, sort client-side

### User Profiles
- Profile picture (DP) upload via Replit Object Storage (GCS presigned URLs)
- Cover/background image upload
- Bio, business name, location editing
- Grid view of posts (clickable → `/post/:id`) and reels (clickable → `/video/:id`)
- Follow/Unfollow via Postgres API (not Firestore) — real-time follower count
- Tapping follower/following count opens Instagram-style bottom sheet with clickable user rows
- Ads tab: shows all ad submissions with Live/Approved/Pending/Rejected status badges + countdown timer for running ads
- Jobs tab: shows all job applications with Pending/Approved/Rejected badges + earnings display
- Saved posts tab (Bookmark icon) — shows posts the user has saved
- Create post shortcut from profile header

### Comments
- Bottom drawer sheet (CommentsSheet) for viewing and posting comments on any post
- Opens when tapping the comment icon on feed posts

### Stories Creation
- CreateStoryPage at `/create-story` — pick photo/video, preview, upload, post
- "Your Story" button always visible in FeedPage stories row
- Uses presigned URL upload via Object Storage

### Admin Panel
- `/admin` route accessible only to users with `isAdmin: true`
- Admin icon (shield) appears in bottom nav for admin users
- Jobs tab: view all applications, approve with earnings/message, reject with message
- Ads tab: view all boost applications, see UTR code, approve/reject; status: pending → approved → running
- Users tab: toggle isVerified, isMentor, isAdmin per user
- Support tab: real-time list of all user support chats; tap to open and reply inline

### Support Chat
- "Boost X Support" pinned at the top of every user's chat list
- Support conversations stored in Firestore `supportChats/{support_${uid}}/messages`
- Admin sees all user support chats in real-time with unread badge count
- Users can send messages; admin can reply; both sides see messages in real-time

### Post Creation
- Photo posts, Reels, Videos — all via Object Storage upload
- Media picker with live preview and upload progress
- Caption with character count
- Accessible from center Create button in bottom nav and from profile

### Firebase Firestore Integration
- User data saved to Firestore `users` collection on sign-in/sign-up
- Post data synced to Firestore `posts` collection on create/delete
- Permission errors handled gracefully (app works even if Firestore rules block writes)
- Auth persistence set to browserLocalPersistence (stays logged in across sessions)

## Database Schema

Tables:
- `users` — uid (Firebase), displayName, email, photoURL, coverURL, bio, businessName, location, isAdmin, isVerified, isMentor, isPremium, followersCount, followingCount, postsCount
- `follows` — followerUid, followingUid
- `posts` — authorUid, type (post/reel/video), caption, mediaURL, thumbnailURL, hashtags[], likesCount, commentsCount, savesCount
- `post_likes` — postId, uid
- `post_saves` — postId, uid
- `comments` — postId, authorUid, content
- `stories` — authorUid, type, mediaURL, expiresAt (24h TTL)
- `conversations` — participants[], lastMessage, lastMessageAt
- `messages` — conversationId, senderUid, content, type
- `boost_applications` — uid, businessName, businessType, numberOfDays, dailyRate, totalAmount, status, remainingDays
- `guide_videos` — title, description, videoURL, section (boost/jobs), order
- `job_applications` — uid, name, age, phone, panCardURL, aadhaarURL, earnings, status, adminMessage
- `withdrawal_requests` — jobApplicationId, uid, bankName, accountNumber, ifscCode, amount
- `premium_subscriptions` — uid, plan, amount, startDate, endDate, status
- `notifications` — uid, type, title, body, isRead, relatedId

## API Endpoints (all at `/api/...`)
- `GET /healthz`
- CRUD for `/users`, `/feed`, `/feed/trending`, `/posts`, `/stories`, `/messages/conversations`, `/boost/applications`, `/boost/videos`, `/jobs/applications`, `/jobs/videos`, `/jobs/applications/:id/withdraw`, `/premium/subscriptions`, `/notifications`
- `GET /api/posts/saved?uid=xxx` — saved posts for a user
- `GET /api/messages/conversations/:id/meta` — participant info for a conversation
- `POST /storage/uploads/request-url` — returns GCS presigned URL for client-side file uploads
- `POST /storage/uploads/confirm` — patches GCS object metadata with correct MIME type after upload (fixes video playback on mobile)
- `GET /storage/objects/*` — serves uploaded files from Object Storage with HTTP Range support (video streaming)
- `GET /storage/public-objects/*` — serves public assets

## Design
- Sky blue primary color palette (`--primary: 199 89% 48%`)
- Mobile-first layout with bottom navigation bar
- Boost button is elevated in the center of the nav bar (Instagram-style)
- Dark mode supported

## Key Implementation Notes
- Firebase auth syncs users to PostgreSQL on first login via `POST /api/users`
- API calls from frontend are proxied through Vite dev server proxy to port 8080
- API client uses `customFetch` with no auth token (cookie-based session via Firebase)
- Orval generates both Zod validators (api-zod) and TanStack Query hooks (api-client-react) from the OpenAPI spec
- Post likes and saves use `onConflictDoNothing()` since tables lack composite PKs
