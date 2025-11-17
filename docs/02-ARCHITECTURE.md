# Exhibia Architecture Documentation

**Version:** 1.0
**Last Updated:** 2025-11-17

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Design Patterns](#design-patterns)
3. [Component Architecture](#component-architecture)
4. [Data Flow](#data-flow)
5. [Real-time System](#real-time-system)
6. [Database Schema](#database-schema)
7. [Security Architecture](#security-architecture)
8. [Performance Optimization](#performance-optimization)

---

## Architecture Overview

Exhibia follows a **hybrid MVC-like architecture** with a modular addon system. The application combines traditional PHP server-side rendering with modern real-time WebSocket communication for live auction updates.

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Web Browser                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  HTML/CSS/JS │  │  Socket.io   │  │    jQuery    │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                │                   │                   │
                │ HTTP/HTTPS        │ WebSocket         │ AJAX
                ▼                   ▼                   ▼
┌─────────────────────────────────────────────────────────────┐
│                    Apache/NGINX Web Server                   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              PHP Application Layer                    │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │   │
│  │  │  Templates  │  │  Functions  │  │   Common    │  │   │
│  │  │  (Views)    │  │ (Business)  │  │  (Models)   │  │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  │   │
│  │  ┌─────────────────────────────────────────────────┐ │   │
│  │  │         53+ Addon Modules (Plugins)             │ │   │
│  │  └─────────────────────────────────────────────────┘ │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                │                                       │
                │ MySQL Protocol                        │
                ▼                                       ▼
┌──────────────────────────┐          ┌──────────────────────────┐
│   MySQL Database         │          │  Node.js Server (8080)   │
│  ┌────────────────────┐  │          │  ┌────────────────────┐  │
│  │  auction           │  │          │  │  Socket.io Server  │  │
│  │  registration      │  │◄─────────┤  │  MySQL Client      │  │
│  │  bidaccount        │  │          │  │  Real-time Updates │  │
│  │  sitesetting       │  │          │  └────────────────────┘  │
│  │  [40+ tables]      │  │          └──────────────────────────┘
│  └────────────────────┘  │
└──────────────────────────┘
                │
                ▼
┌──────────────────────────┐
│   Shared Memory Cache    │
│   (Auction Data)         │
└──────────────────────────┘
                │
                ▼
┌──────────────────────────┐
│   Cron Jobs              │
│  - update_records.php    │
│  - update_butler.php     │
└──────────────────────────┘
```

### Layer Responsibilities

**1. Presentation Layer (Frontend)**
- HTML templates in `/include/{template_name}/`
- CSS styling (template-based)
- JavaScript for interactivity
- Socket.io client for real-time updates
- AJAX for asynchronous operations

**2. Application Layer (PHP Backend)**
- Request routing and handling
- Business logic execution
- Template rendering
- Session management
- Database operations
- Addon module loading

**3. Data Layer**
- MySQL database
- Data access classes in `/common/` and `/data/`
- Shared memory cache for high-frequency data
- JSON file cache for real-time updates

**4. Real-time Layer (Node.js)**
- WebSocket server on port 8080
- Broadcasts auction updates to all connected clients
- Reads from MySQL and shared memory
- Independent process from PHP

**5. Background Processing Layer**
- Cron jobs for timer updates
- Auto-bidder processing
- Email queue processing
- Database maintenance

---

## Design Patterns

### 1. Template Pattern

The application uses a template-based architecture where themes can be swapped:

```php
// config/config.inc.php
$template = mysql_fetch_object(mysql_query("select value from sitesetting..."));
$template_name = $template->value;

// index.php
include("include/$template_name/index.php");
```

Templates are self-contained in `/include/{template_name}/` with their own:
- PHP view files
- CSS stylesheets
- Images
- JavaScript (optional)

### 2. Factory Pattern

Used in the OpenInviter addon for creating provider-specific objects:

```php
// include/addons/openinviter/InviterEntryFactory.php
class InviterEntryFactory {
    public static function getInviterEntry($provider) {
        // Returns provider-specific inviter instance
        return new {$provider}Inviter();
    }
}
```

### 3. Singleton-like Pattern

The `Sitesetting` class uses static methods to provide global configuration access:

```php
// common/sitesetting.php
class Sitesetting {
    public static function getValue($key) {
        // Retrieves setting from database/cache
    }

    public static function setValue($key, $value) {
        // Updates setting in database
    }
}

// Usage throughout codebase
$currency = Sitesetting::getValue('Currency');
```

### 4. Observer Pattern (Real-time Updates)

The WebSocket system implements an observer pattern where:
- **Subject**: Auction state (in database/shared memory)
- **Observers**: Connected browser clients via Socket.io
- **Notification**: Real-time price/timer/bid updates

```javascript
// Client-side observer
socket.on('auction_update', function(data) {
    updateAuctionDisplay(data);
});

// Server-side notification (server.js)
io.sockets.emit('auction_update', auctionData);
```

### 5. Front Controller Pattern

`index.php` acts as the front controller:

```php
// Pseudo-code representation
if (file_exists('installer/installer.php')) {
    include('installer/installer.php');
    exit;
}

include('config/config.inc.php');
include('functions.php');
include('session.php');

// Route to appropriate template
include("include/$template_name/index.php");
```

### 6. Data Mapper Pattern

Data classes in `/common/` map database records to objects:

```php
// common/auction.php
class Auction {
    public $id;
    public $title;
    public $current_price;

    public static function findById($id) {
        $result = db_query("SELECT * FROM auction WHERE id = $id");
        return self::mapRow(db_fetch_object($result));
    }

    private static function mapRow($row) {
        $auction = new self();
        $auction->id = $row->id;
        $auction->title = $row->title;
        // ... map other properties
        return $auction;
    }
}
```

---

## Component Architecture

### Core Components

#### 1. Configuration Component

**Location:** `/config/`

**Responsibilities:**
- Database connection management
- Site-wide settings
- Environment configuration
- License validation

**Key Files:**
- `config.inc.php`: Main configuration
- `connect.php`: Database connection initialization

**Configuration Flow:**
```
Application Start
    ↓
Load config.inc.php
    ↓
Read database credentials
    ↓
Connect to MySQL (connect.php)
    ↓
Load site settings from DB
    ↓
Create dynamic variables via $$variable
```

#### 2. Template Component

**Location:** `/include/{template_name}/`

**Responsibilities:**
- HTML structure and layout
- Page-specific rendering
- CSS styling
- Template-specific JavaScript

**Structure:**
```
/include/exhibia/
├── header.php          # Site header (logo, navigation)
├── footer.php          # Site footer (links, copyright)
├── index.php           # Homepage template
├── viewproduct.php     # Product/auction detail page
├── registration.php    # Registration form
├── login.php           # Login form
├── myaccount.php       # User dashboard
├── wonauctions.php     # Won auctions page
├── product_pages/      # Product-specific templates
│   ├── bidding.php    # Bidding interface
│   ├── timer.php      # Auction timer
│   └── ...
└── css/
    └── style.css       # Template stylesheet
```

#### 3. Function Component

**Location:** `/Functions/` and `/Functions_s/`

**Responsibilities:**
- Business logic functions
- Utility functions
- Reusable operations

**Auto-loading Mechanism:**
```php
// functions.php
$functions_dir = opendir("Functions");
while($function_file = readdir($functions_dir)) {
    if(preg_match('/\.php$/', $function_file)) {
        include("Functions/$function_file");
    }
}
```

**Function Categories:**
- `chkInput.php` - Input sanitization
- `sendMail.php` - Email operations
- `userDetails.php` - User data retrieval
- `auctionDetails.php` - Auction information
- `bidAccount.php` - Bid balance management
- `paymentProcessing.php` - Payment handling

#### 4. Addon Component

**Location:** `/include/addons/`

**Responsibilities:**
- Modular feature extensions
- Optional functionality
- Third-party integrations

**Addon Architecture:**
```
/include/addons/{addon_name}/
├── index.php           # Addon entry point
├── functions.php       # Addon-specific functions
├── settings.php        # Configuration interface
├── install.php         # Installation script
└── database.sql        # Database schema
```

**Addon Types:**
1. **Feature Addons**: bingo, chess, games
2. **Integration Addons**: social_login, openinviter, cometchat
3. **Business Addons**: auction_boxes, user_levels, testimonials
4. **Utility Addons**: emailer, uploader, backup

**Addon Loading:**
```php
// functions_s.php
$addons = db_query("SELECT * FROM addons WHERE status = 'active'");
while($addon = db_fetch_object($addons)) {
    if(file_exists("include/addons/{$addon->name}/functions.php")) {
        include("include/addons/{$addon->name}/functions.php");
    }
}
```

#### 5. Data Access Component

**Location:** `/common/` and `/data/`

**Responsibilities:**
- Database abstraction
- Data models
- CRUD operations

**Database Wrapper:**
```php
// Database function wrappers
function db_connect() {
    global $DBSERVER, $DATABASENAME, $USERNAME, $PASSWORD;
    return mysql_connect($DBSERVER, $USERNAME, $PASSWORD);
}

function db_query($query) {
    return mysql_query($query);
}

function db_fetch_array($result) {
    return mysql_fetch_array($result);
}

function db_fetch_object($result) {
    return mysql_fetch_object($result);
}

function db_num_rows($result) {
    return mysql_num_rows($result);
}
```

**Data Classes:**
- `auction.php` - Auction model
- `bidaccount.php` - Bid account model
- `sitesetting.php` - Settings model
- `bidder.php` - Bidder operations
- `winner.php` - Winner management

#### 6. Admin Component

**Location:** `/backendadmin/`

**Responsibilities:**
- Administrative interface
- System management
- Reporting and analytics
- Configuration

**Admin Architecture:**
```
/backendadmin/
├── index.php               # Admin dashboard
├── security.php            # Authentication check
├── password.php            # Login page
├── Auction Management
│   ├── addauction.php      # Create auctions
│   ├── manageauction.php   # List/edit auctions
│   ├── auction_type.php    # Auction type settings
│   └── categories.php      # Category management
├── User Management
│   ├── manage_members.php  # User list/edit
│   ├── user_levels.php     # Permission levels
│   └── banned_users.php    # Ban management
├── Financial
│   ├── bidpacks.php        # Bid package management
│   ├── reports/            # Financial reports
│   │   ├── profit_loss.php
│   │   ├── per_hour.php
│   │   └── product_wise.php
│   └── coupons.php         # Discount management
├── Communication
│   ├── email_templates.php # Email template editor
│   ├── newsletter.php      # Mass email
│   └── notifications.php   # System alerts
├── System
│   ├── sitesetting.php     # Site configuration
│   ├── payment_settings.php# Payment gateways
│   ├── language.php        # Translation management
│   └── addons.php          # Plugin management
└── Design
    ├── design_suite.php    # Visual customization
    └── templates.php       # Template selection
```

---

## Data Flow

### User Bid Placement Flow

```
User clicks "Bid" button
    ↓
JavaScript (AJAX) → /getbid.php
    ↓
getbid.php:
    1. Verify user session
    2. Check if auction is active
    3. Verify user has sufficient bids
    4. Check multi-bid prevention rules
    5. Begin transaction
        a. Deduct bid from user account
        b. Insert bid record
        c. Update auction current_price (+$0.01)
        d. Update auction timer (extend)
        e. Update auction current_winner
        f. Insert transaction record
    6. Commit transaction
    7. Update shared memory cache
    8. Return success JSON
    ↓
JavaScript updates UI
    ↓
Node.js server (background):
    1. Reads updated auction data
    2. Broadcasts via Socket.io
    ↓
All connected clients:
    1. Receive Socket.io event
    2. Update auction display
    3. Update timer
    4. Highlight current winner
```

### Auto-Bidder (Bid Butler) Flow

```
Cron job executes update_butler.php every 5 seconds
    ↓
Load all active auto-bidders:
    - User ID
    - Auction ID
    - Max bids to use
    - Conditions
    ↓
For each auto-bidder:
    1. Check if auction has new bid from another user
    2. Verify user still has bids
    3. Check max bid limit not reached
    4. Calculate optimal bid timing
    5. Place automatic bid via same logic as manual bid
    6. Update auto-bidder status
    ↓
Update shared memory and database
    ↓
Node.js broadcasts updates
    ↓
Clients see automatic bids in real-time
```

### Payment Processing Flow

```
User selects bid pack
    ↓
buybids.php:
    1. Display available bid packs
    2. User selects package
    3. Choose payment method
    ↓
payment.php:
    1. Verify user session
    2. Calculate total (bid pack price + tax - coupons)
    3. Load payment gateway module
    4. Create pending transaction record
    5. Redirect to payment gateway
    ↓
Payment Gateway (PayPal/Authorize.net):
    1. User completes payment
    2. Gateway processes transaction
    3. Callback to site
    ↓
Payment callback handler:
    1. Verify payment signature
    2. Check payment amount matches
    3. Update transaction status
    4. Credit user bid account
    5. Send confirmation email
    6. Redirect user to success page
    ↓
User can now use purchased bids
```

### Real-time Update Flow

```
Database Change (bid placed, auction won, etc.)
    ↓
PHP updates database
    ↓
PHP updates shared memory (shmop)
    ↓
PHP writes to update_results.json
    ↓
Node.js server (polling every 1 second):
    1. Reads update_results.json
    2. Queries database for full data
    3. Reads shared memory for cached data
    4. Formats data for clients
    5. Emits Socket.io event
    ↓
Socket.io broadcasts to all connected clients
    ↓
Client JavaScript (socket.on handler):
    1. Receives data
    2. Updates DOM elements
    3. Triggers animations
    4. Updates timers
```

---

## Real-time System

### Node.js WebSocket Server

**File:** `server.js`

**Architecture:**

```javascript
// Pseudo-code representation
const io = require('socket.io').listen(8080);
const mysql = require('mysql');

// Database connection
const db = mysql.createConnection({
    host: 'localhost',
    user: 'root',
    password: 'Apor90@Ross',
    database: 'exhibia'
});

// Client connection handling
io.sockets.on('connection', function(socket) {
    console.log('Client connected');

    socket.on('disconnect', function() {
        console.log('Client disconnected');
    });

    socket.on('join_auction', function(auction_id) {
        socket.join('auction_' + auction_id);
    });
});

// Polling loop - reads database every second
setInterval(function() {
    // Read update_results.json
    // Query database for changed auctions
    // Broadcast updates to relevant rooms

    io.sockets.to('auction_' + auction_id).emit('auction_update', {
        current_price: price,
        current_winner: winner,
        time_remaining: timer,
        total_bids: bids
    });
}, 1000);
```

**Key Features:**
1. **Room-based Broadcasting**: Clients join rooms per auction
2. **Selective Updates**: Only send data to interested clients
3. **Database Polling**: Reads changes every 1 second
4. **JSON Cache**: Uses file cache for performance
5. **Shared Memory**: Reads high-frequency data from shmop

### Client-side Socket.io Integration

**File:** Various template files

```javascript
// Connect to WebSocket server
var socket = io.connect('http://example.com:8080');

// Join auction room
socket.emit('join_auction', auction_id);

// Listen for updates
socket.on('auction_update', function(data) {
    // Update price
    $('#current_price_' + data.auction_id).text(data.current_price);

    // Update winner
    $('#current_winner_' + data.auction_id).text(data.current_winner);

    // Update timer
    updateTimer(data.auction_id, data.time_remaining);

    // Flash animation
    $('#auction_' + data.auction_id).effect('highlight', {}, 1000);
});

// Listen for auction end
socket.on('auction_ended', function(data) {
    // Display winner
    // Disable bid button
    // Show "Buy It Now" option
});
```

---

## Database Schema

### Key Tables

**1. auction**
```sql
- id (PRIMARY KEY)
- title
- description
- current_price
- start_price
- retail_price
- time_remaining
- auction_type
- status (active, paused, ended)
- winner_id
- total_bids
- category_id
- created_at
- ends_at
```

**2. registration** (Users)
```sql
- id (PRIMARY KEY)
- username
- email
- password (plaintext - SECURITY ISSUE)
- first_name
- last_name
- credits
- status (active, banned, pending)
- user_level
- created_at
```

**3. bidaccount** (Bid Transactions)
```sql
- id (PRIMARY KEY)
- regid (user_id)
- auction_id
- bid_type (paid, free)
- amount
- transaction_type (credit, debit)
- created_at
```

**4. bids** (Bid History)
```sql
- id (PRIMARY KEY)
- auction_id
- bidder_id
- bid_amount
- auction_price_at_bid
- created_at
- ip_address
```

**5. sitesetting** (Configuration)
```sql
- name
- value
- category
- description
```

**6. bidpacks** (Bid Packages)
```sql
- id (PRIMARY KEY)
- name
- number_of_bids
- price
- discount_percentage
- status
```

**7. transactions** (Financial Records)
```sql
- id (PRIMARY KEY)
- user_id
- transaction_type (bid_purchase, auction_win, refund)
- amount
- payment_method
- status (pending, completed, failed)
- created_at
```

### Table Relationships

```
registration (Users)
    ├── 1:N → bidaccount (Bid Balance)
    ├── 1:N → bids (Bid History)
    ├── 1:N → transactions (Payments)
    ├── 1:N → winners (Won Auctions)
    └── 1:N → butler (Auto-bidders)

auction
    ├── N:1 → categories
    ├── 1:N → bids
    ├── 1:1 → winner (registration)
    └── N:1 → auction_type

bidpacks
    └── 1:N → transactions
```

---

## Security Architecture

**(See separate Security Audit document for detailed vulnerabilities)**

### Current Security Measures

1. **Input Sanitization**: `chkInput()` function (weak, blacklist-based)
2. **XSS Filtering**: `htmlspecialchars()` in some outputs
3. **Session Management**: PHP sessions
4. **HTTPS Support**: SSL certificate configurable
5. **IP Banning**: Database-based IP blocking
6. **Admin Authentication**: Password-protected backend

### Critical Security Gaps

1. ❌ No prepared statements (SQL injection vulnerable)
2. ❌ Plaintext password storage
3. ❌ No CSRF protection
4. ❌ Weak file upload validation
5. ❌ Deprecated mysql_* functions
6. ❌ No password hashing
7. ❌ Insufficient authentication checks

---

## Performance Optimization

### Caching Strategies

**1. Shared Memory Cache**
```php
// High-frequency auction data cached in shared memory
$shm_id = shmop_open($key, "c", 0644, $size);
shmop_write($shm_id, serialize($auction_data), 0);
```

**2. JSON File Cache**
```php
// update_results.json - intermediate cache for Node.js
file_put_contents('update_results.json', json_encode($updates));
```

**3. Database Query Optimization**
- Indexed columns on frequently queried fields
- Caching of site settings
- Connection pooling

### Performance Bottlenecks

1. **Polling**: Node.js polls database every second
2. **No CDN**: Static assets served from origin
3. **No Redis**: Session data in MySQL
4. **No Memcached**: Application-level caching missing
5. **Deprecated Functions**: mysql_* slower than mysqli/PDO

### Scalability Considerations

**Current Limitations:**
- Single Node.js server (no clustering)
- Shared memory limited to single server
- No horizontal scaling support
- No load balancing configuration

**Recommended Improvements:**
- Redis for session storage and caching
- CDN for static assets
- Multiple Node.js instances with Socket.io-redis
- Database read replicas
- Separate application and database servers

---

## Conclusion

Exhibia's architecture is functional but shows signs of legacy development practices. The hybrid approach of PHP + Node.js provides real-time capabilities, but security and scalability improvements are critical for production use.

**Strengths:**
- Modular addon system
- Real-time bidding via WebSockets
- Template-based customization
- Comprehensive feature set

**Weaknesses:**
- Critical security vulnerabilities
- Deprecated PHP functions
- No modern framework usage
- Limited scalability
- Poor code organization in some areas

**Modernization Priorities:**
1. Security fixes (highest priority)
2. Migration to mysqli/PDO
3. Implement PSR standards
4. Add proper MVC framework
5. Container orchestration for scaling
