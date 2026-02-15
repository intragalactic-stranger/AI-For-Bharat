# Design Document

## Overview

This design document describes the architecture and implementation of a comprehensive e-commerce platform with advanced AI/ML capabilities. The system integrates traditional e-commerce functionality with cutting-edge AI features to provide dynamic pricing, demand forecasting, personalized promotions, and intelligent shopping assistance.

### System Architecture

The platform follows a modern three-tier architecture:

1. **Frontend Layer**: React SPA with Vite, providing customer and admin interfaces
2. **Backend Layer**: FastAPI REST API with business logic and ML model integration
3. **Data Layer**: PostgreSQL for relational data, ChromaDB for vector embeddings

### Key Technologies

- **Backend**: FastAPI, SQLAlchemy, Alembic, Pydantic, JWT authentication
- **Frontend**: React 19, React Router, Axios, Context API
- **ML Models**: XGBoost (pricing), TFT (demand), Sentence Transformers (embeddings)
- **AI Services**: Google Gemini (content generation), LangGraph (multi-agent orchestration)
- **Databases**: PostgreSQL (primary), ChromaDB (vector search)
- **External APIs**: Amazon/Walmart price comparison

### Design Principles

1. **Separation of Concerns**: Clear boundaries between routers, services, models, and schemas
2. **Dependency Injection**: Database sessions and authentication via FastAPI dependencies
3. **Type Safety**: Pydantic schemas for request/response validation
4. **Security First**: JWT authentication, password hashing, role-based access control
5. **ML Integration**: Lazy-loaded models with fallback mechanisms
6. **AI Orchestration**: Multi-agent system with specialized agents for different tasks
7. **Data Integrity**: Foreign key constraints with appropriate cascade rules
8. **Error Handling**: Graceful degradation when external services fail

## Architecture

### Backend Architecture

```
FastAPI Application
├── app/
│   ├── main.py                 # Application entry point, router registration
│   ├── core/                   # Core configuration and security
│   │   ├── config.py          # Settings and environment variables
│   │   ├── security.py        # JWT authentication, password hashing
│   │   └── logging_config.py  # Structured logging configuration
│   ├── db/                     # Database configuration
│   │   └── database.py        # SQLAlchemy engine and session
│   ├── models/                 # SQLAlchemy ORM models
│   │   └── models.py          # All database models
│   ├── schemas/                # Pydantic schemas for validation
│   │   ├── auth.py            # Authentication schemas
│   │   ├── products.py        # Product schemas
│   │   ├── dynamic_pricing.py # Pricing schemas
│   │   ├── demand_prediction.py # Demand schemas
│   │   ├── promotions.py      # Promotion schemas
│   │   └── agents.py          # Chat agent schemas
│   ├── routers/                # API endpoints
│   │   ├── auth.py            # Authentication endpoints
│   │   ├── products.py        # Product CRUD
│   │   ├── categories.py      # Category CRUD
│   │   ├── carts.py           # Cart operations
│   │   ├── orders.py          # Order management
│   │   ├── dynamic_pricing.py # Pricing predictions
│   │   ├── demand_prediction.py # Demand forecasts
│   │   ├── promotions.py      # Promotion management
│   │   ├── chat.py            # AI assistant
│   │   └── PriceFetch.py      # External price comparison
│   ├── services/               # Business logic layer
│   │   ├── auth.py            # Authentication service
│   │   ├── products.py        # Product service
│   │   ├── dynamic_pricing.py # Pricing service with ML
│   │   ├── demand_prediction.py # Demand service with TFT
│   │   ├── promotions.py      # Promotion service with Gemini
│   │   ├── rag_service.py     # Semantic search service
│   │   └── feature_store.py   # Feature management
│   ├── agents/                 # Multi-agent system
│   │   ├── planner_agent.py   # Query planning
│   │   ├── orchestrator_agent.py # Agent coordination
│   │   ├── chat_agent.py      # General conversation
│   │   ├── product_search_agent.py # Product discovery
│   │   ├── transaction_agent.py # Cart/order operations
│   │   └── review_agent.py    # Review analysis
│   ├── workflows/              # LangGraph workflows
│   │   ├── state.py           # Agent state definition
│   │   └── graph.py           # Workflow graph
│   ├── tools/                  # Agent tools
│   │   ├── product_search_tools.py
│   │   ├── cart_tools.py
│   │   ├── price_tools.py
│   │   └── RagTools.py
│   ├── ml_models/              # Pre-trained ML models
│   │   ├── best_model_xgboost.pkl
│   │   ├── scaler.pkl
│   │   ├── expected_columns.pkl
│   │   └── num_cols_idxs.pkl
│   └── utils/                  # Utility functions
│       └── responses.py       # Response handlers
```


### Frontend Architecture

