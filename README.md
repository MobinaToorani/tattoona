# Tattoona — Tattoo Design & Planning Web App

> Plan, visualize, and share tattoo designs before stepping into the studio.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Feature Set](#2-feature-set)
3. [Tech Stack](#3-tech-stack-recommendation)
4. [System Architecture](#4-system-architecture)
5. [Tattoo Editor Architecture](#5-tattoo-editor-architecture)
6. [Skin Mapping & Realistic Rendering](#6-skin-mapping--realistic-rendering)
7. [Collaboration & Artist Workflow](#7-collaboration--artist-workflow)
8. [Frontend UX Architecture](#8-frontend-ux-architecture)
9. [UI Screen Designs](#9-ui-screen-designs)
10. [Data Model](#10-data-model)
11. [File Structure](#11-file-structure)
12. [Design System](#12-design-system)
13. [Performance Considerations](#13-performance-considerations)
14. [Scalability](#14-scalability)
15. [Privacy & Security](#15-privacy--security)

---

## 1. Project Overview

### What It Is

Tattoona is a browser-based tattoo design and planning tool. Users place tattoo artwork on body templates, adjust sizing and positioning, and share the result with their tattoo artist as a precise reference. No design experience required.

### Who It Is For

| User | Need |
|------|------|
| Tattoo enthusiasts | Visualize ideas before committing |
| First-time clients | Communicate placement clearly to artists |
| Tattoo artists | Receive accurate placement references from clients |
| Tattoo studios | Manage client design submissions and approvals |

### Core Value Proposition

The gap between what a client imagines and what an artist understands causes most tattoo regret. Tattoona eliminates that gap with a shared visual language — an exact, to-scale reference both parties can inspect before the needle touches skin.

### Key User Workflows

1. **Plan**: Select a body area, drag tattoo art onto it, adjust size and rotation
2. **Save**: Name and save the design to a personal library
3. **Share**: Send a link to a tattoo artist or export a reference image
4. **Collaborate**: Artist reviews, comments, and adjusts placement
5. **Finalize**: Export a session-ready reference sheet

---

## 2. Feature Set

### 2.1 Core MVP Features

| Feature | Description |
|---------|-------------|
| Body template selection | Prebuilt illustrated templates: forearm, upper arm, back, chest, thigh, calf |
| Tattoo image upload | Upload PNG/JPG/SVG tattoo artwork |
| Drag-and-drop placement | Drag art onto the body canvas naturally |
| Transform controls | Resize, rotate, flip, adjust opacity via visual handles |
| Layer management | Reorder, hide, show, delete tattoo layers |
| Undo / redo stack | Full history of canvas actions |
| Save designs | Named saves linked to user account |
| Design library | Browse and manage past designs |
| PNG export | Download a flat composite image |
| Shareable link | Generate a view-only link for sharing with artists |
| Artist reference sheet | Structured export with placement, scale, and artwork |

### 2.2 Advanced Features (Post-MVP)

| Feature | Description |
|---------|-------------|
| AI tattoo suggestions | Style and placement recommendations based on body area |
| Skin tone simulation | Adjust canvas skin tone to approximate real contrast |
| Tattoo aging preview | Simulate how ink fades and spreads over years |
| Mesh-based skin curvature | Warp tattoos to follow body contours realistically |
| AR camera preview | Real-time tattoo overlay on phone camera using WebXR |
| Artist edit mode | Artists can adjust placement and leave comments |
| Comment system | Inline comments anchored to canvas positions |
| Measurement display | Show estimated tattoo dimensions in centimeters |
| Studio profiles | Artist portfolios, booking integration, design submissions |
| Marketplace | Browse and purchase licensed tattoo designs |
| Stencil export | Correctly scaled artwork for stencil printing |

---

## 3. Tech Stack Recommendation

### Frontend

| Technology | Why |
|-----------|-----|
| **Next.js 14 (App Router)** | Server components for fast page loads, file-based routing, built-in API routes, Vercel-native |
| **React 18** | Component model fits the editor's modular panel architecture |
| **TailwindCSS** | Utility-first CSS keeps the design system consistent and rapid to build |
| **Konva.js** | The primary canvas rendering library (see evaluation in Section 5) |
| **Zustand** | Lightweight, ergonomic state management for canvas editor state |
| **React Query (TanStack Query)** | Server state management for API data, caching, and synchronization |

### Backend

| Technology | Why |
|-----------|-----|
| **Next.js API Routes** | Collocated with frontend, sufficient for MVP; can be extracted to a separate service later |
| **Prisma ORM** | Type-safe database access, migration management |
| **PostgreSQL** | Relational data with JSONB for flexible canvas state storage |

### Auth

| Technology | Why |
|-----------|-----|
| **Clerk** | Drop-in auth with social login, user management UI, webhook support; minimal setup for MVP |

### Storage

| Technology | Why |
|-----------|-----|
| **Cloudflare R2** | S3-compatible, zero egress cost, fast global CDN |

### Deployment

| Technology | Why |
|-----------|-----|
| **Vercel** | First-class Next.js support, preview deployments per PR, zero DevOps for MVP |
| **Supabase** | Managed PostgreSQL with real-time capability for future collaboration features |

### Future (Post-MVP)

| Technology | Use |
|-----------|-----|
| **Three.js** | 3D body surface rendering for curved skin mapping |
| **WebXR** | AR camera tattoo preview |
| **Socket.io or Supabase Realtime** | Live collaboration between client and artist |
| **Sharp** | Server-side image processing for stencil exports |

---

## 4. System Architecture

### High-Level Architecture

```mermaid
graph TD
    subgraph Client
        Browser["Browser (Next.js App)"]
        CanvasEngine["Konva.js Canvas Engine"]
        Zustand["Zustand State Store"]
    end

    subgraph Auth
        Clerk["Clerk Auth"]
    end

    subgraph Backend
        APIRoutes["Next.js API Routes"]
        Prisma["Prisma ORM"]
    end

    subgraph Data
        PostgreSQL["PostgreSQL (Supabase)"]
    end

    subgraph Storage
        R2["Cloudflare R2"]
        CDN["CDN Edge Cache"]
    end

    subgraph FutureServices["Future Services"]
        AIService["AI Suggestion Service"]
        AREngine["WebXR AR Engine"]
        RealtimeService["Supabase Realtime"]
    end

    Browser --> Clerk
    Browser --> CanvasEngine
    CanvasEngine --> Zustand
    Browser --> APIRoutes

    Clerk --> APIRoutes

    APIRoutes --> Prisma
    Prisma --> PostgreSQL

    APIRoutes --> R2
    R2 --> CDN
    CDN --> Browser

    APIRoutes -.-> AIService
    Browser -.-> AREngine
    APIRoutes -.-> RealtimeService
```

### Request Flow

```mermaid
sequenceDiagram
    participant User
    participant Browser
    participant Clerk
    participant API
    participant DB
    participant Storage

    User->>Browser: Opens app
    Browser->>Clerk: Auth check
    Clerk-->>Browser: Session token

    User->>Browser: Uploads tattoo image
    Browser->>API: POST /api/assets (with token)
    API->>Storage: Upload image to R2
    Storage-->>API: CDN URL
    API->>DB: Save asset record
    API-->>Browser: Asset URL

    User->>Browser: Saves design
    Browser->>API: POST /api/designs (canvas state JSON)
    API->>DB: Persist design
    API-->>Browser: Design ID + share link
```

---

## 5. Tattoo Editor Architecture

### Canvas Library Evaluation

| Library | Strengths | Weaknesses | Verdict |
|---------|-----------|------------|---------|
| **Konva.js** | High-level React bindings (react-konva), built-in drag/transform/layer system, good performance for 2D | No native 3D support | **Selected for MVP** |
| **Fabric.js** | Rich feature set, object model, good docs | Less idiomatic with React, slower updates | Viable alternative |
| **PixiJS** | Excellent GPU-accelerated 2D rendering | Low-level, requires more custom code for editor features | Better for games/animations |
| **Three.js** | Full 3D, WebGL shaders, AR support | Heavy, overkill for flat 2D MVP | Reserve for curved skin mapping |
| **Custom WebGL** | Maximum control | Very high development cost | Not appropriate for MVP |

**Decision**: Konva.js via `react-konva` for MVP. Its `Transformer` component provides drag, resize, rotate handles out of the box. Layer model maps directly to the product's layer concept. Three.js will be added as a secondary renderer for the advanced curved skin feature.

### Editor Module Architecture

```mermaid
graph TD
    subgraph EditorUI["Editor UI (React)"]
        LibraryPanel["Tattoo Library Panel"]
        CanvasArea["Canvas Area"]
        LayerPanel["Layer Panel"]
        ToolPanel["Tool Panel"]
        ExportPanel["Export Panel"]
    end

    subgraph CanvasEngine["Canvas Engine (Konva)"]
        Stage["Stage"]
        BodyLayer["Body Template Layer"]
        TattooLayers["Tattoo Layers"]
        TransformerNode["Transformer (handles)"]
        InteractionSystem["Interaction System"]
    end

    subgraph StateManagement["State (Zustand)"]
        DesignState["Design State"]
        HistoryStack["Undo/Redo Stack"]
        UIState["UI State"]
    end

    subgraph Services["Services"]
        AssetService["Asset Service"]
        DesignService["Design Service"]
        ExportService["Export Service"]
    end

    LibraryPanel --> AssetService
    LibraryPanel --> CanvasEngine
    LayerPanel --> DesignState
    ToolPanel --> TransformerNode
    ExportPanel --> ExportService

    CanvasArea --> Stage
    Stage --> BodyLayer
    Stage --> TattooLayers
    Stage --> TransformerNode
    TattooLayers --> InteractionSystem

    InteractionSystem --> DesignState
    DesignState --> HistoryStack
    DesignState --> TattooLayers

    ExportService --> Stage
    DesignService --> DesignState
```

### Editor Interaction Model

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> TattooSelected: Click tattoo
    Idle --> TattooDragging: Drag from library
    TattooDragging --> TattooPlaced: Drop on canvas
    TattooPlaced --> TattooSelected: Auto-select after drop
    TattooSelected --> Transforming: Drag handle
    TattooSelected --> Idle: Click canvas background
    Transforming --> TattooSelected: Release handle
    TattooSelected --> Idle: Press Escape
    TattooSelected --> Idle: Delete key (removes tattoo)
```

### State Management Design

The entire editor state is serializable JSON, enabling save/load/undo:

```typescript
// Zustand store shape
interface EditorState {
  // Design
  designId: string | null;
  designName: string;
  bodyTemplate: BodyTemplate;
  layers: TattooLayer[];
  selectedLayerId: string | null;

  // History
  past: TattooLayer[][];
  future: TattooLayer[][];

  // UI
  activePanel: 'library' | 'layers' | 'settings';
  zoom: number;
}

interface TattooLayer {
  id: string;
  assetUrl: string;
  assetId: string;
  x: number;
  y: number;
  rotation: number;      // degrees
  scaleX: number;
  scaleY: number;
  opacity: number;       // 0-1
  visible: boolean;
  name: string;
}

interface BodyTemplate {
  id: string;
  name: string;           // "Forearm", "Back", etc.
  imageUrl: string;
  width: number;
  height: number;
  placementZones: PlacementZone[];  // for future curvature
}
```

### Undo / Redo Strategy

Every state-modifying action (move, resize, rotate, add, delete) pushes the previous `layers` snapshot to `past[]`. Undo pops from `past` and pushes current to `future`. This is a memento pattern applied only to the serializable layer array, keeping memory overhead minimal.

### Export System

```mermaid
graph TD
    ExportTrigger["User clicks Export"]
    --> ExportService["Export Service"]

    ExportService --> FlatPNG["Flatten Konva Stage to PNG"]
    ExportService --> ReferenceSheet["Generate Reference Sheet"]
    ExportService --> ShareLink["Create Share Token in DB"]

    FlatPNG --> DownloadBlob["Browser download"]
    ReferenceSheet --> UploadR2["Upload to R2"]
    UploadR2 --> ReturnURL["Return CDN URL"]
    ShareLink --> ReturnSlug["Return /share/:token URL"]
```

---

## 6. Skin Mapping & Realistic Rendering

### Approach Comparison

| Approach | Realism | Complexity | Performance | Browser Support |
|----------|---------|------------|-------------|-----------------|
| **Flat overlay (MVP)** | Low | Minimal | Excellent | All browsers |
| **2D mesh warping** | Medium | Moderate | Good | All browsers |
| **Depth map projection** | Medium-High | Moderate | Good | All browsers |
| **WebGL surface mapping** | High | High | GPU-dependent | Modern only |
| **Full 3D (Three.js)** | Very High | Very High | Heavy | Modern only |

### MVP Approach: Flat Overlay

Tattoo images are composited directly on body template illustrations using Konva. No distortion is applied. This is fast, simple, and sufficient for placement planning.

### Phase 2: 2D Mesh Warping

Body templates ship with a deformation mesh — a grid of control points that describe the template's surface curvature. When a tattoo is placed over a curved zone, a mesh warp transform is applied to the tattoo image using an offscreen canvas.

```mermaid
graph TD
    UserPlaces["User places tattoo"]
    --> ZoneDetect["Detect body zone under tattoo"]
    ZoneDetect --> FetchCurvature["Fetch zone curvature map"]
    FetchCurvature --> MeshWarp["Apply mesh warp transform"]
    MeshWarp --> CompositeRender["Composite on canvas"]
    CompositeRender --> Display["Display to user"]
```

### Phase 3: WebGL Surface Mapping (Three.js)

For the highest realism, body templates map to low-poly 3D body surfaces. Tattoo artwork is applied as a texture mapped to the surface. Lighting and normal maps simulate skin texture.

- Technology: Three.js with custom UV mapping
- Body surfaces: Low-poly GLTF models per body area
- Tattoo texture: Projected onto model UV space
- Lighting: Basic ambient + directional to simulate skin depth

### Body Template Metadata Schema

```typescript
interface BodyTemplate {
  id: string;
  name: string;
  imageUrl: string;        // 2D illustration
  depthMapUrl?: string;    // grayscale height map (phase 2)
  gltfModelUrl?: string;   // 3D model (phase 3)
  width: number;
  height: number;
  placementZones: PlacementZone[];
}

interface PlacementZone {
  id: string;
  label: string;           // "inner forearm", "outer bicep"
  polygon: Point[];        // zone boundary on 2D template
  curvatureFactor: number; // 0 = flat, 1 = highly curved
  deformationMesh?: DeformationMesh;
}

interface DeformationMesh {
  gridWidth: number;
  gridHeight: number;
  controlPoints: Point[];  // displaced grid points
}
```

### Tattoo Distortion Pipeline (Phase 2+)

```mermaid
graph TD
    Place["Tattoo placed at position x,y"]
    --> Bounds["Compute tattoo bounding box"]
    Bounds --> Intersect["Intersect with placement zones"]
    Intersect --> ZoneWeight["Compute curvature weights per zone"]
    ZoneWeight --> WarpMatrix["Build warp transformation matrix"]
    WarpMatrix --> OffscreenCanvas["Render warped image to offscreen canvas"]
    OffscreenCanvas --> KonvaImage["Replace Konva Image with warped version"]
    KonvaImage --> Display["Display result"]
```

### Future AR Integration

```mermaid
graph TD
    Camera["Phone Camera Stream"]
    --> BodyDetect["Body part detection (MediaPipe / TensorFlow.js)"]
    BodyDetect --> PoseEstimate["Estimate surface orientation"]
    PoseEstimate --> AnchorPoints["Map to body template anchor points"]
    AnchorPoints --> ProjectTattoo["Project tattoo with WebXR overlay"]
    ProjectTattoo --> ARDisplay["Real-time AR preview"]
```

AR stack: WebXR API + MediaPipe Pose for body landmark detection + Three.js for overlay rendering. Architecture is compatible because the curvature metadata system already abstracts body surface data.

### Design Constraint

The rendering system is abstracted behind a `RenderEngine` interface. MVP instantiates a `FlatRenderer`. Phase 2 swaps in a `MeshWarpRenderer`. Phase 3 adds a `WebGLRenderer`. The editor UI and state management are unchanged across all phases.

---

## 7. Collaboration & Artist Workflow

### User Roles

| Role | Capabilities |
|------|-------------|
| **Client** | Create, edit, save, export, share designs |
| **Artist** | View shared designs, comment, suggest placement adjustments |
| **Studio Admin** | Manage artist profiles, view client submissions |

### Client to Artist Flow

```mermaid
sequenceDiagram
    participant Client
    participant App
    participant DB
    participant Artist

    Client->>App: Finalizes design
    Client->>App: Click "Share with Artist"
    App->>DB: Create share token (permissions: comment)
    App-->>Client: Share link + QR code

    Client->>Artist: Sends link via any channel

    Artist->>App: Opens share link
    App->>DB: Validate share token
    App-->>Artist: Read-only design view

    Artist->>App: Leaves comments / suggests adjustments
    App->>DB: Save comments
    App-->>Client: Notification of artist feedback

    Client->>App: Reviews comments
    Client->>App: Updates design if needed
    Client->>App: Finalizes and exports reference sheet
```

### Sharing & Permissions Model

```typescript
interface DesignShare {
  id: string;
  designId: string;
  token: string;           // URL-safe unique token
  createdBy: string;       // user ID
  createdAt: Date;
  expiresAt: Date | null;  // null = never expires
  permission: 'view' | 'comment' | 'edit';
  recipientEmail?: string; // optional targeted share
}
```

### Collaboration Architecture

```mermaid
graph TD
    subgraph ClientBrowser["Client Browser"]
        EditorApp["Editor App"]
    end

    subgraph ArtistBrowser["Artist Browser"]
        ReviewView["Review View"]
    end

    subgraph API["API Layer"]
        DesignAPI["Design API"]
        CommentAPI["Comment API"]
        ShareAPI["Share API"]
        ExportAPI["Export API"]
    end

    subgraph DB["Database"]
        Designs["designs"]
        Comments["comments"]
        Shares["design_shares"]
        Users["users"]
    end

    subgraph Storage["Storage"]
        Images["Tattoo Images"]
        Exports["Export Files"]
    end

    subgraph Realtime["Future: Realtime"]
        Supabase["Supabase Realtime"]
    end

    EditorApp --> DesignAPI
    EditorApp --> ShareAPI
    EditorApp --> ExportAPI

    ReviewView --> DesignAPI
    ReviewView --> CommentAPI

    DesignAPI --> Designs
    CommentAPI --> Comments
    ShareAPI --> Shares
    ExportAPI --> Storage
    ExportAPI --> Designs

    Designs --> Realtime
    Comments --> Realtime
    Realtime -.-> ArtistBrowser
    Realtime -.-> ClientBrowser
```

### Export Types

| Export | Contents | Format | Use Case |
|--------|----------|--------|----------|
| Preview Image | Body + tattoos composite | PNG | Quick share |
| Artist Reference Sheet | Placement + measurements + artwork | PDF/PNG | Studio reference |
| Stencil Layout | Tattoo outline only, scaled | PNG | Stencil printing |
| Session Prep Sheet | Location notes + design + size | PDF | Appointment prep |

---

## 8. Frontend UX Architecture

### Navigation Model

```
/ (Landing Page)
/templates (Body Template Selection)
/design (Tattoo Designer — no account required for MVP)
/design/[id] (Load saved design)
/designs (Saved Designs Library — requires auth)
/share/[token] (Shared Design View — public)
/profile (User Profile — requires auth)
```

### User Journey

```mermaid
graph TD
    Landing["Landing Page"]
    --> CTA["Click 'Start Designing'"]
    CTA --> TemplateSelect["Body Template Selection"]
    TemplateSelect --> Editor["Tattoo Designer"]

    Editor --> UploadTattoo["Upload tattoo image"]
    Editor --> DragPlace["Drag onto body"]
    DragPlace --> AdjustTransform["Resize / rotate / flip"]
    AdjustTransform --> ManageLayers["Manage layers"]
    ManageLayers --> SaveDesign["Save design"]

    SaveDesign --> AuthPrompt["Sign in if not logged in"]
    AuthPrompt --> Saved["Design saved to library"]

    Saved --> Export["Export / Share"]
    Export --> ShareLink["Send link to artist"]
    Export --> DownloadPNG["Download reference image"]

    ShareLink --> ArtistReview["Artist reviews design"]
    ArtistReview --> ArtistComment["Artist comments"]
    ArtistComment --> ClientRevise["Client revises"]
    ClientRevise --> FinalExport["Final export"]
```

### Accessibility Considerations

- All interactive elements are keyboard accessible
- Canvas operations have keyboard shortcuts (arrow keys to nudge, R to rotate, Delete to remove)
- ARIA labels on all icon buttons
- Color contrast meets WCAG AA minimum
- Focus indicators are clearly visible
- Screen reader announcements for state changes (tattoo added, saved, etc.)

### Mobile Responsiveness

On mobile screens (< 768px):

- Library panel collapses into a bottom drawer
- Layer panel collapses into a slide-up sheet
- Transform controls appear as a floating action bar above the selected element
- Canvas fills the full viewport height
- Touch gestures: pinch to zoom, two-finger rotate, tap to select

---

## 9. UI Screen Designs

### Screen 1 — Landing Page

**Purpose**: Communicate value instantly and get users into the editor within seconds.

**Elements**:
- Full-width hero with animated tattoo placement demo
- Single primary CTA: "Start Designing — Free"
- Three-step explanation: Choose body area / Upload your tattoo / Share with your artist
- Gallery of example placements
- No signup required for first use

**Interaction**: CTA routes directly to template selection. Zero friction.

---

### Screen 2 — Body Template Selection

**Purpose**: User picks which body area to work on.

**Layout**:
```
  Select a Body Area
  ──────────────────────────────────────────
  [ Forearm ]    [ Upper Arm ]   [ Back    ]
  [ Chest   ]    [ Thigh     ]   [ Calf    ]
  [ Shoulder]    [ Neck      ]   [ Ribs    ]
  ──────────────────────────────────────────
```

Each card shows a thumbnail illustration of the body area. Clicking one opens the editor with that template loaded. Users can switch templates later inside the editor.

---

### Screen 3 — Tattoo Designer (Main Editor)

**Layout** (desktop):

```
┌─────────────────────────────────────────────────────────┐
│  Tattoona         [Template ▾]    [Undo] [Redo]  [Save] │
├──────────────┬──────────────────────────────────────────┤
│              │                                          │
│  LIBRARY     │                                          │
│  ──────────  │           BODY CANVAS                   │
│  [+ Upload]  │                                          │
│              │      (body template illustration)        │
│  Recent      │                                          │
│  ┌────────┐  │       [tattoo layers placed here]        │
│  │ img 1  │  │                                          │
│  │ img 2  │  │                                          │
│  │ img 3  │  │                                          │
│  └────────┘  │                                          │
│              │                                          │
│  LAYERS      │                                          │
│  ──────────  │                                          │
│  1. Dragon   │                                          │
│  2. Flower   │                                          │
├──────────────┴──────────────────────────────────────────┤
│  [Opacity: 80%]  [Flip H]  [Flip V]  [Delete]  [Export]│
└─────────────────────────────────────────────────────────┘
```

**Canvas interactions**:
- Drag from library onto canvas to place
- Click tattoo to select (shows bounding box with handles)
- Corner handles: resize
- Top-center handle: rotate
- Double-click: rename layer

**Selected tattoo controls** (appear near the element, Canva-style):
- Rotate button (arc arrow icon)
- Flip horizontal / vertical
- Opacity slider
- Delete (trash icon)
- Duplicate

---

### Screen 4 — Save Design Modal

```
  ┌──────────────────────────────────┐
  │  Save Your Design                │
  │                                  │
  │  Name:  [My Forearm Tattoo    ]  │
  │                                  │
  │  [ Cancel ]          [ Save ]    │
  └──────────────────────────────────┘
```

If the user is not signed in, clicking Save shows: "Create a free account to save your designs." — then proceeds to Clerk auth flow and auto-saves after sign-in.

---

### Screen 5 — Export / Share Screen

```
  Export Your Design
  ──────────────────────────────────────

  [  Download Image  ]   PNG preview

  [  Share with Artist  ]
  Link: tattoona.app/share/abc123
  [ Copy Link ]   [ QR Code ]

  [  Artist Reference Sheet  ]
  PDF with placement + measurements

  ──────────────────────────────────────
```

---

### Screen 6 — Saved Designs Library

Grid of design cards. Each card shows:
- Thumbnail of body canvas composite
- Design name
- Last modified date
- Body area tag
- Overflow menu: Rename, Duplicate, Delete, Share

---

### Screen 7 — Artist Share View

Read-only view of a design. If the share token has `comment` permission:
- Comment thread on the right
- Pointer tool to anchor comments to canvas positions
- "Request Edit Access" button (notifies the client)

---

### Onboarding Overlay (First-Time Users)

A three-step tooltip tour triggered once per user (stored in localStorage for anonymous users):

1. "Pick your body area to get started"
2. "Upload your tattoo or choose from the library"
3. "Drag it onto the body and adjust the size"

Dismissible at any step. Does not block the UI.

---

### UI Flow Diagram (Complete)

```mermaid
graph TD
    Landing --> TemplateSelect
    TemplateSelect --> Editor

    Editor --> LibraryPanel
    Editor --> CanvasActions
    Editor --> LayerPanel
    Editor --> ToolBar

    LibraryPanel --> UploadAsset
    LibraryPanel --> SelectPreset

    CanvasActions --> PlaceTattoo
    PlaceTattoo --> SelectTattoo
    SelectTattoo --> TransformTattoo
    SelectTattoo --> DeleteTattoo
    TransformTattoo --> SelectTattoo

    ToolBar --> UndoAction
    ToolBar --> RedoAction
    ToolBar --> SaveAction
    ToolBar --> ExportAction
    ToolBar --> TemplateSwitch

    SaveAction --> AuthCheck
    AuthCheck -->|Not signed in| AuthFlow
    AuthCheck -->|Signed in| SaveModal
    AuthFlow --> SaveModal
    SaveModal --> SavedDesigns

    ExportAction --> ExportModal
    ExportModal --> DownloadPNG
    ExportModal --> ShareLink
    ExportModal --> ReferenceSheet

    ShareLink --> ArtistView
    ArtistView --> Comments
    Comments --> Notification
    Notification --> Editor

    SavedDesigns --> Editor
```

---

## 10. Data Model

### Entity Relationship Diagram

```mermaid
erDiagram
    USER {
        uuid id PK
        string email
        string display_name
        string avatar_url
        string role "client | artist | studio_admin"
        timestamp created_at
        timestamp updated_at
    }

    BODY_TEMPLATE {
        uuid id PK
        string name
        string slug
        string image_url
        string depth_map_url
        string gltf_model_url
        integer width_px
        integer height_px
        jsonb placement_zones
        boolean is_active
    }

    TATTOO_ASSET {
        uuid id PK
        uuid owner_id FK
        string name
        string image_url
        string thumbnail_url
        string source_type "upload | preset | marketplace"
        integer width_px
        integer height_px
        timestamp created_at
    }

    TATTOO_DESIGN {
        uuid id PK
        uuid user_id FK
        uuid body_template_id FK
        string name
        string status "draft | saved | shared | archived"
        jsonb canvas_state
        string thumbnail_url
        timestamp created_at
        timestamp updated_at
    }

    DESIGN_LAYER {
        uuid id PK
        uuid design_id FK
        uuid tattoo_asset_id FK
        string name
        integer layer_order
        float position_x
        float position_y
        float rotation
        float scale_x
        float scale_y
        float opacity
        boolean visible
    }

    DESIGN_SHARE {
        uuid id PK
        uuid design_id FK
        uuid created_by FK
        string token
        string permission "view | comment | edit"
        string recipient_email
        timestamp expires_at
        timestamp created_at
    }

    COMMENT {
        uuid id PK
        uuid design_id FK
        uuid share_id FK
        uuid author_id FK
        string body
        float anchor_x
        float anchor_y
        boolean resolved
        timestamp created_at
    }

    EXPORT_FILE {
        uuid id PK
        uuid design_id FK
        uuid generated_by FK
        string export_type "png | pdf | stencil"
        string file_url
        timestamp created_at
        timestamp expires_at
    }

    USER ||--o{ TATTOO_ASSET : "owns"
    USER ||--o{ TATTOO_DESIGN : "owns"
    TATTOO_DESIGN }o--|| BODY_TEMPLATE : "uses"
    TATTOO_DESIGN ||--o{ DESIGN_LAYER : "contains"
    DESIGN_LAYER }o--|| TATTOO_ASSET : "references"
    TATTOO_DESIGN ||--o{ DESIGN_SHARE : "shared via"
    TATTOO_DESIGN ||--o{ COMMENT : "has"
    TATTOO_DESIGN ||--o{ EXPORT_FILE : "generates"
    COMMENT }o--|| DESIGN_SHARE : "within"
```

### Key Design Decisions

- `canvas_state` (JSONB) stores the full serialized Zustand editor state as a snapshot. This enables complete restore without re-joining layers.
- `DESIGN_LAYER` rows are the normalized source of truth and used for queries (e.g., "find all designs using this asset").
- `DESIGN_SHARE` tokens are URL-safe UUIDs or nanoids, never sequential IDs.
- `EXPORT_FILE` records expire; files are deleted from storage after expiry to control costs.

---

## 11. File Structure

```
tattoona/
├── app/                          # Next.js App Router
│   ├── (marketing)/
│   │   └── page.tsx              # Landing page
│   ├── templates/
│   │   └── page.tsx              # Body template selection
│   ├── design/
│   │   ├── page.tsx              # New design (no ID)
│   │   └── [id]/
│   │       └── page.tsx          # Load saved design
│   ├── designs/
│   │   └── page.tsx              # Saved designs library
│   ├── share/
│   │   └── [token]/
│   │       └── page.tsx          # Artist share view
│   ├── profile/
│   │   └── page.tsx              # User profile
│   └── api/
│       ├── designs/
│       │   ├── route.ts          # GET list, POST create
│       │   └── [id]/
│       │       └── route.ts      # GET, PUT, DELETE
│       ├── assets/
│       │   └── route.ts          # POST upload
│       ├── shares/
│       │   └── route.ts          # POST create share
│       ├── comments/
│       │   └── route.ts          # GET, POST comments
│       └── exports/
│           └── route.ts          # POST generate export
│
├── components/
│   ├── ui/                       # Primitive UI components (Button, Modal, etc.)
│   ├── layout/
│   │   ├── Header.tsx
│   │   ├── Sidebar.tsx
│   │   └── MobileToolbar.tsx
│   └── shared/
│       ├── BodyTemplateCard.tsx
│       ├── DesignCard.tsx
│       └── ShareModal.tsx
│
├── features/
│   ├── editor/
│   │   ├── Editor.tsx            # Root editor component
│   │   ├── Canvas.tsx            # Konva stage + layers
│   │   ├── BodyLayer.tsx         # Body template render
│   │   ├── TattooLayer.tsx       # Individual tattoo layer
│   │   ├── TransformOverlay.tsx  # Konva Transformer
│   │   ├── LibraryPanel.tsx      # Asset browser + upload
│   │   ├── LayerPanel.tsx        # Layer reorder/visibility
│   │   ├── ToolBar.tsx           # Undo/redo/save/export
│   │   ├── BottomBar.tsx         # Transform controls
│   │   └── hooks/
│   │       ├── useEditorState.ts
│   │       ├── useHistory.ts
│   │       └── useExport.ts
│   │
│   ├── share/
│   │   ├── ShareView.tsx
│   │   ├── CommentThread.tsx
│   │   └── CommentPin.tsx
│   │
│   └── onboarding/
│       └── OnboardingOverlay.tsx
│
├── store/
│   ├── editorStore.ts            # Zustand design state
│   └── uiStore.ts                # Zustand UI state
│
├── lib/
│   ├── db.ts                     # Prisma client singleton
│   ├── storage.ts                # R2 upload helpers
│   ├── export.ts                 # Canvas-to-PNG, PDF generation
│   └── auth.ts                   # Clerk server helpers
│
├── prisma/
│   ├── schema.prisma
│   └── migrations/
│
├── public/
│   ├── templates/                # Body template illustrations
│   └── presets/                  # Preset tattoo assets
│
├── docs/
│   ├── api.md
│   └── editor-architecture.md
│
├── tailwind.config.ts
├── next.config.ts
└── README.md
```

---

## 12. Design System

### Color Palette

| Token | Value | Use |
|-------|-------|-----|
| `--color-bg` | `#0F0F0F` | App background |
| `--color-surface` | `#1A1A1A` | Panel backgrounds |
| `--color-surface-raised` | `#242424` | Cards, inputs |
| `--color-border` | `#2E2E2E` | Borders, dividers |
| `--color-text-primary` | `#F0F0F0` | Body text |
| `--color-text-secondary` | `#8A8A8A` | Labels, placeholders |
| `--color-accent` | `#C9A96E` | Gold — CTA buttons, selection highlights |
| `--color-accent-hover` | `#B8925A` | Hover state |
| `--color-danger` | `#E05252` | Delete, destructive actions |
| `--color-success` | `#52C47A` | Save confirmed, export ready |

Dark theme by default. A light theme may be offered post-MVP.

### Typography

| Role | Font | Size | Weight |
|------|------|------|--------|
| Display | Inter | 32px | 700 |
| Heading | Inter | 20px | 600 |
| Body | Inter | 14px | 400 |
| Label | Inter | 12px | 500 |
| Mono (measurements) | JetBrains Mono | 12px | 400 |

### Spacing

Base unit: 4px. Scale: 4, 8, 12, 16, 24, 32, 48, 64.

### Icon Style

Lucide Icons — consistent 24px stroke-based icons. Never filled style. 1.5px stroke weight.

### Interaction Feedback

| State | Treatment |
|-------|-----------|
| Hover | Subtle background lift + 150ms transition |
| Active | Scale 0.97, accent color flash |
| Selected (canvas) | Gold bounding box, corner handles |
| Loading | Skeleton screens, not spinners where possible |
| Error | Inline red message, not modal alerts |
| Success | Brief toast notification, bottom-right |

---

## 13. Performance Considerations

### Canvas Performance

- Konva renders to an HTML5 Canvas element, bypassing React's virtual DOM for the canvas layer — this ensures 60fps drag operations
- Body template images are loaded at display resolution, not native resolution; originals stored in R2 and served via CDN
- Tattoo layer images are cached in memory during a session using an LRU cache (max 50 assets)
- `requestAnimationFrame` throttling for transform events — state updates during drag fire at 60fps, DB saves are debounced to 2 seconds after the last action

### Image Optimization

- Uploads are resized server-side using Sharp before storage (max 2048px on longest edge)
- Thumbnails (300px) are generated at upload time
- WebP format used where supported; JPEG fallback
- Next.js Image component used for all non-canvas images

### Loading Strategy

- Editor canvas loads progressively: body template first, then assets
- Tattoo library uses virtual scrolling for large asset collections
- Route-level code splitting — editor bundle loads only on /design routes
- Body template metadata fetched at build time via static generation; only canvas state is dynamic

### Caching

- Body templates: cached at CDN edge (long TTL, cache-busted on update)
- User assets: private CDN URLs with short TTL
- API responses: React Query caching with 5-minute stale time for design list, immediate invalidation on mutations

---

## 14. Scalability

### Horizontal Scaling

- Next.js on Vercel scales automatically per request
- API routes are stateless — all session state is in the client (Zustand) or DB
- No WebSockets in MVP (future Supabase Realtime layer slots in without app changes)

### Storage Scaling

- Cloudflare R2 has no egress costs, scales to any volume
- Files are organized by user ID: `/{userId}/assets/{assetId}.webp`
- Export files expire after 7 days; a scheduled job (Vercel Cron) handles deletion

### Database Scaling

- Supabase PostgreSQL supports read replicas for query scaling
- `canvas_state` JSONB column avoids N+1 queries when loading a full design
- Indexes on: `user_id`, `design_id`, `share.token`, `comment.design_id`
- Connection pooling via Supabase's built-in PgBouncer

### Mobile App Path

The API layer is already REST-based and auth-agnostic (Clerk JWTs). A React Native app or native iOS/Android app can consume the same API without changes. The canvas engine (Konva) is web-only; mobile apps would use a native canvas library (Skia via React Native Skia) against the same API.

### Collaborative Features Path

Adding real-time collaboration requires:
1. Enable Supabase Realtime on the `comments` and `design_layers` tables
2. Add a Zustand subscription that merges incoming changes
3. Add presence indicators (who is viewing)

No schema changes required. The collaboration layer is additive.

### Studio / Marketplace Path

Adding studio profiles and a marketplace requires new tables (`studios`, `artist_profiles`, `marketplace_listings`) and a new user role (`studio_admin`). These are isolated from the core design flow and can be added as a separate feature module.

---

## 15. Privacy & Security

### Data Sensitivity

Users upload body images and personal tattoo ideas. This data is private by default.

### Security Measures

| Concern | Mitigation |
|---------|-----------|
| Unauthorized access to designs | All API routes validate Clerk session token; designs scoped to `user_id` |
| Share link enumeration | Share tokens are cryptographically random (nanoid, 21 chars) |
| Image upload abuse | File type validation (allowlist: PNG, JPG, SVG, WebP), max 10MB, virus scanning via Cloudflare |
| IDOR on design routes | `WHERE id = ? AND user_id = ?` on all design queries |
| Share link oversharing | Expiry timestamps, revocable tokens, permission levels |
| Body image storage | Images stored in private R2 buckets; served via signed URLs with short TTL |

### User Controls

- Users can delete all their data (designs, assets, account) in one action
- Designs are private by default; sharing is always an explicit opt-in action
- Share links can be revoked at any time
- No design content is used for AI training without explicit opt-in

---

## Development Phases

### Phase 1 — MVP (Core Editor)
Initialize Next.js project, implement body template selection, build Konva canvas editor, implement asset upload to R2, add Zustand state with undo/redo, integrate Clerk auth, add design save/load via PostgreSQL, implement PNG export and shareable links.

### Phase 2 — Collaboration
Add comment system, artist review view, reference sheet PDF export, measurement display.

### Phase 3 — Realistic Rendering
Add 2D mesh warping for curved skin simulation, depth map body templates, skin tone adjustment.

### Phase 4 — AR & AI
WebXR AR camera preview, AI tattoo suggestions, tattoo aging simulation.

### Phase 5 — Platform
Artist profiles, studio integration, marketplace.

---

*Architecture version: 1.0 — Planning complete. Ready to begin Phase 1 implementation.*
