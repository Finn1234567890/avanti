# Start

Project is built with expo and expo-router using typescript and supabase as DB

To start the project fill in .env.example with supabase User and Key
and run `npm i` and `expo start`


# Project Info 

Here you will find how I organzied my project and the general development flow I have followed. You will also find the documentation for how my DB is set up.

## Development Plan

### Phase 1: Project Setup & Authentication (Week 1)
1. Initial Setup
   - Create Expo project with TypeScript
   - Configure Expo Router
   - Set up Supabase client connection
   - Configure environment variables
   - Set up ESLint and Prettier

2. Authentication Implementation
   - Supabase Auth integration
   - Login screen
   - Registration screen
   - Phone verification system
   - Password recovery flow

### Phase 2: User Profile & Onboarding (Week 1-2)
1. Onboarding Flow
   - Name entry screen
   - Major selection screen
   - Interest tags selection
   - Profile description
   - Image upload system
   - Profile completion check

### Phase 3: Core Features (Week 2-3)
1. Profile Discovery
   - Profile card component
   - Vertical swipe navigation
   - Profile image carousel
   - Profile details display
   - Loading states and error handling

2. Friend System
   - Friend request functionality
   - Friends list view
   - Request management (accept/reject)
   - Phone number exchange system

### Phase 4: UI/UX & Navigation (Week 3-4)
1. Navigation System
   - Bottom tab navigation
   - Protected routes
   - Navigation guards
   - Deep linking setup

2. UI Components
   - Custom button components
   - Form components
   - Loading indicators
   - Error messages
   - Toast notifications

### Phase 5: Testing & Polish (Week 4-5)
1. Testing
   - Unit tests for core functionality
   - Integration tests
   - User flow testing
   - Performance testing

2. Final Polish
   - Error handling
   - Loading states
   - Animation refinement
   - Performance optimization
   - Documentation

## Technical Considerations

### Security
- Secure phone number exchange
- Data encryption
- Input validation
- Rate limiting

### Performance
- Image optimization
- Lazy loading
- Caching strategies
- Offline support

### Testing Strategy
- Unit tests for utilities
- Integration tests for API calls
- E2E tests for critical flows
- Performance benchmarks

## Dependencies
- expo
- expo-router
- @supabase/supabase-js
- react-native-elements
- expo-image-picker
- react-native-reanimated
- @react-navigation/bottom-tabs