```
React Application
├── src/
│   ├── main.jsx               # Application entry point
│   ├── App.jsx                # Root component with routing
│   ├── context/               # React Context providers
│   │   ├── AuthContext.jsx   # Authentication state
│   │   └── CartContext.jsx   # Cart state
│   ├── pages/                 # Page components
│   │   ├── Home.jsx          # Homepage with carousel
│   │   ├── Products.jsx      # Product listing
│   │   ├── ProductDetail.jsx # Product details
│   │   ├── Cart.jsx          # Shopping cart
│   │   ├── Orders.jsx        # Order history
│   │   ├── Account.jsx       # User account
│   │   ├── Login.jsx         # Login page
│   │   ├── Signup.jsx        # Registration page
│   │   └── admin/            # Admin pages
│   │       ├── Dashboard.jsx
│   │       ├── Products.jsx
│   │       ├── Categories.jsx
│   │       ├── Users.jsx
│   │       ├── DynamicPricing.jsx
│   │       ├── DemandPrediction.jsx
│   │       └── Promotions.jsx
│   ├── components/            # Reusable components
│   │   ├── Navbar.jsx        # Navigation bar
│   │   ├── ProductCard.jsx   # Product display card
│   │   ├── AIStylistChat.jsx # Chat widget
│   │   └── ChatWidget.jsx    # Chat interface
│   └── services/              # API client
│       └── api.js            # Axios configuration
```

### Database Architecture

The system uses PostgreSQL with the following schema:

**Core Tables:**
- `users`: User accounts with authentication and roles
- `products`: Product catalog with dynamic pricing fields
- `categories`: Product categories
- `carts`: Shopping carts
- `cart_items`: Items in carts
- `orders`: Purchase orders
- `order_items`: Items in orders with snapshot data

**ML/AI Tables:**
- `dynamic_pricing_history`: ML price predictions with audit trail
- `dynamic_promotions`: AI-generated promotional content
- `demand_prediction_history`: TFT demand forecasts
- `product_sales_data`: Historical sales for time-series models

**Relationships:**
- Users → Carts (one-to-many)
- Users → Orders (one-to-many)
- Products → Categories (many-to-one)
- Products → Cart Items (one-to-many, cascade delete)
- Products → Order Items (one-to-many, set null on delete)
- Products → Pricing History (one-to-many, cascade delete)
- Products → Promotions (one-to-many, cascade delete)
- Products → Demand Predictions (one-to-many, cascade delete)

### Multi-Agent System Architecture

The conversational AI system uses LangGraph to orchestrate multiple specialized agents:

```
User Query
    ↓
Planner Agent (analyzes query, creates execution plan)
    ↓
Orchestrator Agent (routes to specialized agents)
    ↓
    ├─→ Chat Agent (general conversation, help)
    ├─→ Product Search Agent (product discovery, RAG search)
    ├─→ Transaction Agent (cart, orders, pricing)
    └─→ Review Agent (review analysis, sentiment)
    ↓
Orchestrator Agent (aggregates results)
    ↓
Final Response to User
```

**Agent Responsibilities:**
- **Planner**: Analyzes user intent, breaks down complex queries into steps
- **Orchestrator**: Routes steps to appropriate agents, manages workflow
- **Chat Agent**: Handles greetings, general questions, help requests
- **Product Search Agent**: Semantic search, product recommendations, filtering
- **Transaction Agent**: Cart operations, order queries, price lookups
- **Review Agent**: Review analysis, sentiment scoring, product ratings

## Components and Interfaces

### Authentication System

**Components:**
- `AuthService`: Handles user registration, login, token generation
- `SecurityModule`: JWT token validation, password hashing, role checking

**Interfaces:**
```python
# Signup Request
class Signup(BaseModel):
    username: str
    email: EmailStr
    password: str
    full_name: str

# Login Response
class TokenResponse(BaseModel):
    access_token: str
    refresh_token: str
    token_type: str = "bearer"

# User Output
class UserOut(BaseModel):
    id: int
    username: str
    email: str
    full_name: str
    role: str
    is_active: bool
    created_at: datetime
```

**Authentication Flow:**
1. User submits credentials (username/email + password)
2. System validates credentials against database
3. System hashes password and compares with stored hash
4. System generates JWT access token (short-lived) and refresh token (long-lived)
5. Client stores tokens and includes access token in Authorization header
6. System validates token on each protected request
7. Client uses refresh token to get new access token when expired


### Product Management System

**Components:**
- `ProductService`: CRUD operations, search, filtering
- `CategoryService`: Category management

**Interfaces:**
```python
# Product Create/Update
class ProductCreate(BaseModel):
    title: str
    description: str
    price: float
    stock: int
    brand: str
    category_id: int
    thumbnail: str
    images: List[str]
    discount_percentage: float = 0.0
    rating: float = 0.0

# Product Output
class ProductOut(BaseModel):
    id: int
    title: str
    description: str
    price: float
    base_price: Optional[float]
    dynamic_price: Optional[float]
    is_dynamic_pricing_active: bool
    discount_percentage: float
    rating: float
    stock: int
    brand: str
    thumbnail: str
    images: List[str]
    category: CategoryOut
    created_at: datetime
```

**Product Lifecycle:**
1. Admin creates product with base information
2. Product stored with base_price = price, dynamic_price = None
3. ML system predicts optimal price → dynamic_price
4. Admin approves → is_dynamic_pricing_active = True
5. Frontend displays dynamic_price when active, else base_price
6. Admin can deactivate → is_dynamic_pricing_active = False

### Shopping Cart System

**Components:**
- `CartService`: Cart operations, item management, total calculation

**Interfaces:**
```python
# Add to Cart
class CartItemCreate(BaseModel):
    product_id: int
    quantity: int

# Cart Output
class CartOut(BaseModel):
    id: int
    user_id: int
    total_amount: float
    cart_items: List[CartItemOut]
    created_at: datetime

# Cart Item Output
class CartItemOut(BaseModel):
    id: int
    product_id: int
    product: ProductOut
    quantity: int
    subtotal: float
```

