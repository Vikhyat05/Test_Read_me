# Presentation AI Application - Complete File-by-File Documentation

## Overview

This document provides a comprehensive mapping of every file in the presentation AI application, explaining their specific purpose, role in the system architecture, and how they connect to create the complete workflow from user input to final presentation generation.

## Table of Contents

1. [Configuration & Setup Files](#configuration--setup-files)
2. [Database Layer](#database-layer)
3. [Authentication System](#authentication-system)
4. [API Routes](#api-routes)
5. [Server Actions](#server-actions)
6. [State Management](#state-management)
7. [Component Architecture](#component-architecture)
8. [Utility Libraries](#utility-libraries)
9. [Styling & Assets](#styling--assets)
10. [Application Pages & Routing](#application-pages--routing)

---

## Configuration & Setup Files

### Core Configuration

#### [`package.json`](package.json:1)
**Purpose**: Project configuration and dependency management for the presentation AI application.

**Key Dependencies**:
- **AI/ML**: `@ai-sdk/openai`, `langchain`, `together-ai` for AI content generation
- **Editor**: `@udecode/plate` (v41.x) for rich text editing with custom plugins
- **Database**: `@prisma/client`, `prisma` for PostgreSQL data management
- **Authentication**: `next-auth` v5 beta with Google OAuth integration
- **State Management**: `zustand` for client-side state
- **UI Components**: Extensive `@radix-ui` component library with `tailwindcss`
- **File Handling**: `uploadthing` for image uploads and management

**Scripts**:
- `dev`: Development server
- `build`: Production build
- `db:push`: Database schema deployment
- `db:studio`: Prisma database GUI

---

#### [`next.config.js`](next.config.js:1)
**Purpose**: Next.js application configuration including image optimization and environment setup.

**Key Features**:
- **Image Domains**: Configures allowed image sources for UploadThing (`utfs.io`), YouTube thumbnails, and Google profile images
- **Environment Validation**: Imports and validates environment variables before app startup
- **Security**: Defines trusted image hosts for the Next.js image optimization

**Workflow Integration**: Enables image display from AI generation and user uploads throughout the application.

---

#### [`src/env.js`](src/env.js:1)
**Purpose**: Environment variable validation and type safety using T3 environment pattern.

**Required Environment Variables**:
- **Database**: `DATABASE_URL` for PostgreSQL connection
- **AI Services**: `OPENAI_API_KEY`, `TOGETHER_AI_API_KEY` for content and image generation
- **Authentication**: `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `NEXTAUTH_SECRET`, `NEXTAUTH_URL`
- **Deployment**: Automatic Vercel URL detection

**Security Features**:
- Runtime validation of all environment variables
- Development vs production configuration differences
- Type-safe environment access throughout the application

---

#### [`postcss.config.mjs`](postcss.config.mjs:1)
**Purpose**: PostCSS configuration for CSS processing and Tailwind CSS compilation.

#### [`tailwind.config.ts`](tailwind.config.ts:1) 
**Purpose**: Tailwind CSS configuration with custom theme extensions and plugin integrations.

#### [`.eslintrc.cjs`](.eslintrc.cjs:1)
**Purpose**: ESLint configuration for code quality and TypeScript standards.

---

## Database Layer

### Schema & Configuration

#### [`prisma/schema.prisma`](prisma/schema.prisma:1)
**Purpose**: Database schema definition using Prisma ORM with PostgreSQL.

**Core Models**:
- **User** (lines 39-65): Authentication, profile data, role-based access control
- **BaseDocument** (lines 80-96): Generic document container supporting extensible document types
- **Presentation** (lines 98-110): Presentation-specific content stored as JSON with theme references
- **CustomTheme** (lines 112-126): User-created themes with complete styling configuration
- **Account** (lines 15-32): NextAuth integration for OAuth providers
- **FavoriteDocument** (lines 128-134): User favorites many-to-many relationship
- **GeneratedImage** (lines 136-144): AI-generated image tracking with prompts

**Key Design Patterns**:
- CUID primary keys for distributed system compatibility
- JSON storage for complex content structures (slides, themes)
- Cascade delete relationships for data integrity
- Enum-based type safety for roles and document types

**Workflow Integration**: Supports the entire presentation lifecycle from creation through editing to sharing.

---

#### [`src/server/db.ts`](src/server/db.ts:1)
**Purpose**: Prisma client configuration with environment-specific logging and connection management.

**Features**:
- **Development Logging**: Warns and errors logged for debugging
- **Production Optimization**: Error-only logging for performance
- **Global Instance**: Singleton pattern prevents connection pool exhaustion
- **Hot Reload Support**: Development instance reuse

**Usage Pattern**: Imported as `db` throughout server actions and API routes for all database operations.

---

## Authentication System

#### [`src/server/auth.ts`](src/server/auth.ts:1)
**Purpose**: NextAuth.js v5 configuration with Google OAuth and enhanced user session management.

**Authentication Flow**:
1. **Google OAuth**: Users sign in with Google accounts
2. **Database Lookup**: Checks existing user records for access permissions
3. **Session Creation**: JWT-based sessions with custom user properties
4. **Role Assignment**: Automatic role-based access control

**Custom Session Properties**:
- `hasAccess`: Feature access control flag
- `role`: User role (ADMIN/USER) with admin detection
- `location`: User location data
- `isAdmin`: Computed admin status

**Security Features**:
- Prisma adapter for secure user data storage
- JWT strategy for stateless authentication
- Role-based authorization throughout application

**Integration**: Used by all server actions and API routes for user authentication and authorization.

---

## API Routes

### AI Generation Endpoints

#### [`src/app/api/presentation/generate/route.ts`](src/app/api/presentation/generate/route.ts:1)
**Purpose**: AI-powered slide generation endpoint using OpenAI GPT-4 and LangChain for streaming XML content.

**Request Flow**:
1. **Authentication**: Validates user session
2. **Input Processing**: Receives title, outline, language, and style parameters
3. **AI Generation**: Uses ChatOpenAI with complex prompt templates
4. **Streaming Response**: Real-time XML content delivery via LangChain adapter

**AI Configuration**:
- **Model**: `gpt-4o-mini` with 0.7 temperature for creativity
- **Prompt Engineering**: Sophisticated XML template system for slide layouts
- **Output Structure**: XML format designed for parser conversion to Plate.js

**Integration**: Called by [`PresentationGenerationManager`](src/components/presentation/dashboard/PresentationGenerationManager.tsx:1) during AI content generation workflow.

---

#### [`src/app/api/presentation/outline/route.ts`](src/app/api/presentation/outline/route.ts:1)
**Purpose**: AI outline generation endpoint creating structured presentation topics from user prompts.

**Functionality**:
- **Input**: User prompt, number of cards, target language
- **Processing**: LangChain runnable sequence for prompt chaining
- **Output**: Structured markdown with H1 headings and bullet points
- **Streaming**: Real-time outline generation for immediate user feedback

**Workflow Integration**: First step in AI generation pipeline, feeds into slide generation process.

---

### File Management

#### [`src/app/api/uploadthing/route.ts`](src/app/api/uploadthing/route.ts:1) & [`src/app/api/uploadthing/core.ts`](src/app/api/uploadthing/core.ts:1)
**Purpose**: File upload service configuration using UploadThing for secure image handling.

**Features**:
- **File Types**: Image uploads only with 4MB size limit
- **Authentication**: Required user session for all uploads
- **Metadata**: User ID attachment for file ownership
- **CDN Integration**: Automatic CDN distribution for uploaded files

**Usage**: Supports custom theme logos and AI-generated image storage throughout the application.

---

### Authentication Routes

#### [`src/app/api/auth/[...nextauth]/route.ts`](src/app/api/auth/[...nextauth]/route.ts:1)
**Purpose**: NextAuth.js route handlers for authentication endpoints.

**Exports**: GET and POST handlers for OAuth flow, session management, and authentication callbacks.

---

## Server Actions

### Core Presentation Operations

#### [`src/app/_actions/presentation/presentationActions.ts`](src/app/_actions/presentation/presentationActions.ts:1)
**Purpose**: Server actions for complete presentation CRUD operations with authentication and validation.

**Key Functions**:

**[`createPresentation()`](src/app/_actions/presentation/presentationActions.ts:8)**:
- Creates new presentation with slides, metadata, and theme configuration
- Establishes BaseDocument → Presentation relationship
- Returns success/error response with presentation ID

**[`updatePresentation()`](src/app/_actions/presentation/presentationActions.ts:71)**:
- Updates existing presentation content and metadata
- Supports partial updates with ownership validation
- Handles theme changes and slide content modifications

**[`getPresentation()`](src/app/_actions/presentation/presentationActions.ts:220)**:
- Fetches presentation with authorization checks
- Supports public/private visibility logic
- Includes related BaseDocument data

**[`deletePresentations()`](src/app/_actions/presentation/presentationActions.ts:172)**:
- Bulk deletion with ownership verification
- Cascading deletes to related records
- Error handling for partial failures

**[`duplicatePresentation()`](src/app/_actions/presentation/presentationActions.ts:322)**:
- Creates copy of existing presentation
- Preserves content while allowing title customization
- Maintains user ownership

**Security Pattern**: All functions validate user sessions and verify ownership before database operations.

---

#### [`src/app/_actions/presentation/fetchPresentations.ts`](src/app/_actions/presentation/fetchPresentations.ts:1)
**Purpose**: Optimized data fetching operations with pagination and filtering.

**Functions**:

**[`fetchPresentations()`](src/app/_actions/presentation/fetchPresentations.ts:16)**:
- User's own presentations with 10-item pagination
- Ordered by most recent updates
- Returns items array and `hasMore` pagination flag

**[`fetchPublicPresentations()`](src/app/_actions/presentation/fetchPresentations.ts:52)**:
- Public presentation discovery with creator information
- Parallel count query for accurate pagination
- Includes user attribution for community features

**[`fetchUserPresentations()`](src/app/_actions/presentation/fetchPresentations.ts:92)**:
- Specific user's presentations with privacy logic
- Shows public presentations + user's own private ones
- Supports profile page functionality

**Performance Features**: Efficient pagination, selective field loading, and optimized query patterns.

---

### Theme Management

#### [`src/app/_actions/presentation/theme-actions.ts`](src/app/_actions/presentation/theme-actions.ts:1)
**Purpose**: Custom theme creation, management, and sharing with validation and file handling.

**Key Functions**:

**[`createCustomTheme()`](src/app/_actions/presentation/theme-actions.ts:20)**:
- Creates user-defined themes with complete styling configuration
- Supports logo upload integration with UploadThing
- Zod schema validation for theme data integrity
- Public/private visibility options

**[`updateCustomTheme()`](src/app/_actions/presentation/theme-actions.ts:72)**:
- Updates theme with ownership verification
- Handles logo file replacements
- Timestamp management for version tracking

**[`deleteCustomTheme()`](src/app/_actions/presentation/theme-actions.ts:140)**:
- Safe theme deletion with file cleanup
- Automatic logo file removal via UploadThing
- Resilient error handling for partial failures

**Fetching Functions**:
- [`getUserCustomThemes()`](src/app/_actions/presentation/theme-actions.ts:195): User's themes
- [`getPublicCustomThemes()`](src/app/_actions/presentation/theme-actions.ts:230): Community themes
- [`getCustomThemeById()`](src/app/_actions/presentation/theme-actions.ts:264): Single theme lookup

**Validation**: Comprehensive Zod schema validation for theme properties and file handling.

---

### User Interaction Features

#### [`src/app/_actions/presentation/toggleFavorite.ts`](src/app/_actions/presentation/toggleFavorite.ts:1)
**Purpose**: User favorites system for presentation bookmarking and organization.

**Functions**:

**[`addToFavorites()`](src/app/_actions/presentation/toggleFavorite.ts:6)**:
- Adds presentation to user favorites with duplicate prevention
- Creates FavoriteDocument junction record
- Validates presentation existence and user permissions

**[`removeFromFavorites()`](src/app/_actions/presentation/toggleFavorite.ts:41)**:
- Removes from favorites using safe deleteMany operation
- Handles non-existent favorite gracefully

**Usage**: Integrated with presentation UI components for user personalization features.

---

### AI Image Generation

#### [`src/app/_actions/image/generate.ts`](src/app/_actions/image/generate.ts:1)
**Purpose**: AI image generation using Together AI with multiple model support and permanent storage.

**Supported Models**:
- `black-forest-labs/FLUX.1-schnell-Free` (fast, free tier)
- `black-forest-labs/FLUX.1-pro` (high quality)
- `black-forest-labs/FLUX1.1-pro` (latest version)

**Process Flow**:
1. **Authentication**: User session validation
2. **AI Generation**: Together AI API call with model-specific parameters
3. **Image Download**: Fetch from temporary Together AI URL
4. **Permanent Storage**: Upload to UploadThing for CDN distribution
5. **Database Tracking**: Create GeneratedImage record with prompt

**Configuration**:
- **Resolution**: 1024x768 optimized for presentations
- **Steps**: Dynamic (4 for schnell, 28 for quality models)
- **File Naming**: Prompt-based with timestamp for organization

**Integration**: Used by [`SlideParser`](src/components/presentation/utils/parser.ts:1) during content generation for automatic image creation.

---

## State Management

#### [`src/states/presentation-state.ts`](src/states/presentation-state.ts:1)
**Purpose**: Centralized Zustand store managing all presentation-related state across the application.

**Core State Categories**:

**Presentation Data** (lines 7-24):
- `currentPresentationId`: Active presentation identifier
- `slides`: Complete slide content in PlateSlide format
- `outline`: Structured presentation topics
- `theme` & `customThemeData`: Current theme configuration

**UI State** (lines 9-24):
- `isGridView`: Dashboard view mode toggle
- `isPresenting`: Full-screen presentation mode
- `currentSlideIndex`: Active slide for navigation
- `savingStatus`: Auto-save status indicator

**Generation State** (lines 26-32):
- `shouldStartOutlineGeneration`: Triggers AI outline creation
- `shouldStartPresentationGeneration`: Triggers slide generation
- `isGeneratingOutline` & `isGeneratingPresentation`: Loading states

**Selection State** (lines 69-75):
- `isSelecting`: Multi-select mode for batch operations
- `selectedPresentations`: Array of selected presentation IDs

**Key Actions**:
- **Generation Control**: `startOutlineGeneration()`, `startPresentationGeneration()`
- **Navigation**: `nextSlide()`, `previousSlide()` with bounds checking
- **Theme Management**: `setTheme()` with custom theme data support
- **Batch Operations**: `toggleSelecting()`, `selectAllPresentations()`

**Usage Pattern**: Components subscribe to specific state slices to prevent unnecessary re-renders and maintain performance.

---

## Component Architecture

### Dashboard Components (`src/components/presentation/dashboard/`)

#### [`PresentationDashboard.tsx`](src/components/presentation/dashboard/PresentationDashboard.tsx:1)
**Purpose**: Main dashboard orchestrator component managing presentation creation and discovery.

**Responsibilities**:
- Presentation input management and validation
- Navigation to generation or editing workflows
- Template and example presentation display
- User presentation history and organization

**Integration**: Connects to presentation state, server actions, and routing for complete dashboard functionality.

---

#### [`PresentationGenerationManager.tsx`](src/components/presentation/dashboard/PresentationGenerationManager.tsx:1)
**Purpose**: Orchestrates the complete AI generation pipeline from user input to finished presentation.

**Workflow Management**:
1. **Outline Generation**: Calls outline API with user input
2. **Real-time Updates**: Streams outline creation with progress indicators
3. **Slide Generation**: Triggers detailed slide creation using outline
4. **Progressive Display**: Shows slides as they're generated and parsed
5. **Completion Handling**: Navigates to editor when generation completes

**Key Features**:
- **RequestAnimationFrame**: Smooth UI updates during streaming
- **Error Recovery**: Handles partial generation failures gracefully
- **State Coordination**: Manages complex generation state transitions

**Integration**: Primary component for AI-powered presentation creation workflow.

---

#### Supporting Dashboard Components:
- **[`PresentationInput.tsx`](src/components/presentation/dashboard/PresentationInput.tsx:1)**: Topic input with validation
- **[`PresentationControls.tsx`](src/components/presentation/dashboard/PresentationControls.tsx:1)**: Settings for slides, language, style
- **[`PresentationTemplates.tsx`](src/components/presentation/dashboard/PresentationTemplates.tsx:1)**: Pre-built templates
- **[`RecentPresentations.tsx`](src/components/presentation/dashboard/RecentPresentations.tsx:1)**: User history
- **[`PresentationsSidebar.tsx`](src/components/presentation/dashboard/PresentationsSidebar.tsx:1)**: Navigation and organization

---

### Editor Components (`src/components/presentation/editor/`)

#### [`presentation-editor.tsx`](src/components/presentation/editor/presentation-editor.tsx:1)
**Purpose**: Core Plate.js editor component with custom plugins and presentation-specific functionality.

**Editor Features**:
- **Debounced Changes**: 100ms debounce with 200ms max wait for performance
- **Custom Plugins**: Presentation-specific elements and layouts
- **Theme Integration**: Dynamic theme variable application
- **Auto-focus**: Smart focus management based on slide index
- **Layout Support**: Left, right, vertical alignments with custom CSS

**Plugin Architecture**: Integrates custom elements, native elements, and Plate.js ecosystem plugins.

**Performance**: React.memo optimization and selective re-rendering for smooth editing experience.

---

#### Custom Elements (`src/components/presentation/editor/custom-elements/`)

**[`cycle-element.tsx`](src/components/presentation/editor/custom-elements/cycle-element.tsx:1)**:
- **Purpose**: Creates circular layout visualizations with SVG wheel graphics
- **Layout**: 3-column CSS Grid with alternating left/right item placement
- **Features**: Dynamic positioning, odd item centering, scalable design
- **Integration**: Plate.js plugin with CYCLE_ELEMENT type

**[`bullets-elements.tsx`](src/components/presentation/editor/custom-elements/bullets-elements.tsx:1)**:
- **Purpose**: Enhanced bullet point layouts with custom styling
- **Features**: Multi-level bullets, custom icons, responsive design

**[`icons-element.tsx`](src/components/presentation/editor/custom-elements/icons-element.tsx:1)**:
- **Purpose**: Icon-based content sections with query-driven icon selection
- **Integration**: FontAwesome icon library with search functionality

**Additional Custom Elements**:
- **Timeline**: Sequential content visualization
- **Staircase**: Hierarchical step-by-step layouts  
- **Arrows**: Directional flow indicators
- **Pyramids**: Hierarchical information structures

**Plugin Pattern**: Each element follows Plate.js createPlatePlugin pattern with type constants and React components.

---

#### Native Elements (`src/components/presentation/editor/native-elements/`)

**[`presentation-element.tsx`](src/components/presentation/editor/native-elements/presentation-element.tsx:1)**:
- **Purpose**: Base element wrapper with presentation-specific styling

**[`presentation-heading-element.tsx`](src/components/presentation/editor/native-elements/presentation-heading-element.tsx:1)**:
- **Purpose**: Custom heading styles with theme integration

**[`presentation-image-element.tsx`](src/components/presentation/editor/native-elements/presentation-image-element.tsx:1)**:
- **Purpose**: Image handling with AI generation integration

**[`presentation-paragraph-element.tsx`](src/components/presentation/editor/native-elements/presentation-paragraph-element.tsx:1)**:
- **Purpose**: Enhanced paragraph formatting with presentation styling

---

#### Drag & Drop System (`src/components/presentation/editor/dnd/`)

**[`hooks/useDndNode.ts`](src/components/presentation/editor/dnd/hooks/useDndNode.ts:1)**:
- **Purpose**: React DND integration for element-level dragging within slides
- **Features**: HTML5 backend, custom preview generation, type-safe drop targets

**[`transforms/onDropNode.ts`](src/components/presentation/editor/dnd/transforms/onDropNode.ts:1)**:
- **Purpose**: Handles element reordering logic within slide content

**[`utils/getHoverDirection.ts`](src/components/presentation/editor/dnd/utils/getHoverDirection.ts:1)**:
- **Purpose**: Calculates drop target positioning during drag operations

---

### Theme System (`src/components/presentation/theme/`)

#### [`ThemeSelector.tsx`](src/components/presentation/theme/ThemeSelector.tsx:1)
**Purpose**: Comprehensive theme selection interface supporting built-in and custom themes.

**Features**:
- **Built-in Themes**: Gallery of 9 predefined professional themes
- **Custom Themes**: User-created themes with full customization
- **Public Themes**: Community-shared theme marketplace
- **Live Preview**: Real-time theme application with CSS variables

**Integration**: Connects to theme state, custom theme actions, and CSS variable system.

---

#### [`ThemeCreator.tsx`](src/components/presentation/theme/ThemeCreator.tsx:1)
**Purpose**: Complete custom theme creation interface with visual editors.

**Components**:
- **[`ColorPicker.tsx`](src/components/presentation/theme/ColorPicker.tsx:1)**: HSL color selection with validation
- **[`FontSelector.tsx`](src/components/presentation/theme/FontSelector.tsx:1)**: Google Fonts integration
- **[`LogoUploader.tsx`](src/components/presentation/theme/LogoUploader.tsx:1)**: UploadThing file upload
- **[`ThemePreview.tsx`](src/components/presentation/theme/ThemePreview.tsx:1)**: Live preview of changes

**Workflow**: Modal-based theme creation with form validation and real-time preview updates.

---

### Presentation Page Components (`src/components/presentation/presentation-page/`)

#### [`Main.tsx`](src/components/presentation/presentation-page/Main.tsx:1)
**Purpose**: Main presentation interface coordinator managing data loading, theme application, and state synchronization.

**Responsibilities**:
- **Data Loading**: React Query integration for presentation fetching
- **Theme Application**: Dynamic CSS variable setting based on theme configuration
- **State Hydration**: Loads presentation data into global state
- **Error Handling**: Handles missing presentations and loading states

**Integration**: Central hub connecting database data, theme system, and presentation UI.

---

#### [`PresentationSlidesView.tsx`](src/components/presentation/presentation-page/PresentationSlidesView.tsx:1)
**Purpose**: Slide display and management with drag-and-drop reordering.

**Features**:
- **Slide Reordering**: @dnd-kit/core integration for drag-and-drop
- **Keyboard Navigation**: Arrow keys and spacebar for presentation mode
- **Auto-save**: Debounced slide change detection and persistence
- **Preview Generation**: Separate preview renderers for thumbnails

**Layout**: Grid-based slide organization with responsive design.

---

#### Supporting Components:
- **[`SlideContainer.tsx`](src/components/presentation/presentation-page/SlideContainer.tsx:1)**: Individual slide wrapper
- **[`SlidePreview.tsx`](src/components/presentation/presentation-page/SlidePreview.tsx:1)**: Thumbnail generation
- **[`PresentationHeader.tsx`](src/components/presentation/presentation-page/PresentationHeader.tsx:1)**: Navigation and controls
- **[`Loading.tsx`](src/components/presentation/presentation-page/Loading.tsx:1)**: Loading states

---

### Individual Item Components

#### [`PresentationItem.tsx`](src/components/presentation/PresentationItem.tsx:1)
**Purpose**: Individual presentation card component with comprehensive interaction handling.

**Features**:
- **State Integration**: Uses presentation state for current presentation tracking
- **Async Operations**: React Query mutations for delete, rename, duplicate, favorite
- **Smart Navigation**: Routes to generation page for incomplete presentations
- **Selection Mode**: Multi-select support for batch operations
- **Status Display**: Visual indicators for generation status and privacy

**Interaction Patterns**:
- Click: Navigate to presentation
- Menu: Access actions (edit, delete, duplicate, favorite)
- Selection: Multi-select for batch operations

---

## Utility Libraries

### Parsing System

#### [`src/components/presentation/utils/parser.ts`](src/components/presentation/utils/parser.ts:1)
**Purpose**: Critical XML-to-Plate.js conversion system handling AI-generated content parsing.

**Core Classes**:

**SlideParser** (line 98):
- **`parseChunk()`**: Processes incremental XML during streaming generation
- **`finalize()`**: Completes parsing and returns final slide array
- **`convertSectionToPlate()`**: Converts individual XML sections to Plate.js format

**Key Functions**:
- **Element Mapping**: Converts XML tags (CYCLE, BULLETS, ICONS, etc.) to Plate.js elements
- **Image Integration**: Validates image queries and triggers AI generation
- **Content Validation**: Ensures complete data before processing
- **Error Recovery**: Handles malformed XML gracefully

**Types**:
```typescript
type PlateSlide = {
  id: string;
  content: PlateNode[];
  rootImage?: { query: string; url?: string };
  layoutType?: "left" | "right" | "vertical";
  alignment?: "start" | "center" | "end";
  bgColor?: string;
  width?: "L" | "M";
}
```

**Integration**: Central to AI generation pipeline, converting streaming XML to editable content.

---

### Theme System

#### [`src/lib/presentation/themes.ts`](src/lib/presentation/themes.ts:1)
**Purpose**: Built-in theme definitions and CSS variable management system.

**Theme Collection** (9 professional themes):
- **Daktilo**: Modern and clean with blue accents
- **Cornflower**: Professional and bold purple theme
- **Orbit**: Futuristic design with dynamic styling
- **Piano**: Classic black and white elegance
- **Mystique**: Dark and sophisticated purple
- **Gamma Dark**: High contrast cyan theme
- **Crimson**: Bold red passionate design
- **Sunset**: Warm orange inviting colors
- **Forest**: Natural green serene palette

**Theme Structure**:
```typescript
interface ThemeProperties {
  name: string;
  description: string;
  colors: { light: ThemeColors; dark: ThemeColors };
  fonts: { heading: string; body: string };
  borderRadius: string;
  transitions: { default: string };
  shadows: { light: ThemeShadows; dark: ThemeShadows };
}
```

**[`setThemeVariables()`](src/lib/presentation/themes.ts:444)**:
- Applies theme configuration as CSS custom properties
- Handles light/dark mode switching
- Updates all presentation-specific CSS variables

**Integration**: Used throughout the application for consistent theme application and custom theme support.

---

## Styling & Assets

### Global Styles

#### [`src/app/globals.css`](src/app/globals.css:1)
**Purpose**: Global CSS foundation with Tailwind imports and application-specific styles.

#### [`src/app/presentation.css`](src/app/presentation.css:1)
**Purpose**: Presentation-specific styles and theme variable definitions.

---

### Fonts

#### [`src/app/fonts/GeistVF.woff`](src/app/fonts/GeistVF.woff:1) & [`src/app/fonts/GeistMonoVF.woff`](src/app/fonts/GeistMonoVF.woff:1)
**Purpose**: Variable fonts for consistent typography across the application.

---

### Component Styling

#### [`components.json`](components.json:1)
**Purpose**: Shadcn/ui component configuration for consistent design system.

---

## Application Pages & Routing

### Root Application

#### [`src/app/layout.tsx`](src/app/layout.tsx:1)
**Purpose**: Root layout component providing essential providers and global configuration.

**Provider Stack**:
1. **TanStackQueryProvider**: React Query for server state management
2. **NextAuthProvider**: Authentication context
3. **ThemeProvider**: Next-themes for dark/light mode
4. **Inter Font**: Typography foundation

**Integration**: Wraps entire application with necessary context providers.

---

#### [`src/app/page.tsx`](src/app/page.tsx:1)
**Purpose**: Application landing page (currently placeholder).

---

### Presentation Routes

#### [`src/app/presentation/page.tsx`](src/app/presentation/page.tsx:1)
**Purpose**: Main presentation dashboard route displaying PresentationDashboard component.

#### [`src/app/presentation/layout.tsx`](src/app/presentation/layout.tsx:1)
**Purpose**: Presentation section layout with shared components and navigation.

#### [`src/app/presentation/[id]/page.tsx`](src/app/presentation/[id]/page.tsx:1)
**Purpose**: Individual presentation editor/viewer page with dynamic ID routing.

**Functionality**:
- Loads specific presentation by ID
- Displays editing interface or viewer based on user permissions
- Handles presentation not found scenarios

#### [`src/app/presentation/generate/[id]/page.tsx`](src/app/presentation/generate/[id]/page.tsx:1)
**Purpose**: AI generation workflow page for specific presentation.

**Features**:
- Displays generation progress and real-time updates
- Shows streaming outline and slide creation
- Redirects to editor when generation completes

---

### Authentication Routes

#### [`src/app/auth/signin/page.tsx`](src/app/auth/signin/page.tsx:1)
**Purpose**: Sign-in page with Google OAuth integration.

#### [`src/app/auth/signout/page.tsx`](src/app/auth/signout/page.tsx:1)
**Purpose**: Sign-out confirmation and redirect handling.

---

## Providers & Context

#### [`src/provider/NextAuthProvider.tsx`](src/provider/NextAuthProvider.tsx:1)
**Purpose**: NextAuth session provider wrapping for client-side authentication state.

#### [`src/provider/TanstackProvider.tsx`](src/provider/TanstackProvider.tsx:1)
**Purpose**: React Query client provider with default configuration for server state management.

#### [`src/provider/theme-provider.tsx`](src/provider/theme-provider.tsx:1)
**Purpose**: Next-themes provider for system/dark/light theme management.

---

## Additional Configuration Files

#### [`.env.example`](.env.example:1)
**Purpose**: Environment variable template for development setup.

#### [`CONTRIBUTING.md`](CONTRIBUTING.md:1)
**Purpose**: Development guidelines and contribution instructions.

#### [`LICENSE`](LICENSE:1)
**Purpose**: Project licensing information.

#### [`README.md`](README.md:1)
**Purpose**: Project overview and setup instructions.

---

## Key Integration Points & Workflows

### Complete Presentation Generation Workflow

1. **User Input**: [`PresentationDashboard`](src/components/presentation/dashboard/PresentationDashboard.tsx:1) captures topic
2. **Database Creation**: [`createEmptyPresentation`](src/app/_actions/presentation/presentationActions.ts:62) initializes record
3. **Outline Generation**: [`/api/presentation/outline`](src/app/api/presentation/outline/route.ts:1) creates structure
4. **Slide Generation**: [`/api/presentation/generate`](src/app/api/presentation/generate/route.ts:1) builds content
5. **Real-time Parsing**: [`SlideParser`](src/components/presentation/utils/parser.ts:1) converts XML to Plate.js
6. **State Updates**: [`usePresentationState`](src/states/presentation-state.ts:1) manages UI state
7. **Editor Display**: [`PresentationEditor`](src/components/presentation/editor/presentation-editor.tsx:1) enables editing

### Theme Application Pipeline

1. **Selection**: [`ThemeSelector`](src/components/presentation/theme/ThemeSelector.tsx:1) or custom creation
2. **Data Loading**: [`themes.ts`](src/lib/presentation/themes.ts:1) or database lookup
3. **CSS Application**: [`setThemeVariables()`](src/lib/presentation/themes.ts:444) updates properties
4. **Component Rendering**: All components use CSS variables for consistent theming

### Authentication & Authorization Flow

1. **OAuth**: [`src/server/auth.ts`](src/server/auth.ts:1) handles Google sign-in
2. **Session Creation**: JWT with custom user properties
3. **Database Sync**: User record creation/update with access permissions
4. **Authorization**: All server actions validate sessions before operations

This documentation provides complete visibility into every file's purpose and role in the presentation AI application, enabling developers to quickly locate relevant code for any functionality and understand the complete system architecture.
