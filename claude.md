# Exhibia - Penny Auction Platform

## Quick Project Overview for Claude AI

**Project Type:** Web-based Penny Auction Platform
**Primary Language:** PHP (5.3+)
**Real-time Component:** Node.js + Socket.io
**Database:** MySQL
**Status:** ⚠️ CRITICAL SECURITY ISSUES - Not production-ready

---

## What is This Project?

Exhibia is a commercial penny auction platform where users:
1. Purchase "bids" in packages (e.g., 100 bids for $60)
2. Use bids to compete in real-time auctions
3. Each bid costs money and increases auction price by $0.01
4. Each bid extends the auction timer
5. Last bidder when timer reaches zero wins the product

**Business Model:** The site profits from all bids placed, not just the winning bid.

---

## Project Structure

```
/home/user/exhibia/
├── config/              # Database configuration
├── backendadmin/        # Admin panel (200+ files)
├── include/
│   ├── exhibia/        # Template files
│   └── addons/         # 53+ plugin modules
├── common/             # Data models
├── Functions/          # Business logic (65+ functions)
├── docs/               # Documentation (newly created)
├── js/                 # jQuery and Socket.io client
├── uploads/            # User-uploaded files
├── paypal/             # Payment gateway
├── cometchat/          # Real-time chat
├── server.js           # Node.js WebSocket server
├── getbid.php          # CRITICAL: Bid placement handler
├── payment.php         # Payment processing
├── login.php           # User authentication
└── index.php           # Homepage

Key Files:
- getbid.php          # Handles all bid placements (SQL injection vulnerable)
- server.js           # WebSocket server for real-time updates
- update_records.php  # Cron job for auction timers
- config/config.inc.php  # Main configuration (has hardcoded DB password!)
```

---

## Critical Security Issues (50+ Vulnerabilities)

### ⚠️ DO NOT DEPLOY TO PRODUCTION WITHOUT FIXES

**Critical Vulnerabilities:**
1. **SQL Injection** - Throughout entire codebase (especially getbid.php)
2. **Authentication Bypass** - Admin panel can be accessed without valid credentials
3. **Plaintext Passwords** - All passwords stored without hashing
4. **Arbitrary File Upload** - Can upload PHP shells
5. **Path Traversal** - payment.php allows arbitrary file inclusion
6. **No CSRF Protection** - All forms vulnerable to CSRF attacks
7. **Deprecated mysql_* functions** - Won't work on PHP 7.0+
8. **Race Conditions** - Bidding system allows free bids via concurrent requests
9. **XSS Vulnerabilities** - Reflected XSS in multiple files
10. **Hardcoded Credentials** - Database password in source code

**Full Audit:** See `docs/03-SECURITY-AUDIT.md`
**Security Patches:** See `docs/SECURITY-PATCHES.md`

---

## Technology Stack

### Backend
- **PHP 5.3+** (legacy code, needs upgrade to 7.4+)
- **MySQL 5.x+** using deprecated `mysql_*` functions
- **Node.js** for WebSocket server (port 8080)

### Frontend
- **jQuery 1.9.1**
- **Socket.io** for real-time updates
- **CKEditor** for rich text editing
- Various jQuery plugins

### Third-Party
- **PayPal SDK** - Payment processing
- **Authorize.net** - Credit card processing
- **CometChat** - Real-time chat (commercial license)
- **Roundcube** - Webmail client

---

## Key Features

**Auction Types:** Standard penny, reverse, unique bid, seat, silent, cash, beginner, locked

**User Features:**
- Registration and authentication
- Bid pack purchases
- Real-time bidding
- Auto-bidder (Bid Butler)
- Watchlist
- Won auctions management
- Buy It Now

**Admin Features:**
- Complete auction management
- User management
- Financial reports (P&L, per-hour, product-wise)
- Email campaigns
- Site configuration
- 53+ addon modules

**Payment Gateways:**
- PayPal
- Authorize.net
- CCAvenue

---

## How It Works

### Bidding Flow

```
User clicks "Bid" button
    ↓
AJAX → getbid.php
    ↓
Verify user has bids
    ↓
Deduct 1 bid from user account
    ↓
Increase auction price by $0.01
    ↓
Extend timer by 10 seconds
    ↓
Update current winner
    ↓
Save to database
    ↓
Update shared memory cache
    ↓
Node.js server reads update
    ↓
Broadcast via Socket.io
    ↓
All connected browsers update in real-time
```

### Real-time Updates

- **Node.js server** (server.js) runs on port 8080
- Polls database every 1 second for changes
- Broadcasts updates to all connected clients via Socket.io
- Clients update UI without page refresh

### Background Jobs (Cron)

- `update_records.php` - Updates auction timers (every 5 seconds)
- `update_butler.php` - Processes auto-bidder requests (every 5 seconds)

---

## Common Tasks

### If You Need To...

