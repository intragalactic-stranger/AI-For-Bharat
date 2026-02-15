# Requirements Document

## Introduction

This document specifies the requirements for a comprehensive e-commerce platform with advanced AI/ML capabilities. The system integrates traditional e-commerce functionality (product catalog, shopping cart, orders, user management) with cutting-edge AI features including dynamic pricing optimization, demand forecasting, AI-generated promotional content, conversational shopping assistants, and semantic product search.

The platform consists of a FastAPI backend with PostgreSQL database, React frontend with Vite, and multiple ML models (XGBoost for pricing, TFT for demand prediction, Sentence Transformers for embeddings). It leverages Google Gemini for content generation and LangGraph for multi-agent orchestration.

## Glossary

- **System**: The complete e-commerce platform including backend API, frontend application, and ML models
- **Backend**: FastAPI REST API server with database and ML model integration
- **Frontend**: React single-page application with Vite build system
- **User**: A registered customer or administrator with authentication credentials
- **Customer**: A user with standard permissions for shopping and orders
- **Administrator**: A user with elevated permissions for system management
- **Product**: An item available for purchase in the catalog
- **Cart**: A temporary collection of products selected by a customer
- **Order**: A confirmed purchase transaction with payment details
- **Dynamic_Pricing_Engine**: ML-powered system using XGBoost to optimize product prices
- **Demand_Predictor**: TFT-based forecasting system for product demand
- **Promotion_Generator**: AI system using Google Gemini to create marketing content
- **Shopping_Assistant**: Multi-agent conversational AI system built with LangGraph
- **RAG_Search**: Retrieval-Augmented Generation search using ChromaDB and embeddings
- **Price_Comparator**: External price lookup system for Amazon and Walmart
- **JWT_Token**: JSON Web Token for secure authentication
- **Dynamic_Price**: ML-predicted optimal price for a product
- **Base_Price**: Original MSRP price before dynamic pricing
- **Demand_Level**: Classification of predicted demand (low, medium, high, very_high)
- **Promotion_Banner**: AI-generated marketing content with images and text
- **Agent**: Specialized AI component in the multi-agent system
- **Orchestrator**: Coordinator agent that routes queries to specialized agents
- **ChromaDB**: Vector database for semantic product search
- **Embedding**: Vector representation of product data for similarity search

## Requirements

### Requirement 1: User Authentication and Authorization

**User Story:** As a user, I want to securely register, login, and manage my account, so that I can access personalized features and protect my data.

#### Acceptance Criteria

1. WHEN a new user provides username, email, password, and full name, THE System SHALL create a user account with hashed password
2. WHEN a user provides valid credentials, THE System SHALL generate JWT access and refresh tokens
3. WHEN a user provides a valid refresh token, THE System SHALL generate a new access token
4. THE System SHALL assign role "user" or "admin" to each account
5. WHEN an authenticated user accesses protected endpoints, THE System SHALL validate JWT token and extract user identity
6. WHEN a user with role "admin" accesses admin-only endpoints, THE System SHALL grant access
7. WHEN a user with role "user" attempts to access admin-only endpoints, THE System SHALL deny access with 403 error

### Requirement 2: Product Catalog Management

**User Story:** As an administrator, I want to manage the product catalog with CRUD operations, so that I can maintain accurate inventory and product information.

#### Acceptance Criteria

1. WHEN an administrator creates a product with title, description, price, stock, brand, category, images, and discount, THE System SHALL store the product in the database
2. WHEN a user requests products with pagination and search parameters, THE System SHALL return filtered and paginated product list
3. WHEN a user requests a product by ID, THE System SHALL return complete product details including category and pricing information
4. WHEN an administrator updates a product by ID, THE System SHALL modify the product fields and return updated data
5. WHEN an administrator deletes a product by ID, THE System SHALL remove the product and cascade delete related cart items, order items, pricing history, promotions, and demand predictions
6. THE System SHALL support product fields: base_price, dynamic_price, is_dynamic_pricing_active, discount_percentage
7. WHEN dynamic pricing is active for a product, THE System SHALL display dynamic_price instead of base_price

