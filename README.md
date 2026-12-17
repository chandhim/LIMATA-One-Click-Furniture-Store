<div align="center">

# 🛋️ LIMATA — One-Click Furniture Store

**AI-Assisted 3D & Augmented Reality Furniture E-Commerce Platform**

*Full-stack 3-service monorepo unifying interactive WebGL 3D viewing, one-tap mobile AR, computer-vision room spatial analysis, catalogue-grounded Gemini assistance, real-time chat, and transactional commerce.*

<br />

<!-- Tech Badges -->
[![Next.js](https://img.shields.io/badge/Next.js-15.5-000000?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-149ECA?style=for-the-badge&logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Express](https://img.shields.io/badge/Express-4.21-20232A?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.121-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Prisma_6-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.prisma.io/)
[![PyTorch](https://img.shields.io/badge/PyTorch-YOLOv8_%2B_MiDaS-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Google Gemini](https://img.shields.io/badge/Google_Gemini-GenAI_SDK-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)](https://ai.google.dev/)
[![Socket.io](https://img.shields.io/badge/Socket.io-Real--Time-010101?style=for-the-badge&logo=socket.io&logoColor=white)](https://socket.io/)
[![Turborepo](https://img.shields.io/badge/Turborepo-pnpm_Monorepo-EF4444?style=for-the-badge&logo=turborepo&logoColor=white)](https://turbo.build/)
[![License: MIT](https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge)](./LICENSE)

<br />

<img src="./docs/assets/limata-showcase.gif" alt="LIMATA Platform Showcase — Architecture & AI Pipeline" width="900" />

<br />

[Overview](#-project-overview) · [Features](#-key-features) · [Architecture](#-system-architecture) · [AI Pipeline](#-ai--computer-vision-pipeline) · [3D & AR](#-3d--mobile-ar-asset-pipeline) · [Design Patterns](#-design-patterns--architectural-principles) · [Tech Stack](#-tools--technologies) · [Getting Started](#-getting-started)

</div>

---

## 📑 Table of Contents

- [Project Overview](#-project-overview)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [AI & Computer Vision Pipeline](#-ai--computer-vision-pipeline)
- [3D & Mobile AR Asset Pipeline](#-3d--mobile-ar-asset-pipeline)
- [Design Patterns & Architectural Principles](#-design-patterns--architectural-principles)
- [Database Schema](#-database-schema)
- [Tools & Technologies](#-tools--technologies)
- [Repository Structure](#-repository-structure)
- [API & WebSocket Reference](#-api--websocket-reference)
- [Getting Started](#-getting-started)
- [Testing, Evaluation & Roadmap](#-testing-evaluation--roadmap)
- [License](#-license)

---

## 🌟 Project Overview

Online furniture shoppers face two persistent friction points: **visualizing how an item looks in 3D** and **judging whether it realistically fits their existing room**. **LIMATA** addresses both within a single full-stack platform built for a real-world furniture retailer.

Structured as a **pnpm + Turborepo monorepo** with three decoupled runtime services—a **Next.js 15** storefront & admin web app (`apps/web`), an **Express/TypeScript** transactional API gateway (`apps/api`), and a **Python/FastAPI** machine learning microservice (`apps/ai-service`)—LIMATA combines:

- **End-to-End E-Commerce Operations:** Catalogue browsing, persistent cart & wishlist, verified-purchase reviews, configurable delivery pricing, atomic PayHere + Cash-on-Delivery (COD) checkout, and a role-protected admin dashboard.
- **Interactive 3D & Native Mobile AR:** In-browser WebGL model inspection via React Three Fiber and one-tap mobile AR previews via `@google/model-viewer` (WebXR, Android Scene Viewer, iOS Quick Look), backed by automated `.glb` mesh optimization and Cloudflare R2 storage.
- **Computer Vision Spatial Heuristics & Grounded AI Chat:** Room-photo analysis using pretrained **YOLOv8n** object detection and **MiDaS_small** monocular depth estimation to compute non-metric room congestion, proximity, fit, and movement estimates, paired with a **Google Gemini** shopping assistant grounded strictly in live store inventory.

---

## ✨ Key Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🛒 Storefront & E-Commerce Core</h3>
      <ul>
        <li>Keyword search and category-based product browsing with dedicated loading, empty, and error states.</li>
        <li>DB-persisted <b>Shopping Cart</b> and <b>Wishlist</b> with reactive navbar badge counts via Zustand + TanStack Query.</li>
        <li><b>Verified-Purchase Reviews:</b> One review per user per product, gated strictly on <code>DELIVERED</code> orders.</li>
        <li><b>Dual Payment Checkout:</b> Cash on Delivery (COD) and <b>PayHere</b> online gateway with MD5 signature-verified webhooks and atomic stock validation.</li>
        <li><b>Admin Dashboard:</b> Product CRUD, multi-image + <code>.glb</code> uploads, order lifecycle transitions, user role/status management, delivery fee rules, and review moderation.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🧊 Interactive 3D & Mobile AR</h3>
      <ul>
        <li><b>In-Browser 3D Viewer:</b> Lazy-loaded (<code>ssr: false</code>) React Three Fiber + drei canvas with orbit/presentation controls, auto-framing bounds, and studio lighting.</li>
        <li><b>One-Tap Mobile AR Launcher:</b> Powered by <code>@google/model-viewer</code> targeting WebXR, Android Scene Viewer, and iOS Quick Look, with a post-AR <i>"Add to Cart"</i> flow.</li>
        <li><b>Automated GLB Optimization:</b> Uploaded <code>.glb</code> models (up to 100 MB) are processed server-side with <code>gltfpack</code> (meshopt compression & simplification) before R2 upload.</li>
        <li><b>CORS-Safe Asset Delivery:</b> Next.js <code>/r2-models/*</code> proxy rewrites serve R2-hosted models seamlessly to both 3D and AR viewers.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🧠 AI Room Analysis & Placement</h3>
      <ul>
        <li><b>Placement Suitability Check:</b> Capture or upload a room photo on any product page to estimate room congestion, nearest obstacle proximity, dimensional fit (including 90° rotation), and movement clearance.</li>
        <li><b>Honest Non-Metric Guardrails:</b> Refuses to fabricate centimetre precision from relative depth; surfaces explicit statuses (<code>DIMENSIONS_UNAVAILABLE</code>, <code>INSUFFICIENT_SCENE_DATA</code>) and caps confidence when data is incomplete.</li>
        <li><b>Shop This Room:</b> Detects key furniture classes (<code>couch</code>, <code>bed</code>, <code>dining table</code>, <code>tv</code>), infers space availability, and suggests complementary in-stock items.</li>
        <li><b>Spatial Alternatives:</b> Automatically ranks up to 3 same-category alternatives that fit the room without re-running CV inference.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>💬 Grounded AI Assistant & Live Chat</h3>
      <ul>
        <li><b>Catalogue-Grounded Gemini Chatbot:</b> Receives active room-analysis context and live product inventory; enforces 13 grounding rules and structured JSON output (<code>reply</code> + <code>recommended_product_ids</code>).</li>
        <li><b>Anti-Hallucination ID Hydration:</b> The Express gateway validates every product ID returned by the LLM against the real PostgreSQL catalogue before rendering product cards.</li>
        <li><b>Real-Time Customer-to-Seller Chat:</b> JWT-authenticated <code>Socket.io</code> messaging with personal user rooms, shared <code>admin-room</code> fan-out, DB message history, and inline product preview cards.</li>
        <li><b>Notifications Center:</b> Live socket alerts for chat messages and DB-backed order/payment notifications synced via 30-second query polling.</li>
      </ul>
    </td>
  </tr>
</table>

---

## 🏛️ System Architecture

### 1. High-Level 3-Service Runtime Topology

LIMATA isolates compute-intensive PyTorch inference from standard transactional web traffic by placing an **Express API Gateway** between the **Next.js Frontend** and the **FastAPI AI Microservice**.

```mermaid
flowchart LR
  subgraph Client["Browser · apps/web (Next.js 15 + React 19)"]
    UI["Storefront & Admin UI"]
    V3D["Product3DViewer\n(React Three Fiber + drei)"]
    AR["ARLauncherView\n(@google/model-viewer)"]
    AIUI["Room Analysis & AiChatWidget"]
    CHAT["ChatWidget & NotificationCenter"]
  end

  subgraph API["API Gateway · apps/api (Express + TypeScript)"]
    REST["REST API Layer\n(65 Route Registrations · Zod)"]
    SIO["Socket.io Server\n(JWT Handshake Auth)"]
    GLB["GLB Optimizer\n(gltfpack child process)"]
    AICL["AI Service Proxy\n(Axios · Catalogue Injection)"]
  end

  subgraph AISVC["ML Microservice · apps/ai-service (FastAPI + PyTorch)"]
    LOADER["ModelRegistry & ModelLoader\n(Lazy Load · Per-Model Lock)"]
    ORCH["AIOrchestrator\n(YOLOv8n → MiDaS_small)"]
    SPATIAL["SpatialAnalysisEngine\n(Median Depth per BBox)"]
    PLACE["Placement Heuristics\n(Congestion · Fit · Movement)"]
    REC["RecommendationService\n(Gemini + Keyword Fallback)"]
    BOT["ChatbotService\n(Grounded Gemini JSON)"]
  end

  DB[("PostgreSQL\n(Prisma 6 · 19 Models)")]
  R2[("Cloudflare R2\n(Images & .glb Models)")]
  GEM[["Google GenAI API\n(Gemini)"]]
  PH[["PayHere Gateway"]]

  UI -- "REST (/api/*)" --> REST
  CHAT -- "REST + WebSockets" --> REST
  CHAT <-- "Chat Events" --> SIO
  AIUI -- "Multipart Photo / JSON" --> REST

  REST --> DB
  SIO --> DB
  REST -- "Multer Buffer → Optimize" --> GLB --> R2
  REST -- "Images Upload" --> R2
  V3D -- "GET /r2-models/* rewrite" --> R2
  AR -- "GET /r2-models/* rewrite" --> R2

  REST --> AICL
  AICL --> ORCH
  AICL --> REC
  AICL --> BOT
  ORCH --> LOADER
  ORCH --> SPATIAL --> PLACE
  REC --> GEM
  BOT --> GEM

  UI -- "MD5 Hash Redirect" --> PH
  PH -- "Verified Webhook (/api/payment/notify)" --> REST
```

### 2. Service Communication Summary

| Boundary | Protocol / Mechanism | Purpose & Implementation Details |
| :--- | :--- | :--- |
| **Web → API** | HTTP/REST (`/api/*`) + Bearer JWT | All commerce, auth, admin, and AI proxy calls validated with Zod. |
| **Web ⇄ API** | `Socket.io` (JWT in `handshake.auth.token`) | Real-time customer-seller chat and live chat notifications across `user:{id}`, `admin-room`, and `conversation:{id}`. |
| **API → AI Service** | Internal HTTP via Axios (`AI_SERVICE_URL`, 60s timeout) | Gateway injects live product inventory into AI payloads and re-hydrates/filters returned product IDs against PostgreSQL. |
| **API → Storage** | S3-Compatible SDK (`PutObject` to Cloudflare R2) | Processes uploaded images and `gltfpack`-optimized `.glb` files; gracefully falls back to local `./uploads` when R2 env vars are unset. |
| **Web → 3D Assets** | Next.js Rewrite (`/r2-models/*`) | Proxies R2 model URLs through the web origin so WebGL and `<model-viewer>` avoid cross-origin texture/CORS issues. |

### 3. Transactional Checkout & Order State Machine

To prevent abandoned online checkouts from reserving inventory or polluting admin order lists, PayHere payments stage a **`CheckoutAttempt`** first and convert it into a real **`Order`** only inside an atomic `prisma.$transaction` triggered by a signature-verified webhook.

```mermaid
sequenceDiagram
  autonumber
  actor Customer
  participant Web as Next.js Storefront
  participant API as Express API
  participant DB as PostgreSQL (Prisma)
  participant PH as PayHere Gateway

  Customer->>Web: Submit Checkout (PayHere)
  Web->>API: POST /api/orders (server computes totals)
  API->>DB: Create CheckoutAttempt (no stock decrement)
  API->>Web: Return CheckoutAttempt + MD5 Payment Hash
  Web->>PH: Redirect Customer to PayHere
  PH-->>API: POST /api/payment/notify (md5sig, status_code=2)
  API->>API: Verify PayHere MD5 Signature
  API->>DB: BEGIN prisma.$transaction
  Note over API,DB: 1. Re-verify product stock<br/>2. Create Order & OrderItems (same ID)<br/>3. Decrement stock & clear Cart<br/>4. Delete CheckoutAttempt
  API->>DB: COMMIT + Create Order/Payment Notifications
  API-->>PH: 200 OK
```

```mermaid
stateDiagram-v2
  [*] --> ACCEPTED : COD Placed / PayHere Paid Webhook
  ACCEPTED --> SHIPPED : Admin Ships (requires paymentStatus == PAID for PayHere)
  ACCEPTED --> CANCELLED : Customer or Admin Cancels (atomic stock restore)
  SHIPPED --> DELIVERED : Admin Confirms Delivery (COD flips to PAID)
  DELIVERED --> [*]
  CANCELLED --> [*]
```

---

## 🤖 AI & Computer Vision Pipeline

The AI subsystem (`apps/ai-service`) is designed around **deterministic explainability**: computer vision extracts structured spatial evidence, deterministic heuristics compute transparent suitability verdicts, and the LLM explains results and ranks catalogue matches without fabricating dimensions or unavailable products.

### Pipeline Execution Flow

```mermaid
flowchart TD
  IN["Room Photo Upload\n(JPEG / PNG / WEBP · max 10 MB)"] --> VALID["Express Gateway\nMIME + Size Validation & Catalogue Fetch"]
  VALID --> ORCH["FastAPI AIOrchestrator\nanalyze_spatial_layout()"]

  subgraph CV["Computer Vision Stage (Sequential CPU PyTorch)"]
    ORCH --> YOLO["1. YOLOv8n (Ultralytics COCO)\nObject Detection → DetectionResult DTO"]
    YOLO --> MIDAS["2. MiDaS_small (Torch Hub)\nMonocular Inverse Depth → DepthResult DTO"]
  end

  MIDAS --> SPATIAL["3. SpatialAnalysisEngine\nMedian Inverse Depth per BBox\nScene Mean / Min / Max / Variance\nNearest-to-Furthest Ordering"]

  SPATIAL --> BRANCH{"Endpoint Path"}

  BRANCH -- "/placement" --> HEUR["4a. Placement Evaluator\n• Congestion Index\n• Obstacle Proximity Ratio\n• Dimensional Fit (+90° Rotation)\n• Movement Space Projection\n• Up to 3 Fitting Alternatives"]

  BRANCH -- "/visual-recommend" --> VMAP["4b. Visual Recommendation\nTop Mapped Class (couch/bed/tv/dining table)\n→ Category & Space Availability"]
  VMAP --> REC["RecommendationService\nHard Filters (Stock/Price/Category)\n→ Gemini Relevance Scoring\n(Fallback: Deterministic Keyword Scorer)"]

  HEUR --> CTX["Optional Browser Context Dispatch"]
  REC --> CTX
  CTX --> CHAT["Gemini ChatbotService\n13 Grounding Rules + Live Catalogue\n→ Structured JSON {reply, recommended_product_ids}"]
  CHAT --> HYDRATE["Express Gateway\nValidate & Hydrate Product IDs + Persist AiMessage"]
```

### Spatial Placement Heuristics Specification

Because monocular depth estimation (`MiDaS_small`) produces **relative inverse depth** rather than calibrated metric coordinates, the placement engine (`apps/ai-service/app/ml/placement/`) explicitly frames outputs as **non-metric estimates** and enforces strict refusal states:

| Evaluation Module | Formula / Decision Rule | Code Location |
| :--- | :--- | :--- |
| **Congestion Index** | `0.4 × min(1, 0.05 × object_count) + 0.6 × min(1, Σ bbox_area / image_area)` — `> 0.7` unsuitable, `> 0.4` warning | `ml/placement/constraints.py` |
| **Obstacle Proximity** | Region flagged as blocked if nearest object's median inverse depth exceeds `2.0 × scene_mean` | `ml/placement/constraints.py` |
| **Dimensional Fit** | Estimates available footprint from an assumed uncalibrated `400 × 350 cm` room frame scaled by `(1 - congestion)`; tests standard and 90° rotated orientation if rotatable | `ml/placement/compatibility.py` |
| **Movement Space** | `projected_congestion = congestion + footprint_ratio × 0.5` (`≥ 0.85` severely restricted, `≥ 0.60` or blocked region restricted) | `ml/placement/movement.py` |
| **Refusal & Confidence** | Returns `DIMENSIONS_UNAVAILABLE` or `INSUFFICIENT_SCENE_DATA` rather than guessing; caps confidence at `0.5` when fit/movement inputs are missing | `ml/placement/evaluator.py` |
| **Alternative Ranking** | Ranks up to 3 same-category in-stock candidates whose dimensions pass fit checks (largest fitting footprint first) reusing the already-computed spatial result | `ml/placement/alternatives.py` |

### Model Lifecycle & Grounded LLM Controls

- **Registry + Thread-Safe Lazy Loader:** Models (`yolov8n.pt` and `MiDaS_small`) are registered on FastAPI startup in `ModelRegistry` (`ml/registry.py`) and lazily initialized on first request by `ModelLoader` (`ml/model_loader.py`) using a double-checked per-model `threading.Lock` and explicit lifecycle states (`NOT_LOADED`, `LOADING`, `READY`, `FAILED`).
- **Grounded Chatbot (`ChatbotService`):** Injects 13 strict grounding rules, room-analysis context (`AIContext`), and live store inventory into `google-genai` JSON mode (`{"reply", "recommended_product_ids"}`). The Express gateway (`ai.service.ts`) persists authenticated histories in `AiConversation` / `AiMessage` and strips any product ID not present in the database.
- **Resilient Recommendation Fallback:** `RecommendationService` scores candidates via Gemini (`temperature: 0.2`) with strict room-isolation rules, automatically falling back to a deterministic token-matching scorer (`_keyword_score`) if the LLM call fails.

---

## 🧊 3D & Mobile AR Asset Pipeline

```mermaid
flowchart LR
  ADMIN["Admin Product Form\n(.glb Upload ≤ 100 MB)"] --> MULTER["Express Multer\n(Memory Buffer)"]
  MULTER --> OPT["gltf-optimizer.service.ts\ngltfpack -cc -si 0.1 -tl 1024 -kn -km\n(Meshopt Compression + Simplification)"]
  OPT -- "Success or Safe Fallback\nto Original Buffer" --> R2["Cloudflare R2\n(or Local ./uploads Fallback)"]
  R2 --> REWRITE["Next.js Rewrite\n/r2-models/*"]
  REWRITE --> R3F["In-Browser 3D Viewer\nReact Three Fiber + drei\n(next/dynamic ssr: false)"]
  REWRITE --> MV["Mobile AR Launcher\n@google/model-viewer\n(WebXR · Scene Viewer · Quick Look)"]
```

- **Safe Optimization Degradation:** If `gltfpack` fails or times out (120s cap), `optimizeGlb()` gracefully preserves the original buffer and reports `reductionPercentage: "0.00"` so product publishing is never blocked.
- **Zero-SSR WebGL Isolation:** `Product3DViewer` is loaded via `next/dynamic({ ssr: false })` with `PresentationControls`, `<Bounds fit>`, and `dpr={[1, 1.5]}` to keep Three.js out of server bundles and avoid hydration mismatches.

---

## 🧩 Design Patterns & Architectural Principles

Every major subsystem applies concrete software engineering patterns visible directly in the codebase:

| Pattern / Principle | Where Implemented | Engineering Rationale |
| :--- | :--- | :--- |
| **API Gateway / BFF Proxy** | `apps/api/src/modules/ai/ai.service.ts` | Shields the FastAPI ML service from public traffic, centralizes JWT auth and upload limits, injects live DB catalogue context, and re-hydrates/validates AI-returned product IDs. |
| **Modular Layered Architecture** | `apps/api/src/modules/*` (`route → controller → service → repository`) | Clean separation across 13 domain modules: routes handle HTTP/Multer/middleware, controllers handle request/response mapping, services enforce business rules, and repositories encapsulate Prisma queries. |
| **Orchestrator / Facade** | `apps/ai-service/app/ml/ai_orchestrator.py` | Coordinates YOLOv8n detection, MiDaS depth estimation, and `SpatialAnalysisEngine` fusion behind a single interface so models remain completely decoupled from each other. |
| **Registry + Singleton + Double-Checked Locking** | `apps/ai-service/app/ml/registry.py`, `model_loader.py`, `dependencies.py` | Separates model metadata from heavy weight loading; per-model `threading.Lock` ensures thread-safe lazy initialization without duplicate PyTorch allocations. |
| **Adapter / Anti-Corruption Layer** | `apps/ai-service/app/ml/converters.py` | Translates raw Ultralytics/PyTorch tensors into pure internal domain DTOs (`DetectionResult`, `DetectedObject`, `BoundingBox`, `DepthResult`), isolating downstream spatial logic from ML library internals. |
| **Strategy & Graceful Fallback** | `recommendation_service.py`, `storage.ts`, `glb-optimizer.service.ts` | Swaps seamlessly to deterministic fallbacks when external dependencies fail or are unconfigured (Gemini → keyword scorer; Cloudflare R2 → local disk; `gltfpack` → raw GLB buffer). |
| **Finite State Machine (FSM)** | `apps/api/src/modules/orders/order.service.ts` | Enforces legal `OrderStatus` transitions (`ACCEPTED → SHIPPED → DELIVERED` / `CANCELLED`), blocks shipping unpaid PayHere orders, and atomically updates payment/stock invariants. |
| **Two-Phase Staging & Atomic Transactions** | `CheckoutAttempt` + `payment.service.ts` (`prisma.$transaction`) | Prevents ghost orders and stock drift by deferring order creation and inventory decrement until verified payment webhook confirmation. |
| **Room-Based Pub/Sub Messaging** | `apps/api/src/socket/socket.server.ts`, `chat.socket.ts` | Uses logical rooms (`user:{id}`, `admin-room`, `conversation:{id}`) so messages and notifications reach users across multiple tabs and route to any online admin without tracking raw socket IDs. |
| **Feature-Sliced Frontend + Dual State Split** | `apps/web/src/features/*` (TanStack Query + Zustand) | Groups UI, hooks, and API calls by domain feature; separates server cache/synchronization (`TanStack Query`) from ephemeral client/UI state (`Zustand` auth, cart count, wishlist count). |
| **Centralized Error & Schema Validation** | `error-handler.ts`, `*.validation.ts` (Zod), `core/exceptions.py` (Pydantic) | Normalizes `ZodError` (`400`), Prisma unique/not-found errors (`P2002`→`409`, `P2025`→`404`), and custom `ApiError` / `AIServiceException` payloads into predictable JSON responses. |

---

## 🗄️ Database Schema

Managed via **Prisma 6** (`prisma/schema.prisma`, **19 models**, **6 enums**, **14 migrations**) targeting **PostgreSQL**.

```mermaid
erDiagram
  User ||--o{ Order : places
  User ||--o| Cart : owns
  User ||--o| Wishlist : owns
  User ||--o{ Review : writes
  User ||--o{ AiConversation : has
  User ||--o{ CheckoutAttempt : initiates

  Category ||--o{ Product : categorizes
  Product ||--o{ OrderItem : "ordered in"
  Product ||--o{ CartItem : "added to"
  Product ||--o{ WishlistItem : "saved in"
  Product ||--o{ Review : receives

  Order ||--|{ OrderItem : contains
  CheckoutAttempt ||--|{ CheckoutAttemptItem : stages
  Cart ||--o{ CartItem : contains
  Wishlist ||--o{ WishlistItem : contains
  Conversation ||--o{ Message : logs
  AiConversation ||--o{ AiMessage : stores
```

<details>
<summary><b>View All 19 Prisma Models & 6 Enums</b></summary>

- **Models:** `User`, `Product`, `Category`, `Cart`, `CartItem`, `Wishlist`, `WishlistItem`, `CheckoutAttempt`, `CheckoutAttemptItem`, `Order`, `OrderItem`, `Review`, `Conversation`, `Message`, `AiConversation`, `AiMessage`, `Notification`, `DeliveryConfiguration`, `StoreSetting`
- **Enums:** `Role` (`CUSTOMER`, `ADMIN`), `OrderStatus` (`ACCEPTED`, `SHIPPED`, `DELIVERED`, `CANCELLED`), `PaymentMethod`, `PaymentStatus`, `DeliveryMethodEnum`, `AiRole`

</details>

---

## 🛠️ Tools & Technologies

| Layer | Technologies |
| :--- | :--- |
| **Frontend (`apps/web`)** | Next.js 15.5 (App Router), React 19, TypeScript 5.9, Tailwind CSS 4, TanStack Query 5, Zustand 5, React Hook Form + Zod, Lucide Icons, Sonner, Socket.io Client |
| **3D & Augmented Reality** | Three.js, React Three Fiber 9, `@react-three/drei` 10, `@google/model-viewer` 4, `gltfpack` (meshopt GLB optimization) |
| **Backend API (`apps/api`)** | Node.js, Express 4, TypeScript, Prisma ORM 6, PostgreSQL, Socket.io 4, JWT (`jsonwebtoken`), `bcryptjs`, Zod, Multer, Axios, AWS SDK S3 (`@aws-sdk/client-s3` for Cloudflare R2) |
| **AI Service (`apps/ai-service`)** | Python 3.11, FastAPI, Uvicorn, Pydantic v2 & `pydantic-settings`, PyTorch, Ultralytics (`YOLOv8n`), Intel MiDaS (`MiDaS_small` via `timm`/Torch Hub), OpenCV, Pillow, NumPy, Google GenAI SDK (`google-genai`) |
| **Payments & Cloud Infra** | PayHere Payment Gateway (MD5 signature webhooks), Cloudflare R2 Object Storage, Docker & Docker Compose, Cloud Run / Render / Vercel-ready configs |
| **Monorepo & Quality** | Turborepo 2.5, pnpm Workspaces (`packages/types`, `packages/ui`, `packages/config`), ESLint, Prettier, `pytest`, `node:test` |

---

## 📁 Repository Structure

```text
LIMATA-One-Click-Furniture-Store/
├── apps/
│   ├── web/                          # Next.js 15 Storefront, Admin Dashboard, 3D/AR & AI UI
│   │   ├── public/                   # Static images & assets
│   │   └── src/
│   │       ├── app/                  # 28 App Router pages (storefront, account, messages, admin)
│   │       ├── components/           # Shared layout (Navbar, MainLayout) & UI primitives
│   │       ├── features/             # Feature-sliced modules (products, ai, cart, chat, orders, admin...)
│   │       ├── lib/                  # Axios client, Socket.io client, helpers
│   │       └── providers/            # QueryClient, Auth & Socket providers
│   ├── api/                          # Express TypeScript API Gateway & Socket.io Server
│   │   └── src/
│   │       ├── config/               # Environment loader & configuration
│   │       ├── lib/                  # Prisma client, JWT, R2 storage, AI axios client, gltfpack optimizer
│   │       ├── middleware/           # authenticate, optional-authenticate, authorize(Role), errorHandler
│   │       ├── modules/              # 13 domain modules (auth, products, cart, orders, payments, ai, chat...)
│   │       └── socket/               # Socket.io JWT server & room-based chat handlers
│   └── ai-service/                   # Python FastAPI Computer Vision & Gemini Microservice
│       ├── app/
│       │   ├── api/routes/           # 8 FastAPI endpoints (placement, visual-recommend, chat, recommend...)
│       │   ├── core/                 # Settings, logging, custom exceptions, Gemini client
│       │   ├── ml/                   # Registry, ModelLoader, AIOrchestrator, Converters, Spatial & Placement engines
│       │   ├── models/               # Pydantic request & response schemas
│       │   └── services/             # Placement, Visual Recommendation, Recommendation, Chatbot services
│       ├── tests/                    # 68 automated unit & integration test functions (pytest)
│       ├── Dockerfile                # Python 3.11-slim CPU PyTorch container (pre-fetches YOLO/MiDaS)
│       └── docker-compose.yml        # Containerized AI service with healthcheck
├── packages/
│   ├── types/                        # Shared TypeScript interfaces (@limata/types)
│   ├── ui/                           # Shared React components (@limata/ui)
│   └── config/                       # Shared ESLint, Prettier & TypeScript presets (@limata/config)
├── prisma/
│   ├── schema.prisma                 # 19 models & 6 enums (PostgreSQL)
│   └── migrations/                   # 14 versioned SQL migrations
├── evaluation/                       # 15-image end-to-end AI latency baseline harness & CSV reports
├── scripts/                          # E2E scripts, DB utilities, bundled gltfpack binaries (Win/Linux)
├── docs/                             # Architecture audits, setup guides & README showcase assets
├── turbo.json                        # Turborepo task pipeline (build, dev, lint, typecheck)
└── pnpm-workspace.yaml               # Workspace definition (apps/*, packages/*)
```

---

## 🔌 API & WebSocket Reference

### Express Gateway REST Groups (`apps/api` — 65 Route Registrations)

| Base Path | Module | Capabilities |
| :--- | :--- | :--- |
| `/api/v1/health` | Health | Service availability probe |
| `/api/auth` | Auth | Registration, login (`bcryptjs` + JWT), profile, current user |
| `/api/products` | Products | Public catalogue search/category filter, product detail, admin CRUD, multi-image & `.glb` upload |
| `/api/products/:id/reviews` | Reviews | Verified-purchase customer reviews & ratings |
| `/api/cart` & `/api/wishlist` | Cart / Wishlist | Persistent user cart & wishlist item management |
| `/api/orders` & `/api/delivery` | Orders & Delivery | Server-priced order placement, customer cancel, admin FSM transitions, delivery charge configs |
| `/api/payment` | Payments | PayHere hash creation (`/create`) and MD5 signature-verified webhook (`/notify`) |
| `/api/ai` | AI Proxy | `/placement`, `/visual-recommend`, `/recommend`, `/chat` (optional auth), conversation history, `/health` |
| `/api/chat` & `/api/notifications` | Support & Alerts | Conversation history, admin inbox, unread counts, mark-as-read |
| `/api/admin` & `/api/public` | Admin & Settings | User role/status management, admin metrics, store settings |

### FastAPI ML Endpoints (`apps/ai-service` — 8 Routes)

`GET /health` · `POST /placement` · `POST /visual-recommend` · `POST /recommend` · `POST /chat` · `POST /detect` · `POST /depth` · `POST /analyze`

### Real-Time `Socket.io` Events (9 Events · 3 Room Types)

- **Rooms:** `user:{userId}` (customer personal channel), `admin-room` (all connected admins), `conversation:{id}` (active thread)
- **Client → Server:** `join_conversation`, `leave_conversation`, `send_message`, `typing`
- **Server → Client:** `message_received`, `message_sent`, `notification`, `user_typing`, `error`

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** `>= 20` & **pnpm** `9.12+` (`corepack enable`)
- **PostgreSQL** `14+` (local instance or managed Supabase/Neon)
- **Python** `3.11+` (for running `apps/ai-service` natively) **or Docker**

### 1. Clone & Install Workspace Dependencies

```bash
git clone https://github.com/<your-username>/LIMATA-One-Click-Furniture-Store.git
cd LIMATA-One-Click-Furniture-Store
pnpm install
```

### 2. Configure Environment Variables

Copy the example environment files and populate your credentials:

```bash
cp .env.example .env
cp apps/api/.env.example apps/api/.env
cp apps/web/.env.example apps/web/.env.local
cp apps/ai-service/.env.example apps/ai-service/.env
```

<details>
<summary><b>Key Environment Variables Reference</b></summary>

| Service | Variable | Description |
| :--- | :--- | :--- |
| `apps/api` | `DATABASE_URL`, `DIRECT_URL` | PostgreSQL connection strings for Prisma |
| `apps/api` | `JWT_SECRET` | Secret key for signing JWTs |
| `apps/api` | `AI_SERVICE_URL` | FastAPI base URL (default `http://localhost:8000`) |
| `apps/api` | `PAYHERE_MERCHANT_ID`, `PAYHERE_MERCHANT_SECRET` | PayHere gateway credentials (required for card payments) |
| `apps/api` | `R2_ENDPOINT`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET_NAME`, `R2_PUBLIC_URL` | Cloudflare R2 storage *(optional locally — falls back to `./uploads`)* |
| `apps/web` | `NEXT_PUBLIC_API_BASE_URL`, `NEXT_PUBLIC_AI_API_URL` | Public URLs for Express API & AI service |
| `apps/ai-service` | `GEMINI_API_KEY` | Google AI Studio API key (required for `/chat` & Gemini ranking) |

</details>

### 3. Initialize Database & Prisma Client

```bash
pnpm prisma:generate
pnpm prisma:migrate
pnpm prisma:seed
```

### 4. Start the Services

**Option A — Run Web & API via Turborepo + AI Service via Python:**

```bash
# Terminal 1: Start Next.js (3000) and Express API (4000) in parallel
pnpm dev

# Terminal 2: Start FastAPI AI Service (8000)
cd apps/ai-service
python -m venv .venv
# Windows: .venv\Scripts\activate  |  macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

**Option B — Run the AI Microservice with Docker Compose:**

```bash
cd apps/ai-service
docker compose up --build
```

Once running:
- **Storefront & Admin:** `http://localhost:3000`
- **Express API Gateway:** `http://localhost:4000/api/v1/health`
- **FastAPI Docs (Swagger):** `http://localhost:8000/docs`

---

## 🧪 Testing, Evaluation & Roadmap

### Automated Tests & Baseline Evaluation

- **AI Service Test Suite (`apps/ai-service/tests/`):** 68 `pytest` unit and integration tests covering `ModelLoader`, DTO converters, `SpatialAnalysisEngine`, placement constraints/compatibility/movement/alternatives, recommendations, and FastAPI routes:
  ```bash
  cd apps/ai-service
  pytest
  ```
- **API Gateway AI Tests (`apps/api/src/modules/ai/*.test.ts`):** 10 TypeScript test cases using `node:test` with mocked Prisma repositories for placement, recommendation, and visual-recommendation proxy flows.
- **Latency Baseline (`evaluation/`):** A 15-image end-to-end evaluation harness measuring gateway-to-AI response times on CPU (`~785 ms` mean for visual recommendations; `~932 ms` mean for placement with product dimensions).

### Engineering Transparency & Planned Enhancements

> **Note on current scope:** The AI vision layer currently uses pretrained `YOLOv8n` (COCO) and `MiDaS_small` sequentially on CPU with lazy first-request loading and heuristic non-metric spatial estimation.

Planned next iterations (documented in [`AI_SYSTEM_ARCHITECTURE_AND_PIPELINE.md`](./AI_SYSTEM_ARCHITECTURE_AND_PIPELINE.md)):
- [ ] **Startup Model Warm-up & Parallel CV Dispatch:** Run YOLOv8 and MiDaS concurrently via `asyncio.gather` / thread pool executors and warm up tensors during FastAPI lifespan startup.
- [ ] **Redis Room-Analysis Session Caching:** Cache extracted room bounding boxes and depth maps by image hash so testing multiple products in the same room bypasses repeated inference.
- [ ] **Metric Scale Calibration & Furniture Fine-Tuning:** Incorporate AR reference scaling or metric depth models and fine-tune detection weights on a dedicated furniture dataset.
- [ ] **Real-Time Order Push & Security Hardening:** Emit Socket.io notifications on order/payment events, add `helmet` + rate limiting, enforce socket conversation membership checks, and add GitHub Actions CI.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for details.

<div align="center">
  <br />
  <sub>Built with TypeScript, Next.js, Express, Prisma, FastAPI, PyTorch, and Google Gemini.</sub>
</div>
