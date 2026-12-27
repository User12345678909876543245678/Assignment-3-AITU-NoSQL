# Assignment 3. Data Modeling – How to Think in Documents

**Topic #2:** Food Delivery Platform  
**Course:** NoSQL Databases / MongoDB (Astana IT University)  
**Student:** `Yersultan Kurmanbek`  
**Group:** `BDA-2508`  

---

## Step 1. Evaluate the Application Workload

### System Overview

The system is a city-scale food delivery platform operating in Astana that connects local restaurants, hungry customers, and delivery couriers. Customers browse restaurants and menus, place orders, and frequently check live order status until delivery. Partner restaurants manage their menus, confirm incoming orders, and review daily revenue. Couriers receive assignments and stream their live GPS location while delivering. What matters most to the business is fast menu browsing and live order tracking during lunch and dinner peaks, plus never losing a placed order.

### Data Size Estimates

All estimates assume a Month 1 launch in Astana growing over 12 months to a mid-size city service.

| Entity | Documents Today (Month 1) | Documents After 1 Year | Approx. Doc Size | Reasoning |
|---|---:|---:|---:|---|
| **restaurants** | 50 | 200 | ~18 KB | Starting with 50 partner restaurants across central Astana, expanding 4× in Year 1. Each doc includes ~40 embedded menu items (~400 bytes each) plus metadata (~1 KB). |
| **menu_items** *(embedded in `restaurants`)* | 2,000 | 8,000 | ~400 B *(each)* | 50 restaurants × ~40 menu items = 2,000 today; 200 × ~40 = 8,000 in Year 1. Stored embedded inside `restaurants`. |
| **customers** | 5,000 | 25,000 | ~1.2 KB | ~100 active customers per restaurant today (5,000), growing 5× through marketing and referrals. Includes 2–3 saved addresses per profile. |
| **couriers** | 80 | 350 | ~0.6 KB | Roughly 1.6–1.75 active couriers per restaurant to handle peak lunch/dinner waves without long wait times. Fixed-size doc. |
| **orders** | 15,000 | 450,000 | ~2.0 KB | Month 1 averages ~500 orders/day (15,000/month). Ramp-up to ~2,000 orders/day by Month 12 yields ~1,250/day average → ~450,000/year. |

*Total estimated raw storage after 1 year:* `restaurants` (~3.6 MB) + `customers` (~30 MB) + `couriers` (~0.2 MB) + `orders` (~900 MB) ≈ **~934 MB** (easily fits on a single replica set).

### Ranked Operations (Workload Table)

Operations are ranked from **most important (1)** to **least important (8)** based on peak traffic and business impact.

| # | Operation | Type | Frequency | Requirement |
|---:|---|---|---|---|
| **1** | View an active order with restaurant, courier, items, and status | Read | 120/s at peak | Fast response (< 50 ms) |
| **2** | Browse a restaurant page with its full menu and rating | Read | 80/s at peak | Fast response (< 100 ms) |
| **3** | Update courier GPS location and availability status | Write | 30/s at peak | Fresh data; losing 1 ping is acceptable |
| **4** | Place a new order with selected items and delivery address | Write | 5/s at peak (~2,000/day) | Durable write (must never be lost, majority) |
| **5** | Update order status (confirm / prepare / pick up / deliver) | Write | 20/s at peak (~4–5 updates/order) | Durable write + fresh data |
| **6** | Find nearby available couriers to assign to an order | Read | 5/s at peak | Fresh data + fast response (< 100 ms) |
| **7** | List a customer's past orders (newest first, paginated) | Read | 10/s at peak | Fast response (< 150 ms) |
| **8** | Show daily restaurant revenue and order count summary | Read | 200/day | Under 2 s; slight staleness acceptable |

---

## Step 2. Map Entities and Relationships

### Conceptual Entity–Relationship Diagram (ERD)

The conceptual ERD describes the five domain entities (`RESTAURANT`, `MENU_ITEM`, `CUSTOMER`, `COURIER`, `ORDER`) independently of MongoDB. Cardinalities include expected item counts.

![Conceptual ERD](docs/a3/erd.png)

### Embed vs. Reference Decisions

Each decision below answers the three questions from Yulia Genkina's talk:
1. How often is the related information **read together** with the parent?
2. Is the data **queried independently** (by the related information)?
3. Does the related information **change often or independently** of the parent?