### Requirement 3: Category Management

**User Story:** As an administrator, I want to organize products into categories, so that customers can browse products by type.

#### Acceptance Criteria

1. WHEN an administrator creates a category with a unique name, THE System SHALL store the category
2. WHEN a user requests all categories, THE System SHALL return the complete category list
3. WHEN a user requests a category by ID, THE System SHALL return category details with associated products
4. WHEN an administrator updates a category name, THE System SHALL modify the category
5. WHEN an administrator deletes a category, THE System SHALL remove the category and cascade delete associated products

### Requirement 4: Shopping Cart Operations

**User Story:** As a customer, I want to add products to my cart and manage quantities, so that I can prepare my purchase before checkout.

#### Acceptance Criteria

1. WHEN a customer adds a product to their cart, THE System SHALL create or update cart item with quantity and calculate subtotal
2. WHEN a customer views their cart, THE System SHALL return all cart items with product details and total amount
3. WHEN a customer updates cart item quantity, THE System SHALL recalculate subtotal and cart total
4. WHEN a customer removes a cart item, THE System SHALL delete the item and update cart total
5. WHEN a customer clears their cart, THE System SHALL delete all cart items
6. THE System SHALL calculate cart_item subtotal as product_price × quantity
7. THE System SHALL calculate cart total_amount as sum of all cart_item subtotals

### Requirement 5: Order Management

**User Story:** As a customer, I want to place orders and track their status, so that I can complete purchases and monitor delivery.

#### Acceptance Criteria

1. WHEN a customer checks out their cart, THE System SHALL create an order with status "confirmed" and order items from cart items
2. WHEN an order is created, THE System SHALL store product snapshot data (title, price, discount) in order items
3. WHEN a customer views their order history, THE System SHALL return all orders with items and status
4. WHEN a customer views an order by ID, THE System SHALL return complete order details with items
5. WHEN an administrator updates order status, THE System SHALL change status to pending, confirmed, shipped, delivered, or cancelled
6. THE System SHALL support order statuses: pending, confirmed, shipped, delivered, cancelled
7. WHEN a product is deleted, THE System SHALL set order_item product_id to NULL but preserve product snapshot data

### Requirement 6: Dynamic Pricing with ML

**User Story:** As an administrator, I want to use ML to predict optimal product prices, so that I can maximize revenue while remaining competitive.

#### Acceptance Criteria

1. WHEN an administrator requests price prediction with product features (category, brand_tier, msrp, cogs, inventory, sales velocity, competitor price, season, holiday), THE System SHALL use XGBoost model to predict optimal price
2. WHEN the ML model predicts a price, THE System SHALL validate the price is above COGS with minimum margin and below 2x original price
3. WHEN a price prediction is generated, THE System SHALL store prediction in history with status "pending" and all input features
4. WHEN an administrator approves a pending prediction, THE System SHALL update product with dynamic_price, set is_dynamic_pricing_active to true, and change history status to "approved"
5. WHEN an administrator rejects a pending prediction, THE System SHALL change history status to "rejected" without modifying product price
6. WHEN an administrator deactivates dynamic pricing for a product, THE System SHALL set is_dynamic_pricing_active to false
7. WHEN dynamic pricing is approved, THE System SHALL automatically trigger promotion banner creation
8. THE System SHALL load XGBoost model, scaler, expected columns, and numeric column indices at startup
9. WHEN preparing ML input, THE System SHALL one-hot encode categorical variables (category, brand_tier, competitor_stock_status, season)
10. WHEN preparing ML input, THE System SHALL scale numeric features using pre-trained scaler
11. THE System SHALL store pricing history with fields: predicted_price, original_price, discount_from_original, status, admin_id, timestamps, and all ML input features

### Requirement 7: Demand Prediction with TFT