**Cart Operations:**
1. Add item: Create or update cart_item, calculate subtotal = price × quantity
2. Update quantity: Recalculate subtotal, update cart total
3. Remove item: Delete cart_item, recalculate cart total
4. Clear cart: Delete all cart_items
5. Checkout: Create order from cart, copy items to order_items, clear cart

### Order Management System

**Components:**
- `OrderService`: Order creation, status updates, history retrieval

**Interfaces:**
```python
# Order Output
class OrderOut(BaseModel):
    id: int
    user_id: int
    total_amount: float
    status: OrderStatus  # pending, confirmed, shipped, delivered, cancelled
    order_items: List[OrderItemOut]
    created_at: datetime

# Order Item Output
class OrderItemOut(BaseModel):
    id: int
    product_id: Optional[int]  # Can be null if product deleted
    product_title: str  # Snapshot
    product_price: float  # Snapshot
    discount_percentage: float  # Snapshot
    quantity: int
    subtotal: float
```

**Order Flow:**
1. Customer clicks checkout
2. System creates order with status "confirmed"
3. System copies cart_items to order_items with product snapshots
4. System clears cart
5. Admin can update order status through lifecycle
6. Customer views order history with status tracking

### Dynamic Pricing System

**Components:**
- `DynamicPricingService`: ML prediction, approval workflow, history management
- `XGBoostModel`: Pre-trained pricing model with preprocessing artifacts

**Interfaces:**
```python
# Prediction Request
class DynamicPricingPredictRequest(BaseModel):
    product_id: int
    category: CategoryEnum
    brand_tier: BrandTierEnum
    msrp: float
    cogs: float
    min_margin_req: float
    inventory_qty: int
    weeks_of_cover: float
    sell_through_rate: float
    stock_age_days: int
    daily_sales_velocity: float
    conversion_rate: float
    cart_abandon_rate: float
    competitor_price: float
    competitor_price_diff_pct: float
    competitor_stock_status: int
    market_saturation: float
    season: SeasonEnum
    holiday_event: int
    marketing_spend_boost: int

# Prediction Response
class DynamicPricingPredictResponse(BaseModel):
    success: bool
    history_id: int
    product_id: int
    product_title: str
    original_price: float
    predicted_price: float
    discount_percentage: float
    savings_amount: float
    pricing_analysis: dict
    status: str
    message: str
```

**Pricing Workflow:**
1. Admin inputs product features (inventory, sales velocity, competitor price, etc.)
2. System loads XGBoost model, scaler, and preprocessing artifacts
3. System one-hot encodes categorical features (category, brand_tier, season)
4. System scales numeric features using pre-trained scaler
5. System runs ML prediction
6. System validates predicted price (above COGS + margin, below 2x original)
7. System stores prediction in history with status "pending"
8. Admin reviews prediction and approves/rejects
9. If approved: Update product.dynamic_price, set is_dynamic_pricing_active = True
10. System automatically creates promotion banner via Gemini


### Demand Prediction System

**Components:**
- `DemandPredictionService`: TFT forecasting, auto-trigger pricing, bulk predictions
- `TFTModel`: Temporal Fusion Transformer for time-series forecasting

**Interfaces:**
```python
# Demand Prediction Request
class DemandPredictionRequest(BaseModel):
    product_id: int
    holiday: HolidayEnum
    weather: WeatherEnum

# Demand Prediction Response
class DemandPredictionResponse(BaseModel):
    success: bool
    history_id: int
    prediction: dict
    dynamic_pricing_triggered: bool
    dynamic_pricing: Optional[dict]
    promotion_created: bool
    promotion_id: Optional[int]
    message: str
```

**Demand Forecasting Workflow:**
1. Admin selects product, holiday, and weather inputs
2. System loads TFT model (or uses mock predictions if unavailable)
3. System generates base forecast using historical sales data
4. System applies holiday and weather multipliers
5. System calculates adjusted forecast
6. System classifies demand level: low (<50), medium (50-150), high (150-300), very_high (>300)
7. System stores prediction in history
8. **Auto-Trigger Logic:**
   - If demand = high/very_high: Increase price 8-15%, create promotion
   - If demand = low/very_low: Decrease price 8-15%, create promotion
9. System auto-approves triggered pricing (status = "approved")
10. System activates dynamic price immediately
11. System creates promotion banner automatically

**Bulk Prediction:**
- Admin can predict demand for multiple products at once
- System processes each product sequentially
- System auto-triggers pricing for all high/low demand products
- System creates promotions for all triggered pricing
- Returns summary with counts and results

### Promotion Generation System

**Components:**
- `PromotionsService`: Promotion lifecycle, content generation, image generation
- `GeminiPromoGenerator`: AI content and image generation with fallbacks

**Interfaces:**
```python
# Promotion Output
class PromotionDetailResponse(BaseModel):
    success: bool
    data: DynamicPromotion

class DynamicPromotion(BaseModel):
    id: int
    product_id: int
    product_title: str
    product_thumbnail: str
    product_brand: str
    category_name: str
    original_price: float
    dynamic_price: float
    discount_percentage: float
    savings_amount: float
    headline: str
    tagline: str
    promotion_text: str
    promotion_image_url: Optional[str]
    text_prompt_used: Optional[str]
    image_prompt_used: Optional[str]
    status: str  # draft, live, expired
    is_active: bool
    created_at: datetime
    expires_at: Optional[datetime]
```

