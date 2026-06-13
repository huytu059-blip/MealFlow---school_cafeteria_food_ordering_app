# Product Backlog: Canteen Food Ordering System

**Priority Legend**

- **P0 — MVP / Must Have**
- **P1 — Should Have**
- **P2 — Could Have / Future Enhancement**

---

## Core Feature 1: Customer Menu Browsing

### 1. Feature Name

**View Canteen Menu**

### 2. User Stories

- **P0 —** As a **customer**, I want to view available food and drink items so that I can decide what to order.
- **P0 —** As a **customer**, I want to filter menu items by category so that I can quickly find meals, snacks, or drinks.
- **P1 —** As a **customer**, I want to search for menu items by name so that I can find specific food faster.
- **P1 —** As a **customer**, I want to see item price, description, and image so that I can understand what I am ordering.
- **P2 —** As a **customer**, I want to see unavailable or out-of-stock items clearly so that I do not attempt to order them.

### 3. Tasks

#### Frontend Tasks

- Create a responsive **Menu page** using Vanilla HTML, CSS, and JavaScript.
- Use the Fetch API to call a backend endpoint such as:

  `GET /api/menu`

- Display a clear **initial loading state** while waiting for the backend response.
- Add a “Backend is starting up, please wait…” message for slow responses caused by Render cold start.
- Add retry logic with exponential backoff if the first request fails.
- Render menu cards with:
  - Item name
  - Category
  - Price
  - Description
  - Availability status
  - External image URL
- Add category filter buttons or dropdown.
- Add search input for item name.
- Add empty-state UI when no menu items match the filter/search.
- Add error-state UI for failed API requests.
- Avoid using `innerHTML` for user-controlled data to reduce XSS risk.

#### Backend Tasks

- Create Express route:

  `GET /api/menu`

- Return only active and available menu items by default.
- Support query parameters:
  - `category`
  - `search`
  - `limit`
  - `page`
- Add MongoDB indexes for:
  - `category`
  - `isActive`
  - `name`
- Return lightweight menu objects, not full database documents.
- Ensure all image data is stored as external URLs, not binary files.

### 4. Technical Requirements & Constraints

- Frontend must use **Vanilla HTML, CSS, and Vanilla JS only**.
- Backend must use **Node.js + Express**.
- MongoDB Atlas free tier has a **512MB storage limit**.
- Do **not** store images in MongoDB.
- Menu items should store only:
  - `imageUrl`
  - `thumbnailUrl` if needed
- Use external image hosting such as Cloudinary, Imgur, GitHub-hosted assets, or another CDN.
- Avoid base64 image strings in the database.
- Use pagination or result limits to reduce response size.
- Keep menu item documents small and optimized.

---

## Core Feature 2: Shopping Cart

### 1. Feature Name

**Add, Update, and Manage Cart Items**

### 2. User Stories

- **P0 —** As a **customer**, I want to add menu items to my cart so that I can order multiple items at once.
- **P0 —** As a **customer**, I want to increase or decrease item quantities so that I can adjust my order.
- **P0 —** As a **customer**, I want to remove items from my cart so that I can change my order before checkout.
- **P1 —** As a **customer**, I want my cart to persist after refreshing the page so that I do not lose my selected items.
- **P1 —** As a **customer**, I want to see the cart total price so that I know how much I will pay.

### 3. Tasks

#### Frontend Tasks

- Create a cart data model in Vanilla JS.
- Store cart items in `localStorage` for persistence.
- Each cart item should include:
  - `menuItemId`
  - `name`
  - `price`
  - `quantity`
  - `imageUrl`
- Add “Add to Cart” buttons on menu cards.
- Disable or hide “Add to Cart” for unavailable items.
- Create a Cart page or cart panel.
- Allow quantity increment, decrement, and removal.
- Calculate subtotal and total dynamically.
- Validate quantity so it cannot be zero or negative.
- Show a cart badge showing total item count.
- Before checkout, validate that all cart items still exist and are available.
- Add loading state when validating cart against the backend.
- Add retry state if backend validation fails due to Render cold start.

#### Backend Tasks

- Create cart validation endpoint:

  `POST /api/cart/validate`

- Accept an array of cart items.
- Verify that each menu item exists.
- Verify that each menu item is active and available.
- Recalculate prices server-side to prevent frontend tampering.
- Return normalized cart items with server-approved prices.
- Return validation errors for unavailable or removed items.

### 4. Technical Requirements & Constraints