**User Story:** As an administrator, I want to forecast product demand using time-series models, so that I can optimize inventory and pricing strategies.

#### Acceptance Criteria

1. WHEN an administrator requests demand prediction with product_id, holiday, and weather inputs, THE System SHALL use TFT model to forecast demand
2. WHEN demand is predicted, THE System SHALL classify demand level as low (< 50), medium (50-150), high (150-300), or very_high (> 300)
3. WHEN a demand prediction is generated, THE System SHALL store prediction in history with base_forecast, trend_score, sentiment_score, multiplier, adjusted_forecast, and demand_level
4. WHEN demand level is "high" or "very_high", THE System SHALL automatically trigger dynamic pricing to increase price by 8-15%
5. WHEN demand level is "low" or "very_low", THE System SHALL automatically trigger dynamic pricing to decrease price by 8-15%
6. WHEN auto-triggered dynamic pricing is created, THE System SHALL set status to "approved" and immediately activate the price
7. WHEN auto-triggered dynamic pricing is activated, THE System SHALL automatically create a promotion banner
8. WHEN an administrator requests bulk demand prediction, THE System SHALL predict demand for multiple products and auto-trigger pricing for high/low demand products
9. WHEN a demand prediction has a previous prediction, THE System SHALL calculate demand_change_pct as percentage change from previous forecast
10. THE System SHALL support holiday inputs: No Holiday, Christmas, Black Friday, Cyber Monday, New Year, Valentine's Day, Mother's Day, Father's Day, Easter, Thanksgiving, Independence Day
11. THE System SHALL support weather inputs: Overcast, Sunny, Rainy, Cloudy, Stormy, Snowy, Clear

### Requirement 8: AI-Generated Promotional Content

**User Story:** As an administrator, I want AI to generate compelling promotional banners, so that I can market dynamic pricing deals effectively.

#### Acceptance Criteria

1. WHEN dynamic pricing is approved, THE System SHALL automatically create a promotion with status "draft" and is_active false
2. WHEN creating a promotion, THE System SHALL use Google Gemini to generate headline (max 50 chars), tagline (max 100 chars), and promotional_text (max 200 chars)
3. WHEN Gemini generates content, THE System SHALL include product details, pricing information, discount percentage, and savings amount in the prompt
4. WHEN Gemini API is unavailable, THE System SHALL generate fallback content using templates
5. WHEN an administrator approves a draft promotion, THE System SHALL set status to "live" and is_active to true
6. WHEN a promotion is approved, THE System SHALL expire any existing live promotions for the same product
7. WHEN an administrator requests image generation, THE System SHALL use Gemini 2.5 Flash Image API or fallback to Pollinations.ai
8. WHEN an administrator provides custom prompts, THE System SHALL use custom prompts instead of default prompts for content/image generation
9. WHEN an administrator regenerates promotion content, THE System SHALL call Gemini with updated prompts and update headline, tagline, and promotional_text
10. WHEN a promotion expires (expires_at < current time), THE System SHALL set status to "expired" and is_active to false
11. THE System SHALL store promotion fields: product snapshot, pricing details, generated content, image URL, prompts used, status, is_active, expires_at
12. THE System SHALL support promotion statuses: draft, live, expired

### Requirement 9: Personalized Promotion Carousel

**User Story:** As a customer, I want to see personalized promotional banners on the homepage, so that I discover relevant deals.

#### Acceptance Criteria

1. WHEN an authenticated user requests carousel promotions, THE System SHALL return promotions filtered by user's purchase history and cart item categories
2. WHEN an anonymous user requests carousel promotions, THE System SHALL return all live promotions
3. WHEN returning carousel promotions, THE System SHALL only include promotions with status "live" and is_active true
4. WHEN returning carousel promotions, THE System SHALL order by discount_percentage descending
5. WHEN returning carousel promotions, THE System SHALL limit results to requested limit (default 5)
6. WHEN fetching carousel promotions, THE System SHALL automatically expire old promotions before returning results
7. THE System SHALL return promotion carousel items with: id, product_id, product_title, product_thumbnail, product_brand, category_name, original_price, dynamic_price, discount_percentage, savings_amount, promotion_image_url, headline, tagline