**Understand the bidding logic:**
- Read: `getbid.php` (main bid handler)
- Read: `Functions/bidAccount.php` (bid balance management)
- Read: `common/auction.php` (auction data model)

**Fix security vulnerabilities:**
- Start with: `docs/SECURITY-PATCHES.md`
- Critical files to patch: `getbid.php`, `login.php`, `session.php`, `payment.php`
- Apply database abstraction layer first (Patch 001)
- Then implement password hashing (Patch 002)

**Add a new feature:**
- Create addon in `/include/addons/yourfeature/`
- Add functions in `/Functions/yourfeature.php`
- Template files go in `/include/exhibia/`
- Admin interface in `/backendadmin/`

**Debug issues:**
- Enable errors: `ini_set('display_errors', 1);`
- Check logs: `/var/log/apache2/exhibia_error.log`
- Database queries: Add `echo` statements or use `error_log()`
- Real-time issues: Check Node.js logs and `update_results.json`

**Migrate to modern PHP:**
1. Replace all `mysql_*` calls with mysqli prepared statements
2. Use `docs/SECURITY-PATCHES.md` Patch 001 (Database Abstraction Layer)
3. Test thoroughly - 1000+ mysql_* calls to replace
4. Update to PHP 7.4+

---

## Important Files to Know

### Core Application Files

| File | Purpose | Security Risk |
|------|---------|---------------|
| `getbid.php` | Bid placement handler | CRITICAL - SQL injection |
| `login.php` | User authentication | CRITICAL - SQL injection |
| `session.php` | Admin auth check | CRITICAL - Auth bypass |
| `payment.php` | Payment processing | CRITICAL - Path traversal |
| `registration.php` | User signup | HIGH - SQL injection |
| `config/config.inc.php` | Main configuration | CRITICAL - Hardcoded password |
| `server.js` | WebSocket server | MEDIUM - DB credentials |
| `functions.php` | Global function loader | LOW |
| `page_headers.php` | HTML head section | LOW |

### Data Models (common/)

- `auction.php` - Auction operations
- `bidaccount.php` - Bid balance
- `sitesetting.php` - Configuration
- `winner.php` - Won auction management

### Functions (Functions/)

- `chkInput.php` - Input sanitization (WEAK - needs replacement)
- `sendMail.php` - Email operations
- `userDetails.php` - User data retrieval
- `auctionDetails.php` - Auction information

---

## Database Schema (Key Tables)

```sql
auction
- id, title, description
- current_price, start_price, retail_price
- time_remaining, status
- current_winner, total_bids
- auction_type, category_id

registration (users)
- id, username, email, password (PLAINTEXT!)
- first_name, last_name
- bid_balance, credits
- status, user_level

bids (bid history)
- id, auction_id, bidder_id
- bid_amount, auction_price_at_bid
- created_at, ip_address

bidaccount (bid transactions)
- id, regid (user_id), auction_id
- bid_type (paid/free)
- amount, transaction_type
- created_at

bidpacks (bid packages for sale)
- id, name, number_of_bids
- price, discount_percentage
- status

sitesetting (configuration)
- name, value
- category, description
```

---

## Environment Setup

### Prerequisites
```bash
# Required
- PHP 5.3+ (7.4+ recommended after migration)
- MySQL 5.7+
- Node.js 14.x+
- Apache or NGINX

# PHP Extensions
- mysqli (or mysql for PHP < 7.0)
- gd, mbstring, curl, json
- session, xml, zip
- shmop (for shared memory cache)
```

### Quick Start
```bash
# 1. Database setup
mysql -u root -p
CREATE DATABASE exhibia;
CREATE USER 'exhibia_user'@'localhost' IDENTIFIED BY 'password';
GRANT SELECT, INSERT, UPDATE, DELETE ON exhibia.* TO 'exhibia_user'@'localhost';

# 2. Configure
nano config/config.inc.php
# Update: $DBSERVER, $DATABASENAME, $USERNAME, $PASSWORD, $SITE_URL

# 3. Install Node.js dependencies
cd /var/www/html/exhibia
npm install

# 4. Start WebSocket server
node server.js
# OR: forever start server.js

# 5. Set up cron jobs
crontab -e
# Add: * * * * * cd /var/www/html/exhibia && php update_records.php
```

---

## Known Issues

### Critical Issues
1. **SQL Injection everywhere** - Use prepared statements
2. **Plaintext passwords** - Implement password_hash()
3. **No CSRF protection** - Add tokens to all forms
4. **mysql_* deprecated** - Migrate to mysqli/PDO
5. **Weak input sanitization** - chkInput() is bypassable
6. **Race conditions in bidding** - Add row locking
7. **Hardcoded DB password** - Move to environment variables

### Code Quality Issues
1. Mixed coding standards (procedural + OOP)
2. No PSR compliance
3. No dependency injection
4. Global variables everywhere
5. No unit tests
6. Poor error handling
7. Minimal code documentation

---

## Development Guidelines