- Cart can be stored client-side using `localStorage`.
- Do not store cart data in MongoDB unless user accounts are implemented later.
- Keep cart payload small to reduce request size.
- Prices must be validated server-side before checkout.
- Frontend prices are for display only; backend must calculate final totals.
- Image URLs in cart should be lightweight external URLs only.
- Avoid storing unnecessary menu item details in cart.
- Handle Render cold start by showing loading and retry states during cart validation.

---

## Core Feature 3: Customer Checkout and Order Placement

### 1. Feature Name

**Checkout and Submit Order**

### 2. User Stories

- **P0 —** As a **customer**, I want to review my cart before checkout so that I can confirm my order.
- **P0 —** As a **customer**, I want to submit my order so that the canteen staff can prepare it.
- **P0 —** As a **customer**, I want to provide my name or pickup identifier so that staff can identify my order.
- **P1 —** As a **customer**, I want to select a payment method, such as cash or card, so that staff know how I will pay.
- **P1 —** As a **customer**, I want to receive an order confirmation number so that I can track my order.

### 3. Tasks

#### Frontend Tasks

- Create a Checkout page.
- Display selected cart items with quantities and prices.
- Display customer pickup details form:
  - Customer name
  - Optional phone number
  - Pickup note
  - Payment method
- Validate required fields before submission.
- Disable checkout button while order is being submitted.
- Show loading state during order submission.
- Show retry option if the request fails because the backend is starting up.
- After successful order submission:
  - Show confirmation page
  - Display order ID
  - Clear cart
  - Redirect user to order tracking page
- Prevent duplicate submissions using a submit lock.

#### Backend Tasks

- Create order submission endpoint:

  `POST /api/orders`

- Validate request body:
  - Items
  - Item IDs
  - Quantities
  - Customer name
  - Payment method
- Fetch current menu items from MongoDB.
- Confirm availability server-side.
- Calculate total price server-side.
- Store compact order snapshot:
  - `orderId`
  - `customerName`
  - `items`
  - `totalAmount`
  - `paymentMethod`
  - `status`
  - `createdAt`
- Generate unique order ID.
- Set initial status to:

  `Pending`

- Return order confirmation to frontend.

### 4. Technical Requirements & Constraints

- For MVP, support **cash on pickup** and/or simple payment method selection.
- Do not integrate real payment gateway unless explicitly required.
- Store only essential order data in MongoDB.
- Do not store images in MongoDB.
- Store only necessary image URLs if required for staff display.
- Keep order documents compact to protect the 512MB MongoDB limit.
- Use MongoDB indexes for:
  - `status`
  - `createdAt`
  - `customerName` if search is needed
- Handle Render cold start with:
  - Frontend loading state
  - Retry logic
  - Server request timeout greater than typical cold-start delay
- Use server-side validation to prevent price tampering.

---

## Core Feature 4: Customer Order Tracking

### 1. Feature Name

**Track Order Status**

### 2. User Stories

- **P0 —** As a **customer**, I want to see the status of my order so that I know when to pick it up.
- **P1 —** As a **customer**, I want to view my recent orders so that I can check past purchases.
- **P1 —** As a **customer**, I want to cancel my order while it is still pending so that I can avoid unwanted orders.
- **P2 —** As a **customer**, I want to receive status updates automatically so that I do not need to manually refresh.

### 3. Tasks

#### Frontend Tasks

- Create Order Tracking page.
- Allow customer to enter order ID and customer name, or use a link generated after checkout.
- Fetch order details using:

  `GET /api/orders/:orderId`

- Show loading state while fetching order status.
- Show retry state if backend is slow due to Render cold start.
- Display status clearly:
  - Pending
  - Preparing
  - Ready for Pickup
  - Completed
  - Cancelled
- Add manual refresh button.
- Add periodic polling every 10–15 seconds for active orders.
- Stop polling once order is completed or cancelled.
- Show error state for invalid order ID.
- For P1, create Recent Orders page if customer accounts are implemented.

#### Backend Tasks

- Create order detail endpoint:

  `GET /api/orders/:orderId`

- Allow public lookup using order ID and optional customer identifier for MVP.
- Return only necessary order fields.
- Add cancellation endpoint:

  `PATCH /api/orders/:orderId/cancel`

- Allow cancellation only when status is `Pending`.
- Prevent cancellation after staff begins preparing the order.

### 4. Technical Requirements & Constraints