### Requirement 10: Multi-Agent Conversational Shopping Assistant

**User Story:** As a customer, I want to chat with an AI assistant that helps me find products, check prices, and manage my cart, so that I have a personalized shopping experience.

#### Acceptance Criteria

1. WHEN a user sends a chat query, THE System SHALL authenticate the user via JWT token
2. WHEN a chat query is received, THE Planner_Agent SHALL analyze the query and create an execution plan with steps
3. WHEN the plan is created, THE Orchestrator_Agent SHALL route each step to the appropriate specialized agent
4. WHEN a query is about general conversation or help, THE Orchestrator_Agent SHALL route to Chat_Agent
5. WHEN a query is about finding products, THE Orchestrator_Agent SHALL route to Product_Search_Agent
6. WHEN a query is about cart, orders, or pricing, THE Orchestrator_Agent SHALL route to Transaction_Agent
7. WHEN a query is about product reviews or sentiment, THE Orchestrator_Agent SHALL route to Review_Agent
8. WHEN all plan steps are complete, THE Orchestrator_Agent SHALL return final response to user
9. THE System SHALL generate personalized greeting using user's name from database
10. THE System SHALL maintain conversation state including user_query, user_id, db_session, route, response, data, agent_used, greeting, currently_fetched_items
11. THE System SHALL use LangGraph to orchestrate multi-agent workflow
12. THE System SHALL return chat response with: answer, sql_query, data, agent_used, greeting, currently_fetched_items

### Requirement 11: RAG-Based Semantic Product Search

**User Story:** As a customer, I want to search for products using natural language, so that I can find items even without knowing exact names.

#### Acceptance Criteria

1. WHEN products are ingested, THE System SHALL generate embeddings using Sentence Transformers
2. WHEN products are ingested, THE System SHALL store embeddings in ChromaDB vector database
3. WHEN a user searches with natural language query, THE System SHALL generate query embedding
4. WHEN query embedding is generated, THE System SHALL perform similarity search in ChromaDB
5. WHEN similarity search returns results, THE System SHALL fetch full product details from PostgreSQL
6. THE System SHALL use ChromaDB collection for product embeddings
7. THE System SHALL support semantic search across product title, description, brand, and category

### Requirement 12: External Price Comparison

**User Story:** As a customer, I want to compare prices with Amazon and Walmart, so that I can verify I'm getting the best deal.

#### Acceptance Criteria

1. WHEN a user requests price comparison for a product, THE System SHALL query external APIs for Amazon and Walmart prices
2. WHEN external prices are retrieved, THE System SHALL return comparison data with platform, price, and availability
3. WHEN external API fails, THE System SHALL return error message without blocking the request
4. THE System SHALL support price lookup for Amazon and Walmart platforms

### Requirement 13: Admin Dashboard for Dynamic Pricing

**User Story:** As an administrator, I want a dashboard to manage dynamic pricing predictions, so that I can review and approve price changes.

#### Acceptance Criteria

1. WHEN an administrator views the pricing dashboard, THE System SHALL display all products with dynamic pricing status
2. WHEN an administrator views pricing history, THE System SHALL display all predictions with status filter (pending, approved, rejected)
3. WHEN an administrator views a product's pricing history, THE System SHALL display all predictions for that product ordered by date
4. WHEN an administrator views top price changes, THE System SHALL return top N approved predictions ordered by absolute discount percentage
5. WHEN an administrator flushes pricing history, THE System SHALL delete all history records with optional status filter
6. WHEN an administrator views pricing stats, THE System SHALL return counts of pending, approved, and rejected predictions
7. THE System SHALL display pricing history with: product details, predicted price, original price, discount percentage, status, timestamps, admin who decided, and all ML input features