### When Making Changes

1. **ALWAYS use prepared statements** for database queries
2. **NEVER trust user input** - validate everything
3. **ALWAYS escape output** - use htmlspecialchars()
4. **Test in development first** - never edit production directly
5. **Backup before changes** - database and files
6. **Log errors** - don't display to users
7. **Use CSRF tokens** - on all state-changing operations

### Code Style

```php
// Good: Prepared statement
$stmt = $mysqli->prepare("SELECT * FROM auction WHERE id = ?");
$stmt->bind_param("i", $auction_id);
$stmt->execute();
$result = $stmt->get_result();

// Bad: String concatenation (VULNERABLE!)
$query = "SELECT * FROM auction WHERE id = '$auction_id'";
$result = mysql_query($query);

// Good: Password hashing
$hashed = password_hash($password, PASSWORD_ARGON2ID);

// Bad: Plaintext storage (CRITICAL VULNERABILITY!)
$password = $_POST['password'];
mysql_query("INSERT INTO users (password) VALUES ('$password')");

// Good: Output escaping
echo htmlspecialchars($user_input, ENT_QUOTES, 'UTF-8');

// Bad: Direct output (XSS VULNERABLE!)
echo $_GET['message'];
```

---

## Documentation Index

1. **01-PROJECT-OVERVIEW.md** - Complete project overview, features, tech stack
2. **02-ARCHITECTURE.md** - System architecture, design patterns, data flow
3. **03-SECURITY-AUDIT.md** - Detailed security audit (50+ vulnerabilities)
4. **04-INSTALLATION-GUIDE.md** - Step-by-step installation instructions
5. **SECURITY-PATCHES.md** - Ready-to-apply security fixes
6. **README.de.md** - German documentation (2000-word article)

---

## Quick Reference Commands

```bash
# Check for SQL injection vulnerabilities
grep -r "mysql_query.*\$" .

# Find all password storage
grep -r "password.*=" . | grep -i "insert\|update"

# Test database connection
php -r "require 'config/config.inc.php'; echo 'Connected';"

# Check Node.js server status
forever list

# View error logs
tail -f /var/log/apache2/exhibia_error.log

# Backup database
mysqldump -u exhibia_user -p exhibia > backup_$(date +%Y%m%d).sql

# Search for specific function
grep -r "function functionName" .
```

---

## Getting Help

### Documentation
- **Full Documentation:** Check `/docs/` directory
- **Security Audit:** `docs/03-SECURITY-AUDIT.md` (50+ vulnerabilities documented)
- **Security Patches:** `docs/SECURITY-PATCHES.md` (Ready-to-apply fixes)
- **Architecture:** `docs/02-ARCHITECTURE.md` (System design details)

### Understanding the Codebase
- **Start with:** `docs/01-PROJECT-OVERVIEW.md`
- **For security fixes:** `docs/SECURITY-PATCHES.md`
- **For system architecture:** `docs/02-ARCHITECTURE.md`

### Common Questions

**Q: Why is this flagged as insecure?**
A: 50+ critical vulnerabilities including SQL injection, authentication bypass, plaintext passwords, and more. See `docs/03-SECURITY-AUDIT.md`.

**Q: Can I deploy this to production?**
A: NO! Not without applying all security patches first. See `docs/SECURITY-PATCHES.md`.

**Q: How do I fix the SQL injection issues?**
A: Apply Patch 001 (Database Abstraction Layer) from `docs/SECURITY-PATCHES.md`, then update all queries to use prepared statements.

**Q: What's the most critical vulnerability?**
A: Authentication bypass in `session.php` allows complete admin access with a simple GET parameter. Fix immediately.

**Q: Will this work on PHP 7.4+?**
A: No. It uses deprecated `mysql_*` functions. You must migrate to mysqli/PDO first.

---

## Warning

⚠️ **CRITICAL SECURITY WARNING** ⚠️

This application contains **50+ documented security vulnerabilities** including:
- SQL Injection (throughout entire codebase)
- Authentication Bypass (admin panel)
- Plaintext Password Storage
- Arbitrary File Upload (RCE risk)
- Path Traversal
- XSS Vulnerabilities
- No CSRF Protection
- Race Conditions

**DO NOT DEPLOY TO PRODUCTION WITHOUT ADDRESSING CRITICAL VULNERABILITIES**

See `docs/03-SECURITY-AUDIT.md` for complete vulnerability assessment.
See `docs/SECURITY-PATCHES.md` for ready-to-apply security fixes.

---

## Summary for Claude

When working with this codebase:

1. **Always check security implications** - this codebase has critical vulnerabilities
2. **Never execute SQL with string concatenation** - use prepared statements only
3. **Refer to docs/** for detailed information
4. **Critical files:** getbid.php, login.php, session.php, payment.php
5. **Apply security patches** before any production use

This is a legacy PHP application that requires significant security hardening before it can safely handle real users or financial transactions.