- Use polling instead of WebSockets to keep the system simple and Render-friendly.
- Avoid long-lived connections on Render free tier.
- Polling interval should be reasonable, such as 10–15 seconds.
- Keep order lookup response small.
- Do not expose internal database IDs unless needed.
- Use public order ID instead of MongoDB `_id` where possible.
- MongoDB storage should be protected by avoiding unnecessary order history retention.
- Consider archiving or deleting old completed orders after a defined period if storage becomes an issue.

---

## Core Feature 5: Staff Authentication and Access Control

### 1. Feature Name

**Staff Login and Authorization**

### 2. User Stories

- **P0 —** As a **canteen staff member**, I want to log in securely so that only authorized staff can manage orders.
- **P0 —** As an **admin**, I want to create staff accounts so that authorized users can access the staff dashboard.
- **P1 —** As a **staff member**, I want to log out so that my account is protected on shared devices.
- **P2 —** As an **admin**, I want different staff roles so that permissions can be controlled.

### 3. Tasks

#### Frontend Tasks

- Create Staff Login page.
- Create login form with:
  - Email or username
  - Password
- Show loading state during login.
- Show error message for invalid credentials.
- Redirect to Staff Dashboard after successful login.
- Add logout button in Staff Dashboard.
- Protect staff-only routes by checking session or auth state.
- Add frontend guard to prevent direct access to staff pages when not logged in.

#### Backend Tasks

- Create staff authentication endpoint:

  `POST /api/auth/login`

- Create logout endpoint:

  `POST /api/auth/logout`

- Store passwords using secure hashing such as bcrypt.
- Use HTTP-only cookies or secure session tokens.
- Create staff authorization middleware.
- Protect order management routes.
- Protect menu management routes.
- Seed an initial admin/staff account from environment variables.

### 4. Technical Requirements & Constraints

- Do not store passwords in plain text.
- Use environment variables for sensitive values:
  - MongoDB URI
  - Session secret
  - Admin credentials if seeded
- Use HTTPS in production.
- Avoid storing large session data in MongoDB.
- Keep user documents small.
- For MVP, staff and admin roles can be simple string roles.
- Frontend route protection is helpful but not sufficient; backend must enforce authorization.

---

## Core Feature 6: Staff Order Dashboard

### 1. Feature Name

**View and Manage Customer Orders**

### 2. User Stories

- **P0 —** As a **canteen staff member**, I want to view incoming orders so that I can prepare food in the correct sequence.
- **P0 —** As a **canteen staff member**, I want to update order status so that customers know when their food is ready.
- **P0 —** As a **canteen staff member**, I want to filter orders by status so that I can focus on pending or preparing orders.
- **P1 —** As a **canteen staff member**, I want to see order details clearly so that I can prepare the correct items.
- **P1 —** As a **canteen staff member**, I want the dashboard to refresh automatically so that I can see new orders without manual refresh.
- **P2 —** As a **canteen staff member**, I want to print or export orders so that kitchen staff can use physical tickets.

### 3. Tasks

#### Frontend Tasks

- Create Staff Dashboard page.
- Fetch active orders using:

  `GET /api/staff/orders`

- Show loading state on initial load.
- Show retry state if backend is starting up.
- Display orders in a table or card layout.
- Show key order information:
  - Order ID
  - Customer name
  - Items
  - Quantity
  - Total amount
  - Payment method
  - Status
  - Time created
- Add status filter:
  - All
  - Pending
  - Preparing
  - Ready for Pickup
  - Completed
  - Cancelled
- Add manual refresh button.
- Add automatic polling every 10–15 seconds.
- Add status update buttons or dropdowns.
- Confirm before marking an order as completed or cancelled.
- Highlight urgent or old pending orders.
- Show error state for failed API calls.

#### Backend Tasks

- Create staff orders endpoint:

  `GET /api/staff/orders`

- Require staff authentication.
- Return active orders by default.
- Support filters:
  - `status`
  - `search`
  - `limit`
  - `page`
- Create order status update endpoint:

  `PATCH /api/staff/orders/:orderId/status`

- Validate allowed status transitions:
  - Pending → Preparing
  - Preparing → Ready for Pickup
  - Ready for Pickup → Completed
  - Pending → Cancelled
- Prevent invalid transitions.
- Add `updatedAt` timestamp when status changes.
- Optionally store `updatedBy` staff ID.

### 4. Technical Requirements & Constraints

- Staff routes must be protected by backend middleware.
- Use polling instead of WebSockets because Render free tier is better suited to short HTTP requests.
- Avoid long-running server processes.
- Use MongoDB indexes for:
  - `status`
  - `createdAt`
  - `updatedAt`