### Requirement 14: Admin Dashboard for Demand Prediction

**User Story:** As an administrator, I want a dashboard to view demand forecasts, so that I can plan inventory and pricing strategies.

#### Acceptance Criteria

1. WHEN an administrator views the demand dashboard, THE System SHALL display all products with latest demand predictions
2. WHEN an administrator filters by demand level, THE System SHALL display only products with specified demand level
3. WHEN an administrator views demand history, THE System SHALL display all predictions with status and demand level filters
4. WHEN an administrator views trending products, THE System SHALL return products with highest demand forecasts
5. WHEN an administrator views demand stats, THE System SHALL return counts by demand level and average forecast
6. WHEN an administrator acknowledges a prediction, THE System SHALL change status to "acknowledged"
7. THE System SHALL display demand history with: product details, base_forecast, trend_score, sentiment_score, multiplier, adjusted_forecast, demand_level, demand_change_pct, status, timestamps

### Requirement 15: Admin Dashboard for Promotions

**User Story:** As an administrator, I want to manage promotional banners, so that I can control which deals are visible to customers.

#### Acceptance Criteria

1. WHEN an administrator views all promotions, THE System SHALL display promotions with status filter (draft, live, expired)
2. WHEN an administrator views a promotion by ID, THE System SHALL display complete promotion details including generated content and prompts used
3. WHEN an administrator edits a promotion, THE System SHALL update headline, tagline, and promotional_text
4. WHEN an administrator approves a draft promotion, THE System SHALL set status to "live" and is_active to true
5. WHEN an administrator deactivates a live promotion, THE System SHALL set is_active to false
6. WHEN an administrator reactivates an expired promotion, THE System SHALL set status to "live" and is_active to true
7. WHEN an administrator deletes a promotion, THE System SHALL remove the promotion record
8. WHEN an administrator manually expires old promotions, THE System SHALL set status to "expired" for promotions past expires_at
9. THE System SHALL display promotion management interface with: product details, pricing info, generated content, image, status, timestamps

### Requirement 16: Frontend Customer Pages

**User Story:** As a customer, I want to browse products, manage my cart, place orders, and view my account, so that I can shop online.

#### Acceptance Criteria

1. WHEN a customer visits the home page, THE Frontend SHALL display promotional carousel and featured products
2. WHEN a customer views the products page, THE Frontend SHALL display paginated product grid with search and filters
3. WHEN a customer views a product detail page, THE Frontend SHALL display product information, images, price, stock, and add-to-cart button
4. WHEN a customer views their cart, THE Frontend SHALL display cart items with quantities, subtotals, and total amount
5. WHEN a customer checks out, THE Frontend SHALL create an order and clear the cart
6. WHEN a customer views their orders, THE Frontend SHALL display order history with status and items
7. WHEN a customer views their account, THE Frontend SHALL display user information with edit and delete options
8. THE Frontend SHALL use React Router for navigation between pages
9. THE Frontend SHALL use Context API for authentication and cart state management
10. THE Frontend SHALL use Axios for API requests to backend

### Requirement 17: Frontend Admin Pages

**User Story:** As an administrator, I want admin pages to manage products, categories, users, pricing, demand, and promotions, so that I can operate the platform.

#### Acceptance Criteria

1. WHEN an administrator views the admin dashboard, THE Frontend SHALL display overview statistics and quick actions
2. WHEN an administrator views the products management page, THE Frontend SHALL display product list with create, edit, and delete actions
3. WHEN an administrator views the categories management page, THE Frontend SHALL display category list with CRUD operations
4. WHEN an administrator views the users management page, THE Frontend SHALL display user list with role management
5. WHEN an administrator views the dynamic pricing page, THE Frontend SHALL display products with predict, approve, and reject actions
6. WHEN an administrator views the demand prediction page, THE Frontend SHALL display products with forecast and bulk predict actions
7. WHEN an administrator views the promotions page, THE Frontend SHALL display promotions with approve, edit, regenerate, and image generation actions
8. THE Frontend SHALL protect admin routes with role-based access control
9. THE Frontend SHALL display admin navigation with links to all management pages