**Promotion Workflow:**
1. Dynamic pricing approved → System creates promotion with status "draft"
2. System calls Gemini API with product and pricing details
3. Gemini generates headline (max 50 chars), tagline (max 100 chars), promotional_text (max 200 chars)
4. If Gemini unavailable: Use template-based fallback content
5. System stores promotion with generated content
6. Admin reviews and optionally edits content
7. Admin can regenerate content with custom prompts
8. Admin can generate promotional image:
   - Try Gemini 2.5 Flash Image API
   - Fallback to Pollinations.ai (free)
   - Fallback to product thumbnail
9. Admin approves → status = "live", is_active = true
10. System expires any existing live promotions for same product
11. Promotion appears in homepage carousel
12. System auto-expires when expires_at < current_time

**Personalized Carousel:**
- Authenticated users: Filter by purchase history and cart categories
- Anonymous users: Show all live promotions
- Order by discount_percentage descending
- Limit to requested count (default 5)

### Multi-Agent Chat System

**Components:**
- `PlannerAgent`: Query analysis and plan generation
- `OrchestratorAgent`: Agent routing and workflow coordination
- `ChatAgent`: General conversation and help
- `ProductSearchAgent`: Product discovery with RAG
- `TransactionAgent`: Cart and order operations
- `ReviewAgent`: Review analysis and sentiment

**Interfaces:**
```python
# Chat Request
class ChatRequest(BaseModel):
    query: str
    currently_fetched_items: Optional[List[int]] = []

# Chat Response
class ChatResponse(BaseModel):
    answer: str
    sql_query: Optional[str]
    data: List[dict]
    agent_used: str
    greeting: str
    currently_fetched_items: List[int]

# Agent State
class AgentState(TypedDict):
    user_query: str
    user_id: int
    db_session: Session
    route: Optional[str]
    response: Optional[str]
    data: Optional[List[dict]]
    sql_query: Optional[str]
    agent_used: Optional[str]
    greeting: str
    currently_fetched_items: List[int]
```

**Chat Workflow:**
1. User sends query via chat widget
2. System authenticates user via JWT token
3. System generates personalized greeting using user's name
4. **Planner Agent:**
   - Analyzes query intent
   - Creates execution plan with steps
   - Determines required agents
5. **Orchestrator Agent:**
   - Routes each step to appropriate agent
   - Manages workflow state
   - Aggregates results
6. **Specialized Agents:**
   - Chat: Handles greetings, help, general questions
   - Product Search: Uses RAG for semantic search, filters products
   - Transaction: Manages cart, checks orders, looks up prices
   - Review: Analyzes reviews, calculates sentiment
7. Orchestrator returns final response with data
8. Frontend displays answer and product cards

**Agent Routing Logic:**
```python
def get_next_route(state: AgentState) -> str:
    if all_steps_complete(state):
        return "END"
    
    current_step = get_current_step(state)
    
    if is_conversation_query(current_step):
        return "chat_agent"
    elif is_product_query(current_step):
        return "product_search_agent"
    elif is_transaction_query(current_step):
        return "transaction_agent"
    elif is_review_query(current_step):
        return "review_agent"
    else:
        return "chat_agent"  # Default fallback
```


### RAG-Based Semantic Search

**Components:**
- `RAGService`: Embedding generation, vector storage, similarity search
- `ChromaDB`: Vector database for embeddings
- `SentenceTransformers`: Embedding model

**Interfaces:**
```python
# Search Request
class SemanticSearchRequest(BaseModel):
    query: str
    limit: int = 10

# Search Response
class SemanticSearchResponse(BaseModel):
    products: List[ProductOut]
    scores: List[float]
```

**RAG Workflow:**
1. **Ingestion Phase:**
   - Load products from PostgreSQL
   - Generate embeddings using Sentence Transformers
   - Combine title, description, brand, category into text
   - Store embeddings in ChromaDB with product IDs
2. **Search Phase:**
   - User submits natural language query
   - Generate query embedding
   - Perform similarity search in ChromaDB
   - Retrieve top K similar product IDs with scores
   - Fetch full product details from PostgreSQL
   - Return enriched results with similarity scores

**Embedding Strategy:**
- Model: `all-MiniLM-L6-v2` (384 dimensions, fast, good quality)
- Text format: `{title} {brand} {category} {description}`
- Normalization: L2 normalization for cosine similarity
- Update strategy: Re-embed when product updated

### External Price Comparison

**Components:**
- `PriceComparisonService`: External API integration
- `AmazonAPI`: Amazon price lookup
- `WalmartAPI`: Walmart price lookup

**Interfaces:**
```python
# Price Comparison Request
class PriceComparisonRequest(BaseModel):
    product_title: str
    product_brand: str

# Price Comparison Response
class PriceComparisonResponse(BaseModel):
    platform: str
    price: Optional[float]
    availability: bool
    url: Optional[str]
    error: Optional[str]
```

**Comparison Workflow:**
1. User requests price comparison for product
2. System queries Amazon API with product title + brand
3. System queries Walmart API with product title + brand
4. System aggregates results
5. If API fails: Return error message, don't block request
6. Return comparison data with platform, price, availability

## Data Models

### User Model

```python
class User(Base):
    __tablename__ = "users"
    
    id: int (PK, auto-increment)
    username: str (unique, not null)
    email: str (unique, not null)
    password: str (hashed, not null)
    full_name: str (not null)
    is_active: bool (default True)
    role: Enum["admin", "user"] (default "user")
    created_at: datetime (default now)
    
    # Relationships
    carts: List[Cart]
    orders: List[Order]
```