- Keep staff dashboard response compact.
- Do not return unnecessary historical data on active dashboard.
- Use external image URLs only if item images are displayed.
- Optimize order queries to reduce database load.

---

## Core Feature 7: Menu Management

### 1. Feature Name

**Manage Food and Drink Menu**

### 2. User Stories

- **P0 —** As an **admin or staff member**, I want to add new menu items so that customers can order them.
- **P0 —** As an **admin or staff member**, I want to edit existing menu items so that prices and descriptions stay accurate.
- **P0 —** As an **admin or staff member**, I want to mark items unavailable so that customers cannot order them.
- **P1 —** As an **admin or staff member**, I want to organize items by category so that customers can browse easily.
- **P1 —** As an **admin or staff member**, I want to upload or provide an image URL so that customers can see the item.
- **P2 —** As an **admin**, I want to archive old menu items so that the active menu stays clean.

### 3. Tasks

#### Frontend Tasks

- Create Admin Menu Management page.
- Show list of all menu items.
- Add form to create or edit menu items:
  - Name
  - Category
  - Price
  - Description
  - Image URL
  - Availability status
- Validate form fields before submission.
- Show loading state during save operations.
- Show retry state if backend is slow due to Render cold start.
- Show external image preview.
- Add confirmation before deleting or archiving an item.
- Add search/filter by category and availability.

#### Backend Tasks

- Create menu management endpoints:
  - `POST /api/admin/menu`
  - `GET /api/admin/menu`
  - `PUT /api/admin/menu/:itemId`
  - `PATCH /api/admin/menu/:itemId/availability`
  - `DELETE /api/admin/menu/:itemId` or archive endpoint
- Require admin or authorized staff role.
- Validate:
  - Required fields
  - Price is positive
  - Category is valid
  - Image URL is a valid HTTP/HTTPS URL
- Store only image URL, never image file data.
- Support soft delete or `isActive` flag instead of physically deleting immediately.
- Add indexes for category and active status.

### 4. Technical Requirements & Constraints

- MongoDB 512MB limit must be respected.
- Do not store image files or base64 image data in MongoDB.
- Use image URLs hosted externally.
- Keep menu item documents compact.
- Avoid storing multiple large image URLs unless necessary.
- Use `isActive` or `isAvailable` flags instead of deleting records immediately.
- Validate image URL format to avoid broken UI.
- Backend must sanitize and validate all user input.
- Frontend should not rely only on client-side validation.

---

## Core Feature 8: Data Model and Database Optimization

### 1. Feature Name

**Optimized MongoDB Data Design**

### 2. User Stories

- **P0 —** As a **developer**, I want the database schema to be small and efficient so that the app stays within MongoDB Atlas free tier limits.
- **P0 —** As a **developer**, I want orders to store only necessary data so that the system remains fast and scalable.
- **P1 —** As a **developer**, I want database indexes so that menu and order queries remain fast.
- **P1 —** As a **developer**, I want old data to be managed so that MongoDB storage does not fill up quickly.

### 3. Tasks

#### Backend Tasks

- Define optimized MongoDB collections:
  - `users`
  - `menuItems`
  - `orders`
- Suggested `menuItems` fields:
  - `name`
  - `category`
  - `description`
  - `price`
  - `imageUrl`
  - `isActive`
  - `isAvailable`
  - `createdAt`
  - `updatedAt`
- Suggested `orders` fields:
  - `publicOrderId`
  - `customerName`
  - `items`
  - `totalAmount`
  - `paymentMethod`
  - `status`
  - `createdAt`
  - `updatedAt`
- Suggested `users` fields:
  - `name`
  - `email`
  - `passwordHash`
  - `role`
  - `createdAt`
- Add indexes:
  - `menuItems.category`
  - `menuItems.isActive`
  - `menuItems.isAvailable`
  - `orders.status`
  - `orders.createdAt`
- Use pagination for menu and order APIs.
- Use Mongoose `lean()` where possible to reduce response size.
- Avoid storing logs in MongoDB.
- Add data cleanup plan for old completed orders.

### 4. Technical Requirements & Constraints

- MongoDB Atlas free tier is limited to **512MB**.
- Do not store images, files, PDFs, or large text blobs in MongoDB.
- Store only external URLs for images.
- Keep order item snapshots minimal.
- Avoid duplicating large menu item documents inside orders.
- Store only:
  - `menuItemId`
  - `name`
  - `quantity`
  - `priceAtOrder`
  - Optional lightweight `imageUrl`
