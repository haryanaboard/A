# OmniVerse Mobile IDE (OmniCode AI) — Requirements Document

## 1. Application Overview

### 1.1 Application Name
**OmniVerse Mobile IDE** (also referred to as **OmniCode AI: The Singularity Mobile IDE**)

### 1.2 Application Description
A high-performance, professional-grade mobile web IDE and learning platform with a futuristic **Cosmic Glass** aesthetic, optimized for mobile devices. The platform integrates AI throughout the development lifecycle, including coding, analysis, learning, support, and collaboration.

## 2. Core Features

### 2.1 Design System & Visual Style
- **Theme**: Deep-space dark mode with Void Dark background (`#030712` or `#0a0a0f`)
- **Visual Effects**: Glassmorphism, backdrop blur, semi-transparent borders, glowing cards, Nebula gradients (Purple → Cyan)
- **Color Palette**:
  - Primary: Cyber Blue (`#3b82f6`)
  - Accent: Neon Purple (`#d946ef`)
  - Success: Emerald (`#10b981`)
  - Premium: Gold
- **Typography**:
  - UI: Inter
  - Code: JetBrains Mono
- **Animations**: Smooth page transitions, modal motion, hover effects
- **Navigation**: Mobile bottom nav + hamburger-driven collapsible drawer
- **Mobile Optimization**: Touch-friendly controls, swipe gestures, mobile-first responsive behavior

### 2.2 Authentication & Login System
- **Providers**:
  - Google (OSS Google Login)
  - Apple
  - GitHub
- **Flow**: Mobile-first social authentication experience
- **Session**: Secure token-based auth with persistent login
- **Profile**: Account management from navigation menu

### 2.3 AI Architecture (AI Everywhere)
- Dedicated backend AI infrastructure for all AI operations
- Model services to provide reliable, consistent responses
- Global AI context across all app modules
- AI Playground for testing all models and agents
- Header model selector with:
  - Omni-G 4o
  - Claude 3.5 Sonnet
  - Claude 4.5 Sonnet
  - Gemini 1.5 Pro
  - Gemini 3.5
  - GPT Turbo
  - Llama 3 Code
  - Mistral Large
  - DeepSeek Coder
  - CodeLlama Pro
- AI helper access from every app area via Sparkles icon

### 2.4 Mobile Workspace (Professional Mobile IDE)
- Full-screen mobile editor with line numbers + syntax highlighting
- Custom code keyboard shortcuts/symbols
- Swipeable touch-optimized file tree
- Horizontal scroll tabs for open files
- Slide-up AI chat bottom sheet
- **Insert into Workspace** button for AI code blocks
- Toggleable live preview mode
- Long-press context actions:
  - Explain this
  - Refactor
  - Fix Bugs
  - Add Comments
- Gestures: pinch-to-zoom, two-finger undo/redo

### 2.5 Multi-Model AI Chat & Coding Assistant
- Backend-processed AI chat requests
- Bottom-sheet mobile chat UX
- Markdown + syntax highlighting in responses
- Thinking animation state
- One-click code apply/insert into active file
- Voice mode with microphone speech-to-code
- Swipe-down minimize, tap expand

### 2.6 AI Academy & Certification
- Course catalog: Algorithms, System Design, React Patterns, Python Data Science
- AI Tutor mode (professor/avatar teaching experience)
- AI-generated adaptive exams based on weak areas
- Dynamic Gold/Platinum certificate rendering
- Verification features:
  - Shareable verification URL
  - QR code linking to certificate review page
  - Barcode for Web ID + Student ID check
  - Credential ID format: `codex[studentLastName][studentRollNumber]`
- Portrait + landscape support

### 2.7 Pro Source Fetcher 2.0
- Hacker-style URL input UI
- Features:
  - Simulated deep URL analysis
  - Component architecture breakdown
  - Color palette extraction
  - HTML/CSS/JS separation
  - Reconstruct button for IDE clone generation
  - Analyze Architecture AI action
- Scrollable/collapsible mobile output sections

### 2.8 Ten Next-Gen Features
1. Voice Coding
2. Deploy Manager (Vercel/Netlify/AWS simulation)
3. Database Architect (touch node-based SQL designer)
4. Team Graph (multiplayer cursor map simulation)
5. Git Time Machine (history slider + Git graph)
6. API Forge (mobile Postman-like client)
7. Theme Weaver (AI-generated custom themes)
8. Bug Hunter (vulnerability scanner + one-click fixes)
9. Snippet Vault (cloud snippet sharing)
10. Focus Mode (UI minimization + lo-fi ambiance)

### 2.9 Additional Advanced Features
- Mobile Kanban board
- AI Regex Builder
- Simulated AI-assisted terminal with autocomplete