### Product Model

```python
class Product(Base):
    __tablename__ = "products"
    
    id: int (PK, auto-increment)
    title: str (not null)
    description: str (not null)
    price: int (not null)  # Current effective price
    base_price: float (nullable)  # Original MSRP
    dynamic_price: float (nullable)  # ML predicted price
    is_dynamic_pricing_active: bool (default False)
    discount_percentage: float (not null)
    rating: float (not null)
    stock: int (not null)
    brand: str (not null)
    thumbnail: str (not null)
    images: List[str] (not null)
    is_published: bool (default True)
    category_id: int (FK → categories.id, cascade delete)
    created_at: datetime (default now)
    
    # Relationships
    category: Category
    cart_items: List[CartItem] (cascade delete)
    order_items: List[OrderItem] (set null on delete)
    dynamic_pricing_history: List[DynamicPricingHistory] (cascade delete)
    promotions: List[DynamicPromotion] (cascade delete)
    demand_predictions: List[DemandPredictionHistory] (cascade delete)
```

### Category Model

```python
class Category(Base):
    __tablename__ = "categories"
    
    id: int (PK, auto-increment)
    name: str (unique, not null)
    
    # Relationships
    products: List[Product]
```

### Cart and CartItem Models

```python
class Cart(Base):
    __tablename__ = "carts"
    
    id: int (PK, auto-increment)
    user_id: int (FK → users.id, cascade delete)
    total_amount: float (not null)
    created_at: datetime (default now)
    
    # Relationships
    user: User
    cart_items: List[CartItem]

class CartItem(Base):
    __tablename__ = "cart_items"
    
    id: int (PK, auto-increment)
    cart_id: int (FK → carts.id, cascade delete)
    product_id: int (FK → products.id, cascade delete)
    quantity: int (not null)
    subtotal: float (not null)
    
    # Relationships
    cart: Cart
    product: Product
```

### Order and OrderItem Models

```python
class Order(Base):
    __tablename__ = "orders"
    
    id: int (PK, auto-increment)
    user_id: int (FK → users.id, cascade delete)
    total_amount: float (not null)
    status: Enum["pending", "confirmed", "shipped", "delivered", "cancelled"] (default "confirmed")
    created_at: datetime (default now)
    
    # Relationships
    user: User
    order_items: List[OrderItem]

class OrderItem(Base):
    __tablename__ = "order_items"
    
    id: int (PK, auto-increment)
    order_id: int (FK → orders.id, cascade delete)
    product_id: int (FK → products.id, set null on delete, nullable)
    product_title: str (not null, snapshot)
    product_price: float (not null, snapshot)
    discount_percentage: float (default 0, snapshot)
    discount_amount: float (default 0, snapshot)
    quantity: int (not null)
    subtotal: float (not null)
    
    # Relationships
    order: Order
    product: Product (nullable)
```


### Dynamic Pricing History Model

```python
class DynamicPricingHistory(Base):
    __tablename__ = "dynamic_pricing_history"
    
    id: int (PK, auto-increment)
    product_id: int (FK → products.id, cascade delete)
    admin_id: int (FK → users.id, set null on delete, nullable)
    
    # Prediction results
    predicted_price: float (not null)
    original_price: float (not null)
    discount_from_original: float (not null)  # Percentage
    
    # Status workflow
    status: Enum["pending", "approved", "rejected"] (default "pending")
    
    # ML input features (stored for audit/retraining)
    category: str (not null)
    brand_tier: str (not null)
    msrp: float (not null)
    cogs: float (not null)
    min_margin_req: float (not null)
    inventory_qty: int (not null)
    weeks_of_cover: float (not null)
    sell_through_rate: float (not null)
    stock_age_days: int (not null)
    daily_sales_velocity: float (not null)
    conversion_rate: float (not null)
    cart_abandon_rate: float (not null)
    competitor_price: float (not null)
    competitor_price_diff_pct: float (not null)
    competitor_stock_status: int (not null)
    market_saturation: float (not null)
    season: str (not null)
    holiday_event: int (not null)
    marketing_spend_boost: int (not null)
    
    # Timestamps
    created_at: datetime (default now)
    decided_at: datetime (nullable)
    
    # Relationships
    product: Product
    admin: User
```

### Dynamic Promotion Model

```python
class DynamicPromotion(Base):
    __tablename__ = "dynamic_promotions"
    
    id: int (PK, auto-increment)
    dynamic_pricing_history_id: int (FK → dynamic_pricing_history.id, cascade delete)
    
    # Product snapshot (denormalized for quick access)
    product_id: int (FK → products.id, cascade delete)
    product_title: str (not null)
    product_description: str (not null)
    product_thumbnail: str (not null)
    product_brand: str (not null)
    category_name: str (not null)
    
    # Pricing snapshot
    original_price: float (not null)
    dynamic_price: float (not null)
    discount_percentage: float (not null)
    savings_amount: float (not null)
    
    # AI-generated content
    promotion_image_url: str (nullable)
    promotion_text: str (nullable)
    headline: str (nullable)
    tagline: str (nullable)
    
    # Prompts used (for regeneration/audit)
    text_prompt_used: str (nullable)
    image_prompt_used: str (nullable)
    
    # Status and lifecycle
    status: str (default "draft")  # draft, live, expired
    is_active: bool (default False)
    created_at: datetime (default now)
    expires_at: datetime (nullable)
    
    # Relationships
    product: Product
    pricing_history: DynamicPricingHistory
```