- Use compact field names only if readability is not severely impacted.
- Avoid unbounded arrays.
- Avoid storing full customer histories unless necessary.
- Consider archiving completed orders older than a configured period.
- Monitor MongoDB storage usage regularly.

---

## Core Feature 9: Render Cold Start and Frontend Resilience

### 1. Feature Name

**Handle Backend Startup Delay**

### 2. User Stories

- **P0 —** As a **customer**, I want the app to show a loading state while the backend starts so that I do not think the app is broken.
- **P0 —** As a **staff member**, I want the dashboard to retry loading orders if Render is starting the backend so that I can continue working.
- **P1 —** As a **user**, I want clear error messages so that I know whether to retry or contact support.
- **P2 —** As a **developer**, I want health checks so that the frontend can detect backend availability.

### 3. Tasks

#### Frontend Tasks

- Create reusable loading component:
  - Spinner
  - Skeleton cards
  - “Backend is starting up…” message
- Create reusable error component:
  - Retry button
  - Friendly error message
- Add request timeout of at least 15–30 seconds for backend calls.
- Add retry logic:
  - First retry after 2–3 seconds
  - Second retry after 5–8 seconds
  - Maximum 2–3 retries
- Add loading state to all API calls:
  - Menu load
  - Cart validation
  - Checkout
  - Order tracking
  - Staff dashboard
  - Menu management
- Avoid showing raw backend error messages to users.
- Log technical errors to console only when appropriate.

#### Backend Tasks

- Create health endpoint:

  `GET /api/health`

- Return:
  - `status`
  - `service`
  - `timestamp`
- Ensure Express server starts quickly.
- Avoid heavy initialization before the server begins listening.
- Connect to MongoDB efficiently.
- Use environment variables for production configuration.
- Avoid long initialization tasks that delay Render readiness.

### 4. Technical Requirements & Constraints

- Render free tier may spin down the backend after inactivity.
- The first request after inactivity may take several seconds.
- Frontend must not time out too aggressively.
- Use loading states, retry states, and clear messages.
- Avoid WebSockets or persistent connections unless required.
- Use polling for live updates instead of long-lived connections.
- Health endpoint should be lightweight and not require authentication.

---

## Core Feature 10: Security, Validation, and Error Handling

### 1. Feature Name

**Secure and Reliable API Behavior**

### 2. User Stories

- **P0 —** As a **system owner**, I want customer and staff data to be protected so that unauthorized users cannot access sensitive information.
- **P0 —** As a **developer**, I want input validation so that invalid data cannot break the system.
- **P1 —** As a **customer**, I want clear error messages so that I can fix mistakes during ordering.
- **P1 —** As a **staff member**, I want protected order controls so that customers cannot change order status.

### 3. Tasks

#### Frontend Tasks

- Validate required fields before submission.
- Validate numeric fields such as price, quantity, and total.
- Prevent negative quantities.
- Prevent checkout with an empty cart.
- Sanitize displayed data.
- Use `textContent` instead of `innerHTML` for dynamic user-controlled content.
- Display friendly validation errors.
- Do not expose sensitive backend errors to users.

#### Backend Tasks

- Add request validation middleware.
- Validate request body schema.
- Sanitize strings.
- Prevent NoSQL injection by validating IDs and query parameters.
- Add rate limiting for login and order submission endpoints.
- Add CORS configuration for the frontend origin.
- Add Helmet or equivalent security headers.
- Return consistent API error format:
  - `message`
  - `statusCode`
  - `details`
- Protect staff and admin routes with authentication middleware.
- Ensure customers cannot update order status.

### 4. Technical Requirements & Constraints

- Backend must validate all data before saving to MongoDB.
- Frontend validation is not enough.
- Use secure password hashing for staff accounts.
- Use HTTP-only cookies or secure tokens for authentication.
- Do not expose MongoDB credentials in frontend code.
- Store secrets in Render environment variables.
- Do not commit `.env` files.
- Avoid storing sensitive customer data unless required.

---

## Core Feature 11: Testing and Quality Assurance

### 1. Feature Name

**Test Customer and Staff Flows**

### 2. User Stories

- **P0 —** As a **customer**, I want the ordering flow to work reliably so that I can place orders without errors.
- **P0 —** As a **staff member**, I want the order dashboard to work reliably so that I can manage orders correctly.
- **P1 —** As a **developer**, I want automated checks so that regressions are caught early.
- **P1 —** As a **product owner**, I want acceptance criteria tested so that the MVP is ready for release.