## Git Strategy
- main: Production branch
- develop: Development branch
- feature/*: Feature branches
- bugfix/*: Bug fix branches

## Deployment Strategy
1. Development
   - Local testing
   - Development environment

2. Staging
   - TestFlight/Internal testing
   - Beta testing

3. Production
   - App Store submission
   - Play Store submission

## Avanti App Deployment Plan


### Required Assets
- [ ] App Icon (1024x1024px)
- [ ] Splash Screen (2048x2048px)
- [ ] App Store Screenshots (minimum 3)
  - Feed screen
  - Friends screen
  - Profile screen
  - All in 6.5" iPhone format
- [ ] App Preview Video (optional)

### App Store Information
- [ ] App Description
- [ ] Keywords
- [ ] Privacy Policy URL
- [ ] Support URL
- [ ] Marketing URL (optional)
- [ ] Age Rating Information


### Update app.json
```json
{
  "expo": {
    "name": "Avanti",
    "slug": "avanti",
    "version": "1.0.0",
    "orientation": "portrait",
    "icon": "./assets/icon.png",
    "splash": {
      "image": "./assets/splash.png",
      "resizeMode": "contain",
      "backgroundColor": "#ffffff"
    },
    "ios": {
      "bundleIdentifier": "com.avanti.app",
      "buildNumber": "1",
      "supportsTablet": false,
      "infoPlist": {
        "NSCameraUsageDescription": "Avanti needs camera access to let you take profile pictures",
        "NSPhotoLibraryUsageDescription": "Avanti needs photo library access to let you choose profile pictures",
        "NSPhotoLibraryAddUsageDescription": "Avanti needs access to save photos",
        "NSLocationWhenInUseUsageDescription": "Avanti needs location access to show you nearby students"
      }
    }
  }
}
```

### Environment Variables
- [ ] Ensure all development environment variables are updated for production
- [ ] Verify Supabase configuration
- [ ] Check API endpoints


### Setup Development Build
```bash
# Install EAS CLI
npm install -g eas-cli

# Login to Expo
eas login

# Configure EAS
eas build:configure

# Create development build
eas build --profile development --platform ios
```

### Test Critical Features
- [ ] Authentication flow
- [ ] Profile creation and editing
- [ ] Image upload and management
- [ ] Friend requests
- [ ] Messaging integration
- [ ] Deep linking
- [ ] Push notifications
- [ ] Offline behavior
- [ ] Background/foreground transitions


### Apple Developer Account Setup
1. Enroll in Apple Developer Program ($99/year)
2. Create necessary certificates and identifiers
3. Set up App Store Connect account

### Build Production Version
```bash
# Create production build
eas build --profile production --platform ios

# Submit to App Store
eas submit --platform ios
```

### App Store Connect Setup
1. Create new app in App Store Connect
2. Fill in required information:
   - App name: Avanti
   - Bundle ID: com.avanti.app
   - SKU: avanti-1
   - Primary language: German
3. Complete all sections:
   - App Information
   - Pricing and Availability
   - App Privacy
   - App Store Information


### Code Quality
- [ ] Remove all console.logs
- [ ] Error handling implemented
- [ ] Loading states for async operations
- [ ] No hardcoded development URLs
- [ ] Image optimization
- [ ] Bundle size optimization

### User Experience
- [ ] All flows tested
- [ ] Error messages are user-friendly
- [ ] Loading indicators in place
- [ ] Offline functionality tested
- [ ] Different screen sizes tested

### Legal & Privacy
- [ ] Privacy Policy in place
- [ ] Terms of Service completed
- [ ] Data handling compliance
- [ ] Age restrictions set
- [ ] Required permissions justified

### Support
- [ ] Support contact setup
- [ ] FAQ prepared
- [ ] User documentation ready
- [ ] Bug reporting system in place


### Monitoring
- [ ] Analytics implementation
- [ ] Crash reporting setup
- [ ] User feedback collection
- [ ] Performance monitoring

### Updates
- [ ] Version update mechanism
- [ ] Hotfix process
- [ ] Feature update pipeline
- [ ] User communication plan

## 7. Important Links

- Apple Developer Account: https://developer.apple.com
- App Store Connect: https://appstoreconnect.apple.com
- Expo Documentation: https://docs.expo.dev
- Supabase Dashboard: https://app.supabase.com

# Pflichtenheft

# TODO

## High Priority
1. Fix Page Data Loading
   - Implement proper loading states DONE
   - Avoid unnecessary reloads DONE
   - Add pull-to-refresh where appropriate DONE
   - Optimize data fetching strategies

2. Fix Profile Page Editing
   - Improve real-time updates
   - Add proper validation
   - Fix image reordering functionality 
   - Optimize debounced saves
   - Add loading indicators during saves

3. Fix Navigation Bar
   - Improve styling and layout DONE
   - Add active state indicators DONE
   - Fix navigation transitions DONE
   - Add badges for notifications/pending requests
   - Ensure consistent behavior across app
   - Rearrange navigation items for better UX DONE
   - Fix components appearing as navigation items DONE

4. Phone Number Implementation
   - Add phone number field to registration DONE
   - Implement phone number validation 
   - Set up SMS verification system 
   - Handle international phone numbers DONE

5. Phone Verification Flow
   - Implement SMS code sending
   - Add verification code input UI
   - Handle verification timeouts
   - Add resend code functionality
   - Implement security measures

6. Styling Improvements
   - Create consistent design system DONE
   - Implement dark mode support 
   - Add proper animations and transitions DONE
   - Improve accessibility DONE
   - Make UI more responsive DONE
   - Add loading skeletons 
   - Polish visual feedback DONE

7. Algortihm
   - Implement similarity sorting algorithm DONE
   - Implement penalty functionality


## Future Improvements
- Add proper error boundaries
- Implement caching strategy
- Add offline support
- Optimize image loading and caching
- Add proper TypeScript types for all components 

## Architecture & Tech Stack
- Frontend: Expo with TypeScript using Expo Router
- Backend: Node.js using TypeScript
- Database: Supabase

## User Flow

### Onboarding

#### Start Screen
- For non-logged in users:
  - Display Start/Onboarding screen with:
    - Create Account option
    - Log In option
    - Terms of Service and Privacy Policy links
- For logged in users:
  - Redirect to Home Page

#### Account Creation
1. **Create Account**
   - Supabase Authentication
   - Required fields:
     - Email (with verification)
     - Phone Number
2. **Terms Agreement**
   - Accept Terms and Conditions
   - Progress to Onboarding

#### Onboarding Process
Sequential screens with Next button:
1. Name Entry
2. Major Selection
3. Interest Tags Selection
4. Profile Description
5. Image Upload (minimum 2)
   - Gallery integration
   - Add button functionality
6. Account Finalization
   - Save to Supabase

### Home Page

#### Navigation
Bottom bar with three sections:
1. Home (Discover)
2. Friends
3. Profile

#### Profile Discovery
- Profile display:
  - Top: Profile Images (swipeable)
  - Bottom: User Details
    - Name
    - Description
    - Major
    - Tags
- Vertical swipe navigation

#### Friend Requests
- Send request button
- Updates Friendship Table

### Friend Page
Displays:
- Accepted Friends
- Outgoing Requests
- Incoming Requests

### Profile Page
- User Information Display
- Account Management
  - Delete Account option

## Database Schema
Primary keys in **bold**, Foreign keys in *italics*

### Tables
- **User**
  - **User-ID**
  - Email
  - Phone
  - Name

- **Profile**
  - **P-ID**
  - *User-ID*
  - major
  - tags
  - description
  - age

- **Images**
  - **Image-ID**
  - *P-ID*
  - url

- **Friendship**
  - **Friendship-ID**
  - *requester-ID*
  - *receiver-ID*
  - status
  - created_at

## Functional Requirements

### Core Features
- [x] Authentication (signup, login, logout)
- [x] Account Management
- [x] Profile Management
- [x] Image Handling
- [x] Friend System
- [x] Phone Number Exchange
- [x] Onboarding Flow
- [x] Navigation
- [x] Loading States
- [x] Profile Discovery
- [x] Account Recovery
- [x] Verification System
- [x] Legal Compliance

## Row Level Security

### Users Table
| Action | Policy | Purpose |
|--------|---------|----------|
| SELECT | Authenticated only | Data protection |
| UPDATE | Own profile only | Unauthorized changes prevention |
| DELETE | Own profile only | Account security |

### Profile Table
| Action | Policy | Purpose |
|--------|---------|----------|
| SELECT | Public access | Profile discovery |
| UPDATE | Own profile only | Data integrity |
| INSERT | Authenticated only | Profile ownership |

### Images Table
| Action | Policy | Purpose |
|--------|---------|----------|
| SELECT | Public access | Profile viewing |
| UPDATE | Own images only | Image management |
| INSERT | Public access | Profile setup |
| DELETE | Own images only | Image management |

### Friendship Table
| Action | Policy | Purpose |
|--------|---------|----------|
| SELECT | Involved users only | Privacy |
| UPDATE | Own connections only | Connection management |
| INSERT | Receiver only | Request handling |
| DELETE | Involved users only | Connection removal |

## Development Plan
1. Planning & Requirements
2. Design & Architecture
3. Implementation
4. Testing & QA
5. Release

## Code Conventions
- Strict TypeScript usage
- Component-based architecture
- Expo Router standards
- Feature-based organization
- JSDoc documentation

# Lastenheft

## Project Vision
Avanti facilitates connections between Uni Hamburg students with shared interests, enabling study partnerships and social connections.

## Problem Statement
Addresses the challenge of making meaningful connections beyond orientation week, providing an ongoing platform for student networking.

## Technical Architecture
- Frontend: Expo with TypeScript
- Backend: Node.js
- Database: Supabase

## Core Features
| Feature | Description | Implementation |
|---------|-------------|----------------|
| Authentication | Account creation and management | Supabase Auth |
| Profile Setup | User information and preferences | Frontend/Supabase |
| Connection System | Friend requests and matching | Backend security |
| Account Management | Data deletion and privacy | Backend integration |

## Target Audience
- Uni Hamburg students (18-28)
- Focus on academic and social connections
- Not intended for dating

## Non-Functional Requirements
- Intuitive UI/UX
- Data security
- Scalable architecture

## Project Structure

### Directory Layout
```
app/                         # Expo Router pages
├── (auth)/                 # Protected routes
│   ├── home/               # Home/discovery screen
│   ├── friends/            # Friends management
│   └── profile/            # Profile screens
├── (public)/               # Public routes
│   ├── login/             # Login screen
│   ├── register/          # Registration
│   └── onboarding/        # Onboarding flow
└── _layout.tsx            # Root layout

components/                 # Reusable components
├── auth/                  # Auth related components
├── profile/               # Profile related components
├── friends/               # Friend system components
├── ui/                    # Generic UI components
└── shared/                # Shared components

lib/                       # Core functionality
├── supabase/             # Supabase client & utils
├── hooks/                # Custom hooks
├── utils/                # Utility functions
└── types/                # TypeScript types

constants/                 # App constants
├── theme.ts              # Theme configuration
└── config.ts             # App configuration

services/                 # API services
├── auth.ts              # Authentication service
├── profile.ts           # Profile management
└── friends.ts           # Friend system

assets/                   # Static assets
├── images/              # Image assets
└── icons/               # Icon assets
```

### Directory Descriptions

#### `app/`
- Main routing directory using Expo Router
- Protected routes under `(auth)`
- Public routes under `(public)`
- Each route can have its own layout and loading states

#### `components/`
- Reusable UI components organized by feature
- `auth/`: Authentication-related components
- `profile/`: Profile-related components
- `friends/`: Friend system components
- `ui/`: Generic UI components (buttons, inputs, etc.)
- `shared/`: Components used across multiple features

#### `lib/`
- Core application functionality
- `supabase/`: Database client and utilities
- `hooks/`: Custom React hooks
- `utils/`: Helper functions and utilities
- `types/`: TypeScript type definitions

#### `constants/`
- Application-wide constants
- Theme configuration
- Environment variables and config

#### `services/`
- API and data service implementations
- Separated by domain (auth, profile, friends)
- Handles all external communication

#### `assets/`
- Static assets used in the application
- Images and icons
- Other media resources

# Authentication
- Users can sign up with phone number and email
- Users can log in with phone number and password
- Phone verification required (will be implemented using Twilio)
- Email verification not required
- Users must complete onboarding after registration

# Authentication Flow

## Registration
1. User signs up with:
   - Email (for account management)
   - Password
   - Name (for profile)

2. After signup:
   - Create Profile entry
   - Collect phone number as profile data
   - Store phone in Profile table with privacy controls

## Login
- Simple email + password authentication
- No SMS verification needed for login

## Phone Number Handling
- Phone numbers stored in Profile table
- Row Level Security ensures:
  - Users can see their own phone number
  - Users can only see phone numbers of accepted friends
  - Phone numbers hidden from non-friends

## Benefits
1. Simpler authentication flow
2. Easier testing and development
3. Lower costs (no SMS for auth)
4. Better privacy control
5. Still maintains phone number sharing functionality

## Theme

The app uses a consistent color palette defined in `lib/theme/colors.ts`:

- Primary: White (#FFFFFF)
- Primary Accent: Mint Green (#89DFC2) 
- Secondary Accent: Hot Pink (#FF69B4)

These colors are used throughout the app to maintain visual consistency. Import them from the theme file rather than hardcoding color values.