### Requirement 18: AI Shopping Assistant Widget

**User Story:** As a customer, I want a chat widget on every page, so that I can get shopping help anytime.

#### Acceptance Criteria

1. WHEN a customer is on any page, THE Frontend SHALL display a floating chat widget button
2. WHEN a customer clicks the chat button, THE Frontend SHALL open a chat interface
3. WHEN a customer sends a message, THE Frontend SHALL call the chat API with JWT token
4. WHEN the chat API responds, THE Frontend SHALL display the assistant's answer and any product data
5. WHEN the assistant returns product recommendations, THE Frontend SHALL display product cards with images and prices
6. THE Frontend SHALL display personalized greeting from the assistant
7. THE Frontend SHALL maintain chat history during the session
8. THE Frontend SHALL show typing indicator while waiting for response

### Requirement 19: Database Schema and Relationships

**User Story:** As a system architect, I want a well-structured database schema, so that data integrity is maintained and queries are efficient.

#### Acceptance Criteria

1. THE System SHALL define users table with: id, username, email, password, full_name, is_active, role, created_at
2. THE System SHALL define products table with: id, title, description, price, base_price, dynamic_price, is_dynamic_pricing_active, discount_percentage, rating, stock, brand, thumbnail, images, is_published, category_id, created_at
3. THE System SHALL define categories table with: id, name
4. THE System SHALL define carts table with: id, user_id, total_amount, created_at
5. THE System SHALL define cart_items table with: id, cart_id, product_id, quantity, subtotal
6. THE System SHALL define orders table with: id, user_id, total_amount, status, created_at
7. THE System SHALL define order_items table with: id, order_id, product_id, product_title, product_price, discount_percentage, discount_amount, quantity, subtotal
8. THE System SHALL define dynamic_pricing_history table with: id, product_id, admin_id, predicted_price, original_price, discount_from_original, status, all ML input features, created_at, decided_at
9. THE System SHALL define dynamic_promotions table with: id, dynamic_pricing_history_id, product_id, product snapshot fields, pricing fields, generated content fields, image URL, prompts used, status, is_active, created_at, expires_at
10. THE System SHALL define demand_prediction_history table with: id, product_id, admin_id, holiday_input, weather_input, base_forecast, trend_score, sentiment_score, multiplier, adjusted_forecast, demand_level, demand_change_pct, status, created_at, acknowledged_at
11. THE System SHALL define product_sales_data table with: id, product_id, time_idx, year, month, week, Holiday, weather, total_sales, created_at
12. THE System SHALL enforce foreign key relationships with appropriate cascade rules
13. WHEN a product is deleted, THE System SHALL cascade delete cart_items, dynamic_pricing_history, dynamic_promotions, and demand_prediction_history
14. WHEN a user is deleted, THE System SHALL cascade delete carts and orders
15. WHEN an order is created and product is later deleted, THE System SHALL set order_item product_id to NULL but preserve snapshot data

### Requirement 20: API Security and Validation

**User Story:** As a system architect, I want secure API endpoints with proper validation, so that the system is protected from unauthorized access and invalid data.

#### Acceptance Criteria

1. THE System SHALL use JWT tokens for authentication with access and refresh token flow
2. THE System SHALL hash passwords using bcrypt before storing in database
3. THE System SHALL validate all request payloads using Pydantic schemas
4. THE System SHALL return 401 Unauthorized for invalid or missing tokens
5. THE System SHALL return 403 Forbidden for insufficient permissions
6. THE System SHALL return 404 Not Found for non-existent resources
7. THE System SHALL return 422 Unprocessable Entity for validation errors
8. THE System SHALL use CORS middleware to allow frontend origin
9. THE System SHALL log all API requests and errors
10. THE System SHALL use dependency injection for database sessions and authentication