### Demand Prediction History Model

```python
class DemandPredictionHistory(Base):
    __tablename__ = "demand_prediction_history"
    
    id: int (PK, auto-increment)
    product_id: int (FK → products.id, cascade delete)
    admin_id: int (FK → users.id, set null on delete, nullable)
    
    # Prediction inputs
    holiday_input: str (default "No Holiday")
    weather_input: str (default "Overcast")
    
    # Prediction results
    base_forecast: float (not null)
    trend_score: float (nullable)
    sentiment_score: float (nullable)
    multiplier: float (default 1.0, nullable)
    adjusted_forecast: float (not null)
    
    # Demand classification
    demand_level: str (not null)  # low, medium, high, very_high
    demand_change_pct: float (nullable)
    
    # Status
    status: str (default "pending")  # pending, acknowledged
    
    # Timestamps
    created_at: datetime (default now)
    acknowledged_at: datetime (nullable)
    
    # Relationships
    product: Product
    admin: User
```

### Product Sales Data Model

```python
class ProductSalesData(Base):
    __tablename__ = "product_sales_data"
    
    id: int (PK, auto-increment)
    product_id: str (not null)  # String to match TFT format
    time_idx: int (not null)  # Time index for sequence
    year: int (not null)
    month: int (not null)
    week: int (not null)
    Holiday: str (default "No Holiday")
    weather: str (default "Overcast")
    total_sales: float (not null)
    created_at: datetime (default now)
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Authentication and Authorization Properties

**Property 1: Password Hashing Invariant**
*For any* user account created or updated, the stored password field should never equal the plaintext password provided by the user.
**Validates: Requirements 1.1, 20.2**

**Property 2: Token Generation Consistency**
*For any* valid user credentials, authentication should produce both an access token and a refresh token.
**Validates: Requirements 1.2**

**Property 3: Token Refresh Round Trip**
*For any* valid refresh token, requesting a new access token should produce a valid access token that can authenticate the same user.
**Validates: Requirements 1.3**

**Property 4: Role Assignment Invariant**
*For any* user account, the role field should be exactly one of "user" or "admin".
**Validates: Requirements 1.4**

**Property 5: Admin Access Control**
*For any* admin-only endpoint and any user with role "admin", the request should be granted access (not return 403).
**Validates: Requirements 1.6**

**Property 6: User Access Denial**
*For any* admin-only endpoint and any user with role "user", the request should be denied with 403 Forbidden.
**Validates: Requirements 1.7**

### Product Management Properties

**Property 7: Product Creation Persistence**
*For any* valid product data, creating a product should result in a product retrievable by ID with matching field values.
**Validates: Requirements 2.1**

**Property 8: Product Cascade Deletion**
*For any* product with related cart items, pricing history, promotions, and demand predictions, deleting the product should also delete all related records.
**Validates: Requirements 2.5**

**Property 9: Dynamic Price Display**
*For any* product with is_dynamic_pricing_active = true, the displayed price should equal dynamic_price, not base_price.
**Validates: Requirements 2.7**

### Cart Calculation Properties

**Property 10: Cart Item Subtotal Calculation**
*For any* cart item, the subtotal should equal product_price × quantity.
**Validates: Requirements 4.6**

**Property 11: Cart Total Calculation**
*For any* cart, the total_amount should equal the sum of all cart_item subtotals.
**Validates: Requirements 4.7**

**Property 12: Cart Update Recalculation**
*For any* cart item quantity update, both the cart_item subtotal and cart total_amount should be recalculated correctly.
**Validates: Requirements 4.3**

### Order Management Properties

**Property 13: Order Snapshot Preservation**
*For any* order created from a cart, the order_items should contain product snapshot data (title, price, discount) matching the product state at order creation time.
**Validates: Requirements 5.2**

**Property 14: Product Deletion Preservation**
*For any* order_item, if the referenced product is deleted, the product_id should be set to NULL but product snapshot data (title, price) should remain unchanged.
**Validates: Requirements 5.7**

### Dynamic Pricing Properties

**Property 15: Price Bounds Validation**
*For any* ML price prediction, the predicted_price should be greater than (cogs × 1.05) and less than (original_price × 2).
**Validates: Requirements 6.2**

**Property 16: Pricing Approval Atomicity**
*For any* approved pricing prediction, the product should have dynamic_price = predicted_price, is_dynamic_pricing_active = true, and history status = "approved" all updated atomically.
**Validates: Requirements 6.4**

**Property 17: Pricing Rejection Invariant**
*For any* rejected pricing prediction, the product's price fields (price, dynamic_price, is_dynamic_pricing_active) should remain unchanged from before the rejection.
**Validates: Requirements 6.5**

**Property 18: Promotion Auto-Creation**
*For any* approved dynamic pricing prediction, a promotion record should be automatically created with status "draft".
**Validates: Requirements 6.7**

### Demand Prediction Properties

**Property 19: Demand Classification Correctness**
*For any* demand forecast value, the demand_level should be "low" if forecast < 50, "medium" if 50 ≤ forecast < 150, "high" if 150 ≤ forecast < 300, and "very_high" if forecast ≥ 300.
**Validates: Requirements 7.2**

**Property 20: High Demand Auto-Trigger**
*For any* demand prediction with demand_level "high" or "very_high", a dynamic pricing record should be automatically created with predicted_price increased by 8-15% and status "approved".
**Validates: Requirements 7.4, 7.6**

**Property 21: Low Demand Auto-Trigger**
*For any* demand prediction with demand_level "low" or "very_low", a dynamic pricing record should be automatically created with predicted_price decreased by 8-15% and status "approved".
**Validates: Requirements 7.5, 7.6**

**Property 22: Auto-Trigger Promotion Creation**
*For any* auto-triggered dynamic pricing from demand prediction, a promotion banner should be automatically created.
**Validates: Requirements 7.7**

### Promotion Management Properties

**Property 23: Promotion Initial State**
*For any* promotion created from approved dynamic pricing, the initial status should be "draft" and is_active should be false.
**Validates: Requirements 8.1**

**Property 24: Promotion Approval State Transition**
*For any* draft promotion that is approved, the status should change to "live" and is_active should change to true.
**Validates: Requirements 8.5**

**Property 25: Single Live Promotion Invariant**
*For any* product, at most one promotion should have status "live" and is_active = true at any given time.
**Validates: Requirements 8.6**

**Property 26: Promotion Expiration**
*For any* promotion with expires_at < current_time, the status should be "expired" and is_active should be false.
**Validates: Requirements 8.10**

### Carousel Personalization Properties

**Property 27: Live Promotion Filtering**
*For any* carousel request, all returned promotions should have status "live" and is_active = true.
**Validates: Requirements 9.3**

**Property 28: Carousel Sort Order**
*For any* carousel response, promotions should be ordered by discount_percentage in descending order.
**Validates: Requirements 9.4**

**Property 29: Carousel Limit Enforcement**
*For any* carousel request with limit N, the response should contain at most N promotions.
**Validates: Requirements 9.5**

### Multi-Agent Chat Properties

**Property 30: Chat Authentication**
*For any* chat request, the system should validate the JWT token and extract user_id before processing the query.
**Validates: Requirements 10.1**

**Property 31: Personalized Greeting Generation**
*For any* authenticated chat request, the response should include a greeting containing the user's name from the database.
**Validates: Requirements 10.9**

**Property 32: Workflow Completion**
*For any* chat query, when all plan steps are complete, the orchestrator should return a final response with answer and data fields populated.
**Validates: Requirements 10.8**

### RAG Search Properties

**Property 33: Embedding Generation**
*For any* product ingested into the RAG system, an embedding vector should be generated and stored in ChromaDB.
**Validates: Requirements 11.1, 11.2**

**Property 34: Semantic Search Execution**
*For any* natural language search query, the system should generate a query embedding and perform similarity search in ChromaDB.
**Validates: Requirements 11.3, 11.4**

**Property 35: Search Result Enrichment**
*For any* similarity search results from ChromaDB, the system should fetch and return full product details from PostgreSQL.
**Validates: Requirements 11.5**

### API Security Properties

**Property 36: Invalid Token Rejection**
*For any* protected endpoint request with invalid or missing JWT token, the system should return 401 Unauthorized.
**Validates: Requirements 20.4**

**Property 37: Insufficient Permission Rejection**
*For any* admin-only endpoint request from a non-admin user, the system should return 403 Forbidden.
**Validates: Requirements 20.5**

**Property 38: Resource Not Found Response**
*For any* request for a non-existent resource by ID, the system should return 404 Not Found.
**Validates: Requirements 20.6**

**Property 39: Validation Error Response**
*For any* request with invalid payload data, the system should return 422 Unprocessable Entity with validation error details.
**Validates: Requirements 20.7**


## Error Handling

### Error Response Format

All API errors follow a consistent format:

```python
class ErrorResponse(BaseModel):
    success: bool = False
    message: str
    error_code: Optional[str]
    details: Optional[dict]
```

### Error Categories

**Authentication Errors (401):**
- Invalid JWT token
- Expired access token
- Missing Authorization header
- Malformed token

**Authorization Errors (403):**
- Insufficient permissions (non-admin accessing admin endpoints)
- Account disabled (is_active = false)

**Resource Errors (404):**
- Product not found
- Category not found
- User not found
- Order not found
- Cart not found

**Validation Errors (422):**
- Invalid email format
- Missing required fields
- Invalid enum values
- Negative quantities
- Invalid price ranges

**Business Logic Errors (400):**
- Cannot approve already-approved prediction
- Cannot delete product with active orders
- Insufficient stock for cart item
- Invalid status transition

**External Service Errors (503):**
- Gemini API unavailable → Use fallback content
- External price API timeout → Return partial results
- ChromaDB connection failed → Fall back to SQL search

### Error Handling Strategies

**Graceful Degradation:**
- ML model unavailable → Use mock predictions with warning
- Gemini API quota exceeded → Use template-based content
- Image generation failed → Use product thumbnail
- External price API failed → Return error message, don't block request

**Retry Logic:**
- Database connection errors: Retry 3 times with exponential backoff
- External API timeouts: Single retry with 5s timeout
- ChromaDB queries: Retry once, then fall back to SQL

**Logging:**
- All errors logged with context (user_id, request_id, timestamp)
- ML model errors logged separately for monitoring
- External API failures tracked for SLA monitoring

**User-Friendly Messages:**
- Technical errors translated to user-friendly messages
- Validation errors include field-specific guidance
- ML prediction errors explain fallback behavior

## Testing Strategy

### Dual Testing Approach

The system requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests:**
- Specific examples and edge cases
- Integration points between components
- Error conditions and exception handling
- Mock external dependencies (Gemini, external APIs)

**Property-Based Tests:**
- Universal properties across all inputs
- Comprehensive input coverage through randomization
- Invariant validation (calculations, state transitions)
- Minimum 100 iterations per property test

### Property-Based Testing Configuration

**Library Selection:**
- Python: Use `hypothesis` for property-based testing
- JavaScript/TypeScript: Use `fast-check` for frontend tests

**Test Configuration:**
```python
from hypothesis import given, strategies as st, settings