### 3. Tasks

#### Frontend Testing Tasks

- Test menu loading with:
  - Empty menu
  - Many items
  - Failed API request
  - Slow backend response
- Test cart behavior:
  - Add item
  - Remove item
  - Increase quantity
  - Decrease quantity
  - Refresh page
  - Empty cart
- Test checkout:
  - Empty cart
  - Invalid customer name
  - Successful order
  - Duplicate submit prevention
- Test order tracking:
  - Valid order ID
  - Invalid order ID
  - Slow backend response
- Test staff dashboard:
  - Unauthenticated access
  - Authenticated access
  - Order filtering
  - Status update

#### Backend Testing Tasks

- Test API endpoints:
  - Menu retrieval
  - Cart validation
  - Order creation
  - Order lookup
  - Staff login
  - Staff order listing
  - Staff status update
- Test validation failures.
- Test unauthorized staff/admin route access.
- Test MongoDB connection failure behavior.
- Test order status transition rules.

### 4. Technical Requirements & Constraints

- Use lightweight testing tools compatible with Node.js and Express.
- Do not require a heavy frontend framework for testing.
- Mock API responses where needed for frontend testing.
- Use a test MongoDB database or isolated Atlas database.
- Avoid filling MongoDB with large test data.
- Test Render cold-start behavior manually by waiting for backend inactivity, then opening the app.
- Verify MongoDB storage usage after sample data and test orders.

---

## Core Feature 12: Deployment and Release Readiness

### 1. Feature Name

**Deploy MVP to Render and MongoDB Atlas**

### 2. User Stories

- **P0 —** As a **developer**, I want the backend deployed to Render so that users can access the system.
- **P0 —** As a **developer**, I want MongoDB Atlas connected securely so that data is stored reliably.
- **P0 —** As a **product owner**, I want the MVP released with core customer and staff flows working end-to-end.
- **P1 —** As a **developer**, I want environment-specific configuration so that development and production are separated.
- **P2 —** As a **developer**, I want monitoring and logs so that production issues can be diagnosed.

### 3. Tasks

#### Deployment Tasks

- Configure Render backend service.
- Set Node.js build and start commands.
- Add environment variables:
  - `MONGO_URI`
  - `PORT`
  - `SESSION_SECRET`
  - `CLIENT_URL`
  - `ADMIN_EMAIL`
  - `ADMIN_PASSWORD`
- Configure MongoDB Atlas network access.
- Use secure MongoDB connection string.
- Test backend health endpoint in production.
- Deploy static frontend separately or serve it through Express.
- Configure CORS for the frontend URL.
- Test menu, cart, checkout, and staff dashboard in production.
- Monitor Render logs for startup errors.
- Monitor MongoDB storage usage.

#### Release Tasks

- Prepare MVP release checklist.
- Confirm customer can:
  - View menu
  - Add items to cart
  - Checkout
  - Track order
- Confirm staff can:
  - Log in
  - View orders
  - Update order status
- Confirm admins can:
  - Add/edit menu items
  - Mark items unavailable
- Confirm images load from external URLs.
- Confirm no image data is stored in MongoDB.
- Confirm Render cold start is handled gracefully.

### 4. Technical Requirements & Constraints

- Render free tier may sleep after inactivity.
- Frontend must handle backend cold starts.
- MongoDB Atlas free tier is limited to 512MB.
- Avoid storing large files or images in MongoDB.
- Use external image hosting only.
- Keep database documents small.
- Use pagination and query limits.
- Store secrets only in Render environment variables.
- Do not commit production secrets to source control.
- Use HTTPS for production.

---

# Recommended MVP Scope

For the first release, prioritize the following:

1. **Customer Menu Browsing**
2. **Shopping Cart**
3. **Checkout and Order Placement**
4. **Customer Order Tracking**
5. **Staff Login**
6. **Staff Order Dashboard**
7. **Order Status Updates**
8. **Basic Menu Management**
9. **Render cold-start handling**
10. **MongoDB storage optimization**

This MVP fully covers the required flows:

- Customer can **view menu**, **add to cart**, **checkout**, and **track order**.
- Canteen staff can **log in**, **view orders**, and **update order status**.
- Admin/staff can manage basic menu items.
- The system respects the **MongoDB 512MB limit** and handles **Render cold starts** gracefully.