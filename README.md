
# 🚀 Eterna Labs — Order Execution Engine

A production-grade TypeScript backend for executing cryptocurrency orders with Market, Limit, and Sniper strategies.  
Features include WebSocket live updates, smart DEX routing, queue workers, PostgreSQL persistence, and retry logic.

---

## Deployed Link
- (https://github.com/abhikr643/Eterna--Backend-Order-Execution-Engine)

## ⭐ Features

- **Market Orders** — Immediate execution  
- **Limit Orders** — Executes when price meets threshold  
- **Sniper Orders** — Executes at token launch  
- **Real-Time WebSockets**  
- **DEX Routing (Raydium / Meteora)**  
- **BullMQ Queue Workers with Retry + Backoff**  
- **Prisma ORM + PostgreSQL**  
- **Test suite for DEX, Queue, Flow, and WS**

---

## 🏗 Architecture

Client  
 │  
 ├─ POST /api/orders/execute  
 └─ WS  /api/orders/:orderId/ws  
        │  
        ▼  
 Fastify API  
 │       └── WebSocket Emitter  
 │  
 └── BullMQ Queue  
         │  
         ▼  
  Order Workers (Market / Limit / Sniper)  
 │  
 ├── DEX Router  
 └── PostgreSQL (Prisma)

---

## 📦 Order Lifecycles

### Market  
pending → routing → building → submitted → confirmed  

### Limit  
pending → waiting_for_trigger → routing → building → submitted → confirmed  

### Sniper  
pending → scanning_launch → routing → building → submitted → confirmed  

---

## 🔌 API → WebSocket Flow

1. **POST /api/orders/execute** → returns `orderId`  
2. **WS /api/orders/:orderId/ws** → streams status  

---

## 🛠 Installation

```bash
npm install
```

Create `.env`:

```
PORT=3000
DATABASE_URL=postgresql://postgres:<password>@localhost:5432/order_exec_engine
REDIS_HOST=127.0.0.1
REDIS_PORT=6379
```

Initialize Prisma:

```bash
npm run db:generate
npm run db:push
```

Start:

```bash
npm run dev
```

---

## 📡 API Endpoints

- **POST /api/orders/execute**  
- **WS /api/orders/:orderId/ws**  
- **GET /health**  

---

## 📁 Project Structure

src/  
 ├─ index.ts  
 ├─ routes/  
 ├─ controllers/  
 ├─ services/  
 ├─ dex/  
 ├─ queue/  
 ├─ ws/  
 ├─ db/  
 └─ utils/  

---

### Queue Workers

Single worker with branching logic based on `order.type`:

- `market` → `MarketOrderService`
- `limit` → `LimitOrderService`
- `sniper` → `SniperOrderService`

## 🛠️ Setup & Installation

### Prerequisites

- Node.js 20+
- PostgreSQL 15+
- Redis 7+

### Local Setup

1. **Clone and install dependencies**:

```bash
npm install
```

2. **Set up environment variables**:

```bash
cp .env.example .env
# Edit .env with your configuration
```

3. **Set up database**:

```bash
# Generate Prisma client
npm run db:generate

# Push schema to database
npm run db:push
```

4. **Start Redis**:

```bash
redis-server
```

5. **Start the application**:

```bash
# Development
npm run dev

# Production
npm run build
npm start
```

## 🧪 Testing

### Run All Tests

```bash
npm test
```

### Run with Coverage

```bash
npm run test:coverage
```

### Test Categories

1. **DEX Routing Tests** (`src/tests/dexRouter.test.ts`):

   - Raydium quote generation
   - Meteora quote generation
   - Best DEX selection
   - Swap execution

2. **Order Flow Tests** (`src/tests/orderFlow.test.ts`):

   - Market order lifecycle
   - Limit order price condition waiting
   - Sniper order token availability

3. **Queue Tests** (`src/tests/queue.test.ts`):

   - Job addition
   - Configuration validation

4. **WebSocket Tests** (`src/tests/websocket.test.ts`):

   - Connection management
   - Message emission
   - Event sequence validation

5. **Database Tests** (`src/tests/database.test.ts`):

   - Order creation
   - Status updates
   - Error message storage

6. **Integration Tests** (`src/tests/integration.test.ts`):
   - End-to-end order execution
   - Validation logic



# Postman Testing Guide

Complete guide for testing the Order Execution Engine API using Postman.

## 📋 Prerequisites

1. **Start the application**:
   ```bash
   npm run dev
   ```

2. **Ensure services are running**:
   - PostgreSQL (database)
   - Redis (queue backend)

3. **Import the collection**:
   - Open Postman
   - Click **Import** → Select `postman_collection.json`
   - Or drag and drop the file into Postman

## 🔧 Setup

1. **Set Collection Variable**:
   - Open the collection in Postman
   - Go to **Variables** tab
   - Ensure `base_url` is set to: `http://localhost:3000`

2. **Create Environment (Optional)**:
   - Create a new environment named "Local"
   - Add variable: `base_url` = `http://localhost:3000`
   - Add variable: `order_id` = (will be auto-filled from responses)

## 📡 API Endpoints

### 1. Health Check

**Request**: `GET /health`

**Steps**:
1. Select "Health Check" request
2. Click **Send**
3. Expected response:
   ```json
   {
     "status": "ok",
     "timestamp": "2024-11-19T04:06:34.000Z"
   }
   ```

**✅ Use this to verify the server is running before testing other endpoints.**

---

### 2. Create Market Order

**Request**: `POST /api/orders/execute`

**Body**:
```json
{
  "type": "market",
  "tokenIn": "SOL",
  "tokenOut": "USDC",
  "amount": "100"
}
```

**Steps**:
1. Select "Create Market Order" request
2. Click **Send**
3. Copy the `orderId` from response:
   ```json
   {
     "orderId": "uuid-here"
   }
   ```
4. **Save the orderId** for WebSocket connection (see step 4)

**Expected Response**:
```json
{
  "orderId": "550e8400-e29b-41d4-a716-446655440000"
}
```

**✅ This creates an order that executes immediately.**

---

### 3. Create Limit Order

**Request**: `POST /api/orders/execute`

**Body**:
```json
{
  "type": "limit",
  "tokenIn": "SOL",
  "tokenOut": "USDC",
  "amount": "100",
  "limitPrice": "1.05"
}
```

**Steps**:
1. Select "Create Limit Order" request
2. Click **Send**
3. Copy the `orderId` from response
4. **Save the orderId** for WebSocket connection

**Expected Response**:
```json
{
  "orderId": "550e8400-e29b-41d4-a716-446655440000"
}
```

**✅ This creates an order that waits for price condition (currentPrice >= limitPrice).**

**Note**: The order will wait until the price condition is met (or timeout after 30 minutes).

---

### 4. Create Sniper Order

**Request**: `POST /api/orders/execute`

**Body**:
```json
{
  "type": "sniper",
  "tokenIn": "NEW_TOKEN",
  "tokenOut": "USDC",
  "amount": "100"
}
```

**Steps**:
1. Select "Create Sniper Order" request
2. Click **Send**
3. Copy the `orderId` from response
4. **Save the orderId** for WebSocket connection

**Expected Response**:
```json
{
  "orderId": "550e8400-e29b-41d4-a716-446655440000"
}
```

**✅ This creates an order that waits for token availability (launch detection).**

---

## 🔌 WebSocket Testing

**Note**: Postman v10+ supports WebSocket connections. If you have an older version, use a WebSocket client like:
- [WebSocket King](https://websocketking.com/)
- [wscat](https://github.com/websockets/wscat) (CLI tool)

### Using Postman WebSocket (v10+)

1. **Create New WebSocket Request**:
   - Click **New** → **WebSocket Request**
   - URL: `ws://localhost:3000/api/orders/{orderId}/ws`
   - Replace `{orderId}` with the order ID from step 2, 3, or 4

2. **Connect**:
   - Click **Connect**
   - You should receive an initial message:
     ```json
     {
       "orderId": "550e8400-e29b-41d4-a716-446655440000",
       "status": "pending",
       "timestamp": "2024-11-19T04:06:34.000Z",
       "type": "market",
       "details": {
         "message": "Connected to order stream"
       }
     }
     ```

## 📡 API Documentation

### POST /api/orders/execute

Create a new order.

**Request Body**:

```json
{
  "type": "market" | "limit" | "sniper",
  "tokenIn": "string",
  "tokenOut": "string",
  "amount": "string",
  "limitPrice": "string" // Required for limit orders
}
```

**Response**:

```json
{
  "orderId": "uuid"
}
```

**Example**:

```bash
curl -X POST http://localhost:3000/api/orders/execute \
  -H "Content-Type: application/json" \
  -d '{
    "type": "market",
    "tokenIn": "SOL",
    "tokenOut": "USDC",
    "amount": "100"
  }'
```

### GET /api/orders/:orderId/ws

WebSocket endpoint for real-time order updates.

**Connection**: `ws://localhost:3000/api/orders/:orderId/ws`

### GET /health

Health check endpoint.

**Response**:

```json
{
  "status": "ok",
  "timestamp": "2024-01-01T00:00:00.000Z"
}
```

## 📨 WebSocket Events

### Message Format

```json
{
  "orderId": "uuid",
  "status": "pending" | "routing" | "building" | "submitted" | "confirmed" | "failed" | "waiting_for_trigger" | "scanning_launch",
  "timestamp": "ISO 8601 string",
  "type": "market" | "limit" | "sniper",
  "details": {
    "dex": "raydium" | "meteora",
    "price": 1.05,
    "txHash": "0x...",
    "error": "string",
    ...
  }
}
```

### Event Sequence Examples

#### Market Order

```json
{"orderId": "...", "status": "pending", "type": "market"}
{"orderId": "...", "status": "routing", "type": "market", "details": {"dex": "raydium"}}
{"orderId": "...", "status": "building", "type": "market"}
{"orderId": "...", "status": "submitted", "type": "market", "details": {"txHash": "0x..."}}
{"orderId": "...", "status": "confirmed", "type": "market", "details": {"txHash": "0x...", "executedPrice": 1.05}}
```

#### Limit Order

```json
{"orderId": "...", "status": "pending", "type": "limit"}
{"orderId": "...", "status": "waiting_for_trigger", "type": "limit", "details": {"limitPrice": 1.0}}
{"orderId": "...", "status": "routing", "type": "limit", "details": {"dex": "meteora"}}
{"orderId": "...", "status": "building", "type": "limit"}
{"orderId": "...", "status": "submitted", "type": "limit", "details": {"txHash": "0x..."}}
{"orderId": "...", "status": "confirmed", "type": "limit", "details": {"txHash": "0x...", "executedPrice": 1.02}}
```

#### Sniper Order

```json
{"orderId": "...", "status": "pending", "type": "sniper"}
{"orderId": "...", "status": "scanning_launch", "type": "sniper", "details": {"message": "Scanning for token availability..."}}
{"orderId": "...", "status": "routing", "type": "sniper", "details": {"dex": "raydium"}}
{"orderId": "...", "status": "building", "type": "sniper"}
{"orderId": "...", "status": "submitted", "type": "sniper", "details": {"txHash": "0x..."}}
{"orderId": "...", "status": "confirmed", "type": "sniper", "details": {"txHash": "0x...", "executedPrice": 0.99}}
```

## 🔧 Configuration

All configuration is managed via environment variables (see `.env.example`):

- **Server**: Port, environment
- **Database**: PostgreSQL connection string
- **Redis**: Host, port, password
- **Orders**: Timeout, poll intervals
- **Queue**: Concurrency, max attempts