@settings(max_examples=100)
@given(
    username=st.text(min_size=3, max_size=50),
    email=st.emails(),
    password=st.text(min_size=8, max_size=100)
)
def test_user_creation_property(username, email, password):
    """
    Feature: ecommerce-platform-complete, Property 1: Password Hashing Invariant
    For any user account created, the stored password should never equal plaintext.
    """
    user = create_user(username, email, password)
    assert user.password != password
    assert verify_password(password, user.password)
```

**Test Tagging:**
Each property test must include a comment referencing the design property:
```python
# Feature: ecommerce-platform-complete, Property 10: Cart Item Subtotal Calculation
```

### Test Coverage by Component

**Authentication (Properties 1-6):**
- Unit: Login flow, token expiration, password reset
- Property: Password hashing, token generation, role-based access

**Product Management (Properties 7-9):**
- Unit: CRUD operations, image upload, category assignment
- Property: Creation persistence, cascade deletion, price display

**Cart Operations (Properties 10-12):**
- Unit: Add/remove items, clear cart, checkout flow
- Property: Subtotal calculation, total calculation, recalculation

**Order Management (Properties 13-14):**
- Unit: Order creation, status updates, order history
- Property: Snapshot preservation, deletion handling

**Dynamic Pricing (Properties 15-18):**
- Unit: ML model loading, feature preprocessing, approval workflow
- Property: Price bounds, approval atomicity, rejection invariant, promotion creation

**Demand Prediction (Properties 19-22):**
- Unit: TFT model loading, classification logic, bulk predictions
- Property: Classification correctness, auto-trigger logic, promotion creation

**Promotions (Properties 23-26):**
- Unit: Gemini integration, image generation, content regeneration
- Property: Initial state, approval transition, single live promotion, expiration

**Carousel (Properties 27-29):**
- Unit: Personalization logic, category filtering
- Property: Live filtering, sort order, limit enforcement

**Multi-Agent Chat (Properties 30-32):**
- Unit: Agent routing, plan generation, response formatting
- Property: Authentication, greeting generation, workflow completion

**RAG Search (Properties 33-35):**
- Unit: Embedding generation, ChromaDB integration, result ranking
- Property: Embedding storage, search execution, result enrichment

**API Security (Properties 36-39):**
- Unit: Token validation, permission checks, error formatting
- Property: Invalid token rejection, permission denial, error responses

### Integration Testing

**End-to-End Flows:**
1. User registration → Login → Browse products → Add to cart → Checkout → View order
2. Admin login → Create product → Predict price → Approve → Generate promotion → Approve promotion
3. Admin login → Predict demand → Auto-trigger pricing → Verify promotion created
4. User login → Chat with assistant → Search products → Add to cart via chat

**Database Integration:**
- Test cascade deletions with real database
- Test transaction rollbacks on errors
- Test concurrent access scenarios

**External Service Integration:**
- Mock Gemini API responses
- Mock external price APIs
- Test fallback mechanisms when services unavailable

### Performance Testing

**Load Testing:**
- 100 concurrent users browsing products
- 50 concurrent ML predictions
- 20 concurrent chat sessions

**Response Time Targets:**
- Product listing: < 200ms
- Product detail: < 100ms
- Cart operations: < 150ms
- ML prediction: < 2s
- Demand forecast: < 3s
- Chat response: < 1s
- Semantic search: < 500ms

**Database Query Optimization:**
- Index on products.category_id
- Index on products.is_dynamic_pricing_active
- Index on dynamic_promotions.status and is_active
- Index on orders.user_id and status
- Composite index on (product_id, created_at) for history tables

### Security Testing

**Authentication Testing:**
- Test token expiration handling
- Test refresh token rotation
- Test password strength requirements
- Test brute force protection

**Authorization Testing:**
- Test role-based access control
- Test horizontal privilege escalation (user accessing other user's data)
- Test vertical privilege escalation (user accessing admin endpoints)

**Input Validation Testing:**
- Test SQL injection prevention
- Test XSS prevention in product descriptions
- Test file upload validation
- Test API rate limiting

### Monitoring and Observability

**Metrics to Track:**
- API response times (p50, p95, p99)
- ML model prediction latency
- Gemini API success rate and quota usage
- Database query performance
- Error rates by endpoint
- User authentication success rate
- Cart abandonment rate
- Order completion rate

**Logging Strategy:**
- Structured logging with JSON format
- Request ID tracking across services
- User ID tracking for audit trail
- ML prediction logging for model retraining
- Error logging with stack traces

**Alerting:**
- API error rate > 5%
- ML prediction latency > 5s
- Gemini API quota exhausted
- Database connection pool exhausted
- Disk space < 10%