**1. Restaurant `1 — N (20–60)` Menu Item (`offers`)**  
Menu items are almost always read together with their restaurant whenever a customer opens a restaurant page (Operation #2, 80/s at peak). Users rarely query a single menu item outside its restaurant context. Menus are small and bounded (typically 20–60 dishes) and change infrequently (a few times a month). **Decision: Embed** `menuItems[]` directly inside `restaurants`.

**2. Order `N — M (1–15 items per order / 0–thousands orders per item)` Menu Item (`contains`)**  
An order is always read together with the list of dishes the customer bought (Operation #1, 120/s). While restaurants may run analytics across items occasionally (Operation #8), live order tracking never queries orders by a dish ID. Crucially, menu prices and names can change later, but historical orders must **never** change retroactively. **Decision: Embed a snapshot** of the ordered dishes (`items[]` with `itemId`, `name`, `unitPriceKzt`, `quantity`, `lineTotalKzt`) inside `orders`.

**3. Customer `1 — N (0–100+ / yr)` Order (`places`)**  
A customer's profile and saved addresses are small, whereas their order list grows without limit over time and is not needed when updating account info. Orders are queried independently by `orderId` (Operation #1), updated by `orderId` (Operation #5), and paginated separately for order history (Operation #7). Orders also change status 4–6 times after placement, completely independently of the customer profile. **Decision: Reference** `customer` from `orders` using an Extended Reference (`{ _id, name, phone }`).

**4. Restaurant `1 — N (hundreds–thousands / yr)` Order (`receives`)**  
When a customer tracks an order (Operation #1), the UI displays the restaurant's name and phone, but when browsing a restaurant page (Operation #2), past orders are never loaded. Orders are queried and aggregated independently by `restaurant._id` (Operation #8). They arrive continuously and change state independently of the restaurant document. **Decision: Reference** `restaurant` from `orders` using an Extended Reference (`{ _id, name, phone }`).

**5. Courier `0..1 — N (0–thousands / yr)` Order (`delivers`)**  
An active order shows the assigned courier's name and phone (Operation #1), while dispatch searches only available couriers by GPS proximity (Operation #6) without loading their past deliveries. Couriers update their GPS coordinates every ~10 seconds (Operation #3, 30/s), changing much more frequently and independently than any order document. **Decision: Reference** `courier` from `orders` using a nullable Extended Reference (`{ _id, name, phone } | null`), plus a lightweight `activeOrderId` pointer on `couriers`.

### Collection Relationship Diagram (CRD)

The CRD summarizes how the 5 ERD entities map into **4 MongoDB collections**: `restaurants`, `customers`, `couriers`, and `orders`.

![Collection Relationship Diagram](docs/a3/crd.png)

---

## Step 3. Finalize Each Collection

### 3.1 Collection: `restaurants`

Stores partner restaurant metadata, location, computed rating, and the embedded menu.

| Field | BSON Type | Required | Allowed Values / Range |
|---|---|---:|---|
| `_id` | `ObjectId` | Yes | Unique auto-generated ID |
| `name` | `String` | Yes | Non-empty, 2–120 chars |
| `cuisineType` | `String` | Yes | e.g., `"Kazakh"`, `"Italian"`, `"Asian"`, `"Fast Food"` |
| `phone` | `String` | Yes | E.164/local phone format |
| `isOpen` | `Boolean` | Yes | `true` \| `false` |
| `address` | `Object` | Yes | `{ street: String, city: String, location: GeoJSON Point }` |
| `workingHours` | `Object` | Yes | `{ open: "HH:MM", close: "HH:MM" }` |
| `ratingAvg` | `Double` | Yes | `0.0` – `5.0` (computed) |
| `ratingCount` | `Int32` | Yes | `>= 0` (computed) |
| `menuItems` | `Array<Object>` | Yes | 0–300 items (typical 20–60) |
| `menuItems[].itemId` | `ObjectId` | Yes | Unique within restaurant |
| `menuItems[].name` | `String` | Yes | Non-empty, 2–100 chars |
| `menuItems[].category` | `String` | Yes | e.g., `"Main Course"`, `"Appetizer"`, `"Drinks"` |
| `menuItems[].description` | `String` | No | Max 300 chars |
| `menuItems[].priceKzt` | `Int32` | Yes | `>= 100` (KZT) |
| `menuItems[].isAvailable` | `Boolean` | Yes | `true` \| `false` |
| `menuItems[].prepTimeMin` | `Int32` | Yes | `1` – `120` |

**Operations served:** Op #2 (browse restaurant & menu), Op #4 (read prices when placing order).  
**Planned indexes:** `_id` (default, Op #2); `{ isOpen: 1, cuisineType: 1, ratingAvg: -1 }` (filter open restaurants); `{ "address.location": "2dsphere" }` (nearby restaurants).  
**Growth check:** `menuItems[]` is bounded by business reality (20–60 dishes) and enforced with a hard application cap of **300 items** (~120 KB, < 1% of MongoDB's 16 MB limit). If a supermarket partner later needed 10,000+ SKUs, `menuItems` would be extracted into its own collection referencing `restaurantId`.

Sample document (`data/samples/restaurants.json`):
```json
{
  "_id": { "$oid": "676d1a100000000000000001" },
  "name": "Qaimaq Kitchen",
  "cuisineType": "Kazakh",
  "phone": "+7-7172-554-120",
  "isOpen": true,
  "address": {
    "street": "Mangilik El Ave 55/11",
    "city": "Astana",
    "location": { "type": "Point", "coordinates": [71.4184, 51.0906] }
  },
  "workingHours": { "open": "09:00", "close": "23:00" },
  "ratingAvg": 4.7,
  "ratingCount": 318,
  "menuItems": [
    {
      "itemId": { "$oid": "676d1a100000000000000101" },
      "name": "Classic Beshbarmak",
      "category": "Main Course",
      "description": "Slow-cooked horse meat and beef served over wide homemade noodles with onion broth.",
      "priceKzt": 4800,
      "isAvailable": true,
      "prepTimeMin": 25
    },
    {
      "itemId": { "$oid": "676d1a100000000000000102" },
      "name": "Baursak Basket (8 pcs)",
      "category": "Appetizer",
      "description": "Warm puffy fried dough served with homemade qaimaq cream.",
      "priceKzt": 1400,
      "isAvailable": true,
      "prepTimeMin": 10
    },
    {
      "itemId": { "$oid": "676d1a100000000000000103" },
      "name": "Tashkent Tea with Lemon",
      "category": "Drinks",
      "description": "Green and black tea blend infused with mint, lemon, and navat sugar.",
      "priceKzt": 1200,
      "isAvailable": true,
      "prepTimeMin": 5
    }
  ]
}
```

### 3.2 Collection: `customers`

Stores customer account details and a bounded list of saved delivery addresses.

| Field | BSON Type | Required | Allowed Values / Range |
|---|---|---:|---|
| `_id` | `ObjectId` | Yes | Unique auto-generated ID |
| `fullName` | `String` | Yes | Non-empty, 2–100 chars |
| `email` | `String` | Yes | Valid unique email |
| `phone` | `String` | Yes | E.164/local phone format |
| `createdAt` | `Date` | Yes | ISO-8601 UTC timestamp |
| `addresses` | `Array<Object>` | Yes | 0–10 saved addresses |
| `addresses[].label` | `String` | Yes | e.g., `"Home"`, `"Work"`, `"Campus"` |
| `addresses[].street` | `String` | Yes | Non-empty |
| `addresses[].city` | `String` | Yes | Default `"Astana"` |
| `addresses[].apt` | `String` | No | Apartment / office / block |
| `addresses[].location` | `Object` | Yes | GeoJSON `Point` `[lon, lat]` |

**Operations served:** Op #4 (read profile & delivery address at checkout).  
**Planned indexes:** `_id` (default); `{ email: 1 }` (`unique: true` for login/lookup); `{ phone: 1 }` (`unique: true`).  
**Growth check:** `addresses[]` is capped at **10 addresses** per customer (~3 KB max). Order history is **not** stored inside `customers`, preventing unbounded growth.

Sample document (`data/samples/customers.json`):
```json
{
  "_id": { "$oid": "676d1a200000000000000001" },
  "fullName": "Aruzhan Serikova",
  "email": "aruzhan.serikova@example.kz",
  "phone": "+7-701-842-1930",
  "createdAt": { "$date": "2026-09-14T11:20:00Z" },
  "addresses": [
    {
      "label": "Home",
      "street": "Kabanbay Batyr Ave 42",
      "city": "Astana",
      "apt": "Apt 68",
      "location": { "type": "Point", "coordinates": [71.4092, 51.0958] }
    },
    {
      "label": "Campus",
      "street": "Mangilik El Ave C1",
      "city": "Astana",
      "apt": "Block C1.2",
      "location": { "type": "Point", "coordinates": [71.4178, 51.0908] }
    }
  ]
}
```

### 3.3 Collection: `couriers`

Stores courier identity, live availability, active order pointer, and frequently updated GPS location.

| Field | BSON Type | Required | Allowed Values / Range |
|---|---|---:|---|
| `_id` | `ObjectId` | Yes | Unique auto-generated ID |
| `fullName` | `String` | Yes | Non-empty, 2–100 chars |
| `phone` | `String` | Yes | E.164/local phone format |
| `vehicleType` | `String` | Yes | `"bicycle"` \| `"scooter"` \| `"car"` |
| `status` | `String` | Yes | `"offline"` \| `"available"` \| `"busy"` |
| `currentLocation` | `Object` | Yes | GeoJSON `Point` `[lon, lat]` |
| `activeOrderId` | `ObjectId \| Null` | No | `null` when idle |
| `ratingAvg` | `Double` | Yes | `0.0` – `5.0` (computed) |
| `ratingCount` | `Int32` | Yes | `>= 0` (computed) |
| `updatedAt` | `Date` | Yes | Last GPS ping timestamp |

**Operations served:** Op #3 (update GPS & status, 30/s), Op #6 (find nearby available couriers).  
**Planned indexes:** `_id` (default, Op #3); `{ status: 1, currentLocation: "2dsphere" }` (compound geo index for Op #6).  
**Growth check:** Fixed-size document (~600 bytes) with **zero arrays**. GPS pings overwrite `currentLocation` in place instead of appending history.

Sample document (`data/samples/couriers.json`):
```json
{
  "_id": { "$oid": "676d1a300000000000000001" },
  "fullName": "Daniyar Tolegenov",
  "phone": "+7-705-319-4482",
  "vehicleType": "scooter",
  "status": "busy",
  "currentLocation": { "type": "Point", "coordinates": [71.4141, 51.0932] },
  "activeOrderId": { "$oid": "676d1a400000000000000001" },
  "ratingAvg": 4.9,
  "ratingCount": 412,
  "updatedAt": { "$date": "2026-12-26T12:14:52Z" }
}
```

### 3.4 Collection: `orders`

The core high-volume transactional collection (~450,000 docs/year).

| Field | BSON Type | Required | Allowed Values / Range |
|---|---|---:|---|
| `_id` | `ObjectId` | Yes | Unique auto-generated ID |
| `restaurant` | `Object` | Yes | `{ _id: ObjectId, name: String, phone: String }` |
| `customer` | `Object` | Yes | `{ _id: ObjectId, name: String, phone: String }` |
| `courier` | `Object \| Null` | No | `{ _id, name, phone }` or `null` before dispatch |
| `status` | `String` | Yes | `"placed"`, `"confirmed"`, `"preparing"`, `"picked_up"`, `"delivered"`, `"cancelled"` |
| `deliveryAddress` | `Object` | Yes | Snapshot `{ label, street, city, apt, location }` |
| `items` | `Array<Object>` | Yes | 1–50 items (`{ itemId, name, unitPriceKzt, quantity, lineTotalKzt }`) |
| `subtotalKzt` | `Int32` | Yes | `>= 100` (computed sum of `lineTotalKzt`) |
| `deliveryFeeKzt` | `Int32` | Yes | `>= 0` |
| `totalKzt` | `Int32` | Yes | `subtotalKzt + deliveryFeeKzt` (computed) |
| `statusHistory` | `Array<Object>` | Yes | Max 6 entries (`{ status: String, at: Date }`) |
| `placedAt` | `Date` | Yes | Order creation timestamp (UTC) |

**Operations served:** Op #1 (view active order, 120/s), Op #4 (place order), Op #5 (update status), Op #7 (customer order history), Op #8 (daily restaurant summary).  
**Planned indexes:** `_id` (default, Op #1 & Op #5); `{ "customer._id": 1, placedAt: -1 }` (Op #7); `{ "restaurant._id": 1, placedAt: -1 }` (Op #8).  
**Growth check:** `items[]` is capped at **50 items** per order; `statusHistory[]` can contain at most **6 lifecycle states**. Even a maximum-size order stays under ~10 KB (0.06% of 16 MB). Unbounded growth occurs *across* documents (one doc per order), never *inside* a single document.

Sample document (`data/samples/orders.json`):
```json
{
  "_id": { "$oid": "676d1a400000000000000001" },
  "restaurant": { "_id": { "$oid": "676d1a100000000000000001" }, "name": "Qaimaq Kitchen", "phone": "+7-7172-554-120" },
  "customer": { "_id": { "$oid": "676d1a200000000000000001" }, "name": "Aruzhan Serikova", "phone": "+7-701-842-1930" },
  "courier": { "_id": { "$oid": "676d1a300000000000000001" }, "name": "Daniyar Tolegenov", "phone": "+7-705-319-4482" },
  "status": "picked_up",
  "deliveryAddress": {
    "label": "Home",
    "street": "Kabanbay Batyr Ave 42",
    "city": "Astana",
    "apt": "Apt 68",
    "location": { "type": "Point", "coordinates": [71.4092, 51.0958] }
  },
  "items": [
    { "itemId": { "$oid": "676d1a100000000000000101" }, "name": "Classic Beshbarmak", "unitPriceKzt": 4800, "quantity": 1, "lineTotalKzt": 4800 },
    { "itemId": { "$oid": "676d1a100000000000000102" }, "name": "Baursak Basket (8 pcs)", "unitPriceKzt": 1400, "quantity": 2, "lineTotalKzt": 2800 }
  ],
  "subtotalKzt": 7600,
  "deliveryFeeKzt": 700,
  "totalKzt": 8300,
  "statusHistory": [
    { "status": "placed", "at": { "$date": "2026-12-26T12:01:10Z" } },
    { "status": "confirmed", "at": { "$date": "2026-12-26T12:02:05Z" } },
    { "status": "preparing", "at": { "$date": "2026-12-26T12:03:40Z" } },
    { "status": "picked_up", "at": { "$date": "2026-12-26T12:14:20Z" } }
  ],
  "placedAt": { "$date": "2026-12-26T12:01:10Z" }
}
```

---

## Step 4. Apply Design Patterns

### Pattern 1: Extended Reference Pattern (in `orders`)

**Problem:** Operation #1 (view active order) runs **120 times/sec at peak** and must display the restaurant name/phone, customer name/phone, and courier name/phone. Storing only raw `ObjectId` references would force **three `$lookup` joins** on the hottest read path in the entire system.

**Before:**
```json
{
  "_id": { "$oid": "676d1a400000000000000001" },
  "restaurantId": { "$oid": "676d1a100000000000000001" },
  "customerId":   { "$oid": "676d1a200000000000000001" },
  "courierId":    { "$oid": "676d1a300000000000000001" },
  "status": "picked_up"
}
```

**After:**
```json
{
  "_id": { "$oid": "676d1a400000000000000001" },
  "restaurant": { "_id": { "$oid": "676d1a100000000000000001" }, "name": "Qaimaq Kitchen", "phone": "+7-7172-554-120" },
  "customer":   { "_id": { "$oid": "676d1a200000000000000001" }, "name": "Aruzhan Serikova", "phone": "+7-701-842-1930" },
  "courier":    { "_id": { "$oid": "676d1a300000000000000001" }, "name": "Daniyar Tolegenov", "phone": "+7-705-319-4482" },
  "status": "picked_up"
}
```

- **Operation improved:** Op #1 (120/s) becomes a single-document `findOne()` with **zero `$lookup`s**. Op #7 (customer history) also avoids joining `restaurants`.
- **Cost accepted:** Duplicated `name` and `phone` strings (~150 bytes per order). On the rare occasion a restaurant renames itself or changes its phone, we run a background `updateMany()` on active orders (historical delivered orders can keep the old snapshot).

### Pattern 2: Computed Pattern (in `restaurants` and `orders`)

**Problem:** Op #2 (browse restaurant, 80/s) displays `ratingAvg` and `ratingCount`. Op #1 (view order, 120/s) and Op #8 (daily revenue, 200/day) need `subtotalKzt` and `totalKzt`. Recomputing averages and sums from raw items/reviews on every read wastes CPU and I/O.

**Before (in `restaurants`):**
```json
{
  "_id": { "$oid": "676d1a100000000000000001" },
  "name": "Qaimaq Kitchen",
  "menuItems": [ "..." ]
  // ratingAvg calculated on every read via aggregation
}
```

**After (in `restaurants`):**
```json
{
  "_id": { "$oid": "676d1a100000000000000001" },
  "name": "Qaimaq Kitchen",
  "ratingAvg": 4.7,
  "ratingCount": 318,
  "menuItems": [ "..." ]
}
```

- **Operations improved:** Op #2 reads `ratingAvg` / `ratingCount` directly in 1 lookup; Op #1 reads pre-computed `totalKzt` directly; Op #8 simply runs `$sum: "$totalKzt"` instead of unwinding `items[]`.
- **Cost accepted:** Small extra write logic when placing an order (compute totals once) or submitting a rating (atomically update `ratingCount` and `ratingAvg`).

*(Note: The `items[]` array inside `orders` also acts as an embedded historical snapshot so menu edits never corrupt past invoices.)*

---

## Step 5. Evaluate the Model

### Queries for the Top 3 Operations

**Operation #1 — View an active order (read, 120/s, < 50 ms):** Single-document read on `orders`, zero `$lookup`s.
```javascript
db.orders.findOne(
  { _id: ObjectId("676d1a400000000000000001") },
  {
    status: 1,
    restaurant: 1,
    courier: 1,
    items: 1,
    subtotalKzt: 1,
    deliveryFeeKzt: 1,
    totalKzt: 1,
    deliveryAddress: 1,
    statusHistory: 1
  }
);
```

**Operation #2 — Browse a restaurant page with its menu (read, 80/s, < 100 ms):** Single-document read on `restaurants`.
```javascript
db.restaurants.findOne(
  { _id: ObjectId("676d1a100000000000000001"), isOpen: true },
  {
    name: 1,
    cuisineType: 1,
    phone: 1,
    address: 1,
    workingHours: 1,
    ratingAvg: 1,
    ratingCount: 1,
    menuItems: 1
  }
);
```

**Operation #3 — Update courier GPS location and status (write, 30/s, fresh data):** Single-document in-place update on `couriers`.
```javascript
db.couriers.updateOne(
  { _id: ObjectId("676d1a300000000000000001") },
  {
    $set: {
      currentLocation: { type: "Point", coordinates: [71.4141, 51.0932] },
      status: "busy",
      updatedAt: new Date("2026-12-26T12:14:52Z")
    }
  }
);
```

All three hottest operations execute against **one document in one collection** using `_id` lookup—ideal for peak throughput.

### Critical Evaluation & Relational Comparison

In a normalized relational (SQL) database, these 5 ERD entities would become **6 tables**: `restaurants`, `menu_items`, `customers`, `couriers`, `orders`, and an `order_items` join table (plus likely a separate `customer_addresses` table → 7 tables). Rendering the active order screen (Op #1) would require joining `orders` with `restaurants`, `customers`, `couriers`, and `order_items`.

In our MongoDB CRD, **4 collections** suffice:
- `menu_items` was merged into `restaurants.menuItems[]` (bounded, read together).
- `order_items` was merged into `orders.items[]` (snapshot, read together).
- `orders`, `customers`, `restaurants`, and `couriers` remain separate collections because `orders` is unbounded and `couriers` updates constantly.

| Advantages Gained | Costs Accepted |
|---|---|
| Single-document reads for Op #1 (120/s) and Op #2 (80/s) — zero joins | Duplicated `name` and `phone` inside `orders` (Extended Reference) |
| Atomic updates on an order (`status` + `statusHistory[]`) and on courier GPS | Updating a restaurant's name/phone requires syncing active orders |
| Historical prices are naturally preserved inside `orders.items[]` | Slightly weaker cross-collection consistency (e.g., `courier.activeOrderId` vs `orders.courier`) unless wrapped in a multi-document transaction |

**Approach chosen (from the talk):** **"A bit of both" (balanced hybrid model).**  
We did not take the *purely simple* fully normalized approach (which would force 3–4 joins on our 120/s order read), nor did we take the *most performant* extreme (which would over-denormalize full order summaries into `customers` and `restaurants` and add heavy write amplification). A balanced hybrid keeps the schema simple (4 clean collections, 2 classic patterns), protects document sizes from unbounded growth, and comfortably handles Astana city-scale traffic (~450k orders/year).

---

## AI Usage

- **AI tools used:** Antigravity (AI coding/writing assistant).
- **What it was used for:** Drafting the structured report outline, generating SVG source code for the conceptual ERD and MongoDB CRD diagrams, formatting the sample Extended JSON documents, validating JSON cross-references and totals with Python, and compiling the PDF.
- **What I reviewed / changed:** *[Student note: before submitting, review every estimate, rename the PDF to `A3_LastName_FirstName_Group.pdf`, replace `[LastName FirstName]` / `[Group]` / GitHub URL on the title page, and describe any edits you made to the numbers, schema fields, or diagrams so this section accurately reflects your own contribution.]*
# Assignment-3-AITU-NoSQL