### 2.10 Powerful Support Services
- AI customer support integrated platform-wide
- Dedicated backend support infrastructure
- AI support chat available on all pages
- Intelligent support request routing
- 24/7 AI support availability
- WhatsApp support:
  - Chat: `8142255130`
  - Call: `8142255130`
- Contextual AI help and smart documentation
- AI-categorized issue tracker
- Live support dashboard with AI prioritization
- AI-powered searchable knowledge base
- AI-curated tutorial recommendations
- Community forum with AI moderation
- Proactive support suggestions
- Multi-language AI support with translation

### 2.11 AI Playground for World Models & Agents
- Model/agent comparison workspace
- Touch-friendly agent configuration
- Real-time model performance metrics
- Experimentation environment for AI workflows

## 3. Trial System & Demo Booking

### 3.1 Demo Booking System
- Book demo flow for Premium/Pro capabilities
- AI evaluation of demo requests
- AI-controlled trial permission grants
- Trial duration: 1 hour
- Mobile notification countdown timer during active trial

### 3.2 Token System
- 5 daily tokens per user
- Max 5 demo bookings from token allocation
- Selective AI approval (not all requests granted)
- Token balance + usage history on dashboard

### 3.3 Extra Token Purchase
- Manager contact: `9241155130`
- Flow:
  1. User requests extra tokens
  2. AI sends manager request
  3. AI authorizes manager contact
  4. Manager chat restricted to token purchase discussion
- AI-mediated communication required

## 4. Monetization & User Tiers

### 4.1 Tier Structure
- **Free**:
  - Basic Editor
  - GPT-3.5 / Omni-G 4o
  - Limited Fetcher
  - Basic Support
  - 5 daily demo tokens

- **Premium ($299/month)**:
  - All AI models (including Claude 4.5 Sonnet, Gemini 3.5, GPT Turbo, and full 10-model suite)
  - Unlimited AI chat
  - Unlimited Fetcher
  - Advanced Academy
  - Priority support
  - Increased token allocation

- **Premium Pro ($1199 lifetime)**:
  - All Premium features
  - White-labeling
  - API/source export
  - Team collaboration
  - Priority GPU access
  - Dedicated 24/7 support
  - Custom model training
  - Unlimited tokens
  - Direct manager access

### 4.2 Upgrade Modal
- Mobile Stripe-style simulated checkout
- Realistic mobile credit card form
- Payment flow:
  1. Pay Now
  2. Processing spinner
  3. Success + confetti + immediate feature unlock

### 4.3 Feature Restriction Logic
- Plan tracked through UserContext (Free/Premium/Pro)
- Locked animation + upgrade modal for restricted access attempts
- Tier-based locked overlays
- Enforce token and demo booking limits

## 5. Layout & Interaction

### 5.1 Mobile-First Responsive Layout
- Bottom navigation for primary actions
- Hamburger drawer for secondary actions
- Full-screen workspace with swipeable panels
- Slide-up AI assistant bottom sheet
- Portrait + landscape support
- Touch-first UI controls

### 5.2 Mobile Interaction Details
- High contrast neon-on-dark visuals
- Fast touch interactions
- Gesture navigation: swipe, pinch, long-press
- Haptic feedback for key actions
- Premium 2030-style futuristic aesthetic

### 5.3 Mobile-Specific Features
- Offline editing support
- Mobile notifications for build/AI events
- Floating quick-action button
- Swipe-driven file navigation
- Mobile-optimized code completion UX

## 6. Backend Infrastructure

### 6.1 AI Backend Servers
- Dedicated AI request/response processing infrastructure
- Integration with all 10 required models
- Load balancing for reliability/performance
- Response caching for repeat operations
- Robust error handling + fallback strategies
- Tier-based API rate limiting
- Monitoring and analytics for model usage/performance

### 6.2 Customer Support Backend
- AI support engine
- Ticket lifecycle backend
- Knowledge base backend + semantic search
- Multi-channel support connectors (WhatsApp + in-app)
- Support analytics and satisfaction tracking

## 7. Contact Information
- WhatsApp Support (chat/call): `8142255130`
- Token Purchase Manager: `9241155130`

## 8. Other Requirements
- Fully responsive, mobile-first implementation
- Complete touch-optimized UI for all modules
- Minimum 44×44px tap targets
- Stateful tracking for plan, tokens, trial state, restrictions
- AI helper available in all app contexts
- Prominent trial timer in notification area during active trial
- Token balance visibility on dashboard
- AI-mediated manager communication for token purchases
- Portrait and landscape optimization
- Performance/resource optimization for mobile hardware
- Mobile gesture support across interface
- Secure social login integration
- Backend integration for all AI capabilities
- Full support infrastructure with fallback/error handling
