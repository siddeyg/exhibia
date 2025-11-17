# Exhibia - Penny Auction Platform
## Project Overview Documentation

**Version:** 1.0
**Last Updated:** 2025-11-17
**Project Type:** Web-based Penny Auction Platform
**Status:** Production (with Critical Security Issues - See Security Audit)

---

## Table of Contents

1. [Introduction](#introduction)
2. [What is a Penny Auction?](#what-is-a-penny-auction)
3. [Business Model](#business-model)
4. [Key Features](#key-features)
5. [Technology Stack](#technology-stack)
6. [System Requirements](#system-requirements)
7. [Project Structure](#project-structure)
8. [Core Modules](#core-modules)

---

## Introduction

**Exhibia** is a comprehensive penny auction platform that enables businesses to operate gamified e-commerce websites where users compete in real-time auctions to win products at significantly discounted prices. The platform combines auction mechanics, real-time bidding, payment processing, and extensive user management into a complete turnkey solution.

This is a commercial software package (formerly "Penny Auction Soft") that has been customized and branded as "Exhibia". It provides a full-featured auction website with admin panel, user management, multiple auction types, payment gateway integration, and real-time bidding capabilities.

---

## What is a Penny Auction?

A penny auction (also known as a bidding fee auction) is an auction where:

1. **Bids Cost Money**: Each bid placed costs the user a fee (e.g., $0.60 per bid)
2. **Price Increases Minimally**: Each bid increases the auction price by only $0.01
3. **Timer Extension**: Each bid extends the auction countdown timer
4. **Winner Takes All**: The last bidder when the timer reaches zero wins the item
5. **Non-Refundable Bids**: All bids are lost except for the winner

**Example:**
- iPad worth $500 available
- User buys 100 bids for $60
- Auction ends at $5.23 (523 bids placed total)
- Winner pays: $60 (for bids) + $5.23 (final price) = $65.23 for a $500 iPad
- Site revenue: 523 bids × $0.60 = $313.80 minus product cost

---

## Business Model

### Revenue Streams

1. **Bid Pack Sales** (Primary Revenue)
   - Users purchase bids in packages (e.g., 50, 100, 500 bids)
   - Each bid costs $0.50-$1.00 depending on package
   - Bids are non-refundable and site keeps revenue from all bids

2. **Buy It Now**
   - Losers can purchase the product at retail price
   - Applied bids may discount the purchase price

3. **Membership Fees** (Optional)
   - Premium memberships with benefits
   - User level system with privileges

4. **Advertising Revenue**
   - Ad placement system built-in
   - Banner management

### Cost Structure

1. Product costs (wholesale prices)
2. Hosting and infrastructure
3. Payment processing fees
4. Marketing and user acquisition
5. Customer support

---

## Key Features

### Auction Types

The platform supports 8 different auction types:

1. **Standard Penny Auctions**
   - Classic penny auction mechanics
   - Each bid raises price by $0.01
   - Timer reset with each bid

2. **Reverse Auctions**
   - Price decreases instead of increases
   - First to bid at target price wins

3. **Unique Bid Auctions**
   - Lowest unique bid wins
   - Strategic bidding required

4. **Seat Auctions**
   - Limited number of participants
   - Registration required to bid

5. **Silent Auctions**
   - Bids are hidden from other users
   - Highest bidder at end wins

6. **Cash Auctions**
   - Win cash prizes instead of products
   - Popular for user engagement

7. **Beginner Auctions**
   - Restricted to new users only
   - Helps new users learn the system

8. **Locked Auctions**
   - Time-based or price-based unlocking
   - Creates anticipation and engagement

### Bidding System Features

- **Real-time Bidding**: WebSocket-based instant updates
- **Auto-Bidder (Bid Butler)**: Automated bidding agent
- **Bid History**: Complete audit trail
- **Multi-Bid Prevention**: Security against bid spam
- **Bid Packs**: Purchase bids in packages with discounts
- **Free Bids**: Promotional bid system
- **Watchlist**: Users can track favorite auctions

### User Management

- Complete registration and authentication system
- User profiles with avatars and statistics
- Credit/bid account management
- Transaction history
- Referral/affiliate system
- User levels and permissions (Beginner, Regular, VIP, etc.)
- Social login (Google, Facebook, Twitter)
- Email verification
- Password recovery

### E-commerce Features

- Product catalog management
- Category system with unlimited nesting
- Shopping cart
- Voucher/coupon system
- Multiple shipping options
- Tax calculation
- Inventory management
- Product reviews and ratings

### Admin Panel

Comprehensive backend administration system:

- **Auction Management**: Create, edit, pause, delete auctions
- **User Management**: View, edit, ban, credit users
- **Financial Reports**:
  - Profit & Loss reports
  - Per-hour revenue analysis
  - Product-wise performance
  - Auction-wise statistics
  - User spending reports
- **Bid Pack Management**: Create and manage bid packages
- **Email System**: Template editor and newsletter
- **Site Settings**: Complete configuration control
- **Category Management**: Organize products
- **Payment Configuration**: Setup payment gateways
- **Language Management**: Multi-language support
- **Design Suite**: Customize appearance
- **Add-on Management**: Enable/disable 53+ modules

### Communication Features

- **Forum System**: Community discussions
- **Live Chat**: CometChat integration for real-time messaging
- **Email Notifications**: Automated auction updates
- **Newsletter System**: Mass email campaigns
- **Webmail**: Roundcube integration
- **SMS Notifications**: ClickaTell integration

### Payment Gateways

Integrated payment processors:

1. **PayPal** - Complete SDK integration
2. **Authorize.net** - Credit card processing
3. **CCAvenue** - Indian payment gateway
4. Additional gateway support via modular system

### Additional Features

- **FAQ System**: Knowledge base
- **Testimonials**: User reviews
- **News/Blog**: Content management
- **Games Integration**: Bingo, Chess
- **Advertisement Management**: Banner system
- **Analytics**: Google Analytics integration
- **IP Banning**: Security feature
- **OpenInviter**: Email contact import
- **Backup System**: Database backup tools

---

## Technology Stack

### Backend Technologies

| Component | Technology | Version |
|-----------|-----------|---------|
| **Language** | PHP | 5.3+ |
| **Database** | MySQL | 5.x+ |
| **Real-time Server** | Node.js | 8.x+ |
| **Web Server** | Apache / NGINX | 2.x |
| **Database API** | mysql_* (deprecated) | Legacy |

### Frontend Technologies

| Component | Technology | Version |
|-----------|-----------|---------|
| **JavaScript Library** | jQuery | 1.9.1 |
| **UI Framework** | jQuery UI | 1.10.3 |
| **Real-time Communication** | Socket.io | Client library |
| **AJAX** | Native + jQuery | - |
| **Rich Text Editor** | CKEditor | 4.x |

### Key Libraries & Frameworks

**PHP Libraries:**
- PHPExcel - Spreadsheet operations
- Custom ORM layer (lightweight)
- Custom template engine

**JavaScript Plugins:**
- jQuery Marquee
- jQuery qTip
- jQuery jScrollPane
- jQuery Content Carousel
- jQuery Cycle
- jQuery ColorBox
- jQuery Cookie
- jQuery Timer

**Node.js Packages:**
- socket.io - WebSocket communication
- mysql - Database access
- forever - Process management
- db - Database utilities

### Third-Party Integrations

- **CometChat**: Real-time chat platform (commercial license required)
- **Roundcube**: Webmail client
- **OpenInviter**: Email contact importer
- **Google Analytics**: Website analytics
- **Social APIs**: Facebook, Twitter, Google OAuth

---

## System Requirements

### Server Requirements

**Minimum:**
- PHP 5.3 or higher (PHP 7.0+ recommended with mysqli migration)
- MySQL 5.5 or higher
- Apache 2.2+ with mod_rewrite OR NGINX 1.x
- Node.js 8.x or higher
- 512 MB RAM
- 1 GB disk space
- Shell/SSH access for cron jobs

**Recommended:**
- PHP 7.4+ (requires code migration from deprecated mysql_*)
- MySQL 5.7+ or MariaDB 10.x
- Apache 2.4+ OR NGINX 1.18+
- Node.js 14.x LTS or higher
- 2 GB RAM minimum
- 5 GB disk space
- Redis for session storage (optional)
- SSL certificate (required for payment processing)

### PHP Extensions Required

```
- mysql (or mysqli for PHP 7+)
- gd (image processing)
- mbstring (multi-byte string support)
- curl (API communication)
- json (data exchange)
- session (user sessions)
- xml (data parsing)
- zip (backup functionality)
- shmop (shared memory - for auction caching)
- iconv (character encoding)
- openssl (secure communications)
```

### Server Configuration

**Apache Requirements:**
- mod_rewrite enabled
- .htaccess support (AllowOverride All)
- PHP running as Apache module or FPM

**NGINX Configuration:**
- URL rewriting rules (migration guide included)
- PHP-FPM integration
- Proper location blocks for static files

**File Permissions:**
```
/uploads/          - 755 (writable)
/cache/            - 755 (writable)
/update_results.json - 666 (writable)
/config/           - 755 (readable)
```

### Port Requirements

- **80/443**: HTTP/HTTPS web traffic
- **8080**: Node.js WebSocket server (configurable)
- **3306**: MySQL database (localhost only recommended)

---

## Project Structure

```
/home/user/exhibia/
│
├── config/                     # Configuration files
│   ├── config.inc.php         # Main configuration (DB, site settings)
│   └── connect.php            # Database connection initialization
│
├── backendadmin/              # Admin Panel (Complete Management System)
│   ├── index.php              # Admin dashboard
│   ├── addauction.php         # Auction creation interface
│   ├── sitesetting.php        # System configuration
│   ├── manage_members.php     # User management
│   ├── reports/               # Financial and usage reports
│   └── [200+ admin files]
│
├── include/                   # Templates and Core Modules
│   ├── exhibia/              # Default template files
│   │   ├── header.php        # Site header
│   │   ├── footer.php        # Site footer
│   │   ├── index.php         # Homepage template
│   │   └── [template files]
│   ├── addons/               # 53+ Plugin Modules
│   │   ├── bingo/            # Bingo game integration
│   │   ├── chat/             # Chat system
│   │   ├── emailer/          # Email campaigns
│   │   ├── uploader/         # File upload system
│   │   └── [50+ more addons]
│   └── cms_pages/            # CMS content pages
│
├── common/                    # Shared Classes and Utilities
│   ├── auction.php           # Auction data model
│   ├── bidaccount.php        # Bid account management
│   ├── sitesetting.php       # Site settings class
│   └── [utility classes]
│
├── Functions/                 # Business Logic Functions
│   ├── chkInput.php          # Input sanitization
│   ├── sendMail.php          # Email functions
│   ├── userDetails.php       # User data retrieval
│   └── [65+ function files]
│
├── Functions_s/               # Secondary function set
├── Menu_Functions/            # Navigation menu handlers
│
├── css/                       # Stylesheets
│   ├── style.css             # Main stylesheet
│   ├── mobile.css            # Mobile responsive styles
│   └── [template-specific CSS]
│
├── js/                        # JavaScript Libraries
│   ├── jquery-1.9.1.min.js   # jQuery core
│   ├── socket.io/            # WebSocket client
│   ├── ckeditor/             # Rich text editor
│   └── [various plugins]
│
├── images/                    # Static Images
│   ├── icons/                # UI icons
│   ├── logos/                # Site branding
│   └── [image assets]
│
├── uploads/                   # User-uploaded Content
│   ├── products/             # Product images
│   ├── avatars/              # User profile pictures
│   └── [user content]
│
├── paypal/                    # PayPal Integration
│   ├── sdk/                  # PayPal PHP SDK
│   └── process.php           # Payment processor
│
├── authorize/                 # Authorize.net Integration
│   └── authnet.php           # Payment processor
│
├── ccavenue/                  # CCAvenue Integration
│   └── [payment files]
│
├── cometchat/                 # Real-time Chat System
│   └── [CometChat files - commercial license]
│
├── google_login/              # Google OAuth
│   └── login.php             # OAuth handler
│
├── roundcube/                 # Webmail Client
│   └── [Roundcube installation]
│
├── installer/                 # Installation Wizard
│   └── installer.php         # Setup script
│
├── node_modules/              # Node.js Dependencies
│   ├── socket.io/            # WebSocket server
│   ├── mysql/                # MySQL client for Node
│   └── [npm packages]
│
├── data/                      # Data Access Layer
│   ├── bidder.php            # Bidder operations
│   ├── winner.php            # Winner management
│   └── [data classes]
│
├── modules/                   # Payment Gateway Modules
│   └── gateways/             # Gateway integrations
│
├── Core Application Files (Root Directory)
│   ├── index.php             # Homepage entry point
│   ├── viewproduct.php       # Auction detail page
│   ├── getbid.php            # Bid placement handler (CRITICAL)
│   ├── registration.php      # User registration
│   ├── login.php             # User authentication
│   ├── myaccount.php         # User dashboard
│   ├── buybids.php           # Purchase bid packs
│   ├── payment.php           # Payment processing
│   ├── wonauctions.php       # Won auctions display
│   ├── buyitnow.php          # Buy It Now handler
│   ├── functions.php         # Global function loader
│   ├── functions_s.php       # Secondary functions loader
│   ├── page_headers.php      # HTML head section
│   ├── session.php           # Session management
│   └── [100+ application files]
│
├── Background Processes
│   ├── server.js             # Node.js WebSocket server
│   ├── update_records.php    # Auction timer updater (cron)
│   ├── update_butler.php     # Auto-bidder processor (cron)
│   ├── cron.sh               # Cron job scheduler
│   └── update_results.json   # Real-time auction cache
│
├── Configuration Files
│   ├── .htaccess             # Apache URL rewriting & security
│   ├── package.json          # Node.js dependencies
│   └── nginx.conf.txt        # NGINX migration guide
│
└── Documentation (To be created)
    └── docs/                 # Project documentation
