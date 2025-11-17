# Exhibia Security Patches

**Version:** 1.0
**Date:** 2025-11-17
**Status:** Critical Security Fixes

---

## Overview

This document provides ready-to-apply patches for the most critical security vulnerabilities identified in the Exhibia penny auction platform security audit.

**⚠️ CRITICAL:** Apply these patches immediately before deploying to production.

---

## Table of Contents

1. [Patch 001: Database Abstraction Layer (mysqli)](#patch-001-database-abstraction-layer)
2. [Patch 002: Password Hashing Implementation](#patch-002-password-hashing)
3. [Patch 003: Secure Bidding System](#patch-003-secure-bidding-system)
4. [Patch 004: Authentication Security](#patch-004-authentication-security)
5. [Patch 005: CSRF Protection](#patch-005-csrf-protection)
6. [Patch 006: File Upload Security](#patch-006-file-upload-security)
7. [Patch 007: Input Validation](#patch-007-input-validation)
8. [Patch 008: Session Security](#patch-008-session-security)
9. [Patch 009: Environment Configuration](#patch-009-environment-configuration)
10. [Patch 010: Payment Gateway Security](#patch-010-payment-gateway-security)

---

## Patch 001: Database Abstraction Layer

**File to Create:** `/config/database.php`

**Purpose:** Replace deprecated mysql_* functions with secure mysqli prepared statements

```php
<?php
/**
 * Secure Database Abstraction Layer
 * Replaces deprecated mysql_* functions with mysqli
 */

class Database {
    private static $instance = null;
    private $connection;
    private $host;
    private $database;
    private $username;
    private $password;

    private function __construct() {
        // Load configuration from environment variables (more secure)
        $this->host = getenv('DB_HOST') ?: 'localhost';
        $this->database = getenv('DB_NAME') ?: 'exhibia';
        $this->username = getenv('DB_USER') ?: 'exhibia_user';
        $this->password = getenv('DB_PASS') ?: '';

        if (empty($this->password)) {
            throw new Exception('Database password not configured');
        }

        $this->connect();
    }

    public static function getInstance() {
        if (self::$instance === null) {
            self::$instance = new self();
        }
        return self::$instance;
    }

    private function connect() {
        mysqli_report(MYSQLI_REPORT_ERROR | MYSQLI_REPORT_STRICT);

        try {
            $this->connection = new mysqli(
                $this->host,
                $this->username,
                $this->password,
                $this->database
            );

            $this->connection->set_charset('utf8mb4');
        } catch (Exception $e) {
            error_log('Database connection failed: ' . $e->getMessage());
            throw new Exception('Database connection failed');
        }
    }

    public function getConnection() {
        if (!$this->connection || !$this->connection->ping()) {
            $this->connect();
        }
        return $this->connection;
    }

    /**
     * Execute prepared statement with parameters
     *
     * @param string $sql SQL query with ? placeholders
     * @param string $types Parameter types (i=integer, d=double, s=string, b=blob)
     * @param array $params Parameters to bind
     * @return mysqli_result|bool
     */
    public function query($sql, $types = '', $params = []) {
        $conn = $this->getConnection();
        $stmt = $conn->prepare($sql);

        if ($stmt === false) {
            error_log('SQL prepare failed: ' . $conn->error . ' | Query: ' . $sql);
            throw new Exception('Database query failed');
        }

        if (!empty($params)) {
            if (strlen($types) !== count($params)) {
                throw new Exception('Parameter count mismatch');
            }
            $stmt->bind_param($types, ...$params);
        }

        $stmt->execute();

        // For SELECT queries, return result
        $result = $stmt->get_result();
        if ($result instanceof mysqli_result) {
            return $result;
        }

        // For INSERT/UPDATE/DELETE, return statement for affected rows, etc.
        return $stmt;
    }

    /**
     * Fetch single row as associative array
     */
    public function fetchRow($sql, $types = '', $params = []) {
        $result = $this->query($sql, $types, $params);
        if ($result instanceof mysqli_result) {
            return $result->fetch_assoc();
        }
        return null;
    }

    /**
     * Fetch all rows as associative array
     */
    public function fetchAll($sql, $types = '', $params = []) {
        $result = $this->query($sql, $types, $params);
        if ($result instanceof mysqli_result) {
            return $result->fetch_all(MYSQLI_ASSOC);
        }
        return [];
    }

    /**
     * Get last insert ID
     */
    public function getInsertId() {
        return $this->connection->insert_id;
    }

    /**
     * Get affected rows from last query
     */
    public function getAffectedRows() {
        return $this->connection->affected_rows;
    }

    /**
     * Begin transaction
     */
    public function beginTransaction() {
        return $this->connection->begin_transaction();
    }

    /**
     * Commit transaction
     */
    public function commit() {
        return $this->connection->commit();
    }

    /**
     * Rollback transaction
     */
    public function rollback() {
        return $this->connection->rollback();
    }

    /**
     * Escape string (use only when prepared statements not possible)
     */
    public function escape($string) {
        return $this->connection->real_escape_string($string);
    }

    public function __destruct() {
        if ($this->connection) {
            $this->connection->close();
        }
    }
}

// Backward compatibility wrapper functions
function db_connect() {
    return Database::getInstance()->getConnection();
}

function db_query_secure($sql, $types = '', $params = []) {
    return Database::getInstance()->query($sql, $types, $params);
}

function db_fetch_assoc($result) {
    if ($result instanceof mysqli_result) {
        return $result->fetch_assoc();
    }
    return null;
}

function db_num_rows($result) {
    if ($result instanceof mysqli_result) {
        return $result->num_rows;
    }
    return 0;
}

function db_insert_id() {
    return Database::getInstance()->getInsertId();
}

function db_affected_rows() {
    return Database::getInstance()->getAffectedRows();
}
```

**Installation:**
1. Save as `/config/database.php`
2. Include at start of `config/config.inc.php`: `require_once('database.php');`
3. Replace all `db_query()` calls with `db_query_secure()` using prepared statements

---

## Patch 002: Password Hashing

**File to Create:** `/Functions/password_manager.php`

**Purpose:** Implement secure password hashing with Argon2id

```php
<?php
/**
 * Secure Password Management
 * Uses Argon2id hashing algorithm (or bcrypt as fallback)
 */

class PasswordManager {

    /**
     * Hash a password securely
     *
     * @param string $password Plain text password
     * @return string Hashed password
     */
    public static function hash($password) {
        // Use Argon2id if available (PHP 7.3+), otherwise bcrypt
        if (defined('PASSWORD_ARGON2ID')) {
            return password_hash($password, PASSWORD_ARGON2ID, [
                'memory_cost' => 65536,  // 64 MB
                'time_cost' => 4,
                'threads' => 2
            ]);
        } else {
            return password_hash($password, PASSWORD_BCRYPT, [
                'cost' => 12
            ]);
        }
    }

    /**
     * Verify password against hash
     *
     * @param string $password Plain text password
     * @param string $hash Hashed password from database
     * @return bool True if password matches
     */
    public static function verify($password, $hash) {
        return password_verify($password, $hash);
    }

    /**
     * Check if password needs rehashing (algorithm updated)
     *
     * @param string $hash Current password hash
     * @return bool True if rehashing needed
     */
    public static function needsRehash($hash) {
        if (defined('PASSWORD_ARGON2ID')) {
            return password_needs_rehash($hash, PASSWORD_ARGON2ID, [
                'memory_cost' => 65536,
                'time_cost' => 4,
                'threads' => 2
            ]);
        } else {
            return password_needs_rehash($hash, PASSWORD_BCRYPT, [
                'cost' => 12
            ]);
        }
    }

    /**
     * Validate password strength
     *
     * @param string $password Password to validate
     * @return array ['valid' => bool, 'errors' => array]
     */
    public static function validateStrength($password) {
        $errors = [];

        if (strlen($password) < 8) {
            $errors[] = 'Password must be at least 8 characters long';
        }

        if (!preg_match('/[A-Z]/', $password)) {
            $errors[] = 'Password must contain at least one uppercase letter';
        }

        if (!preg_match('/[a-z]/', $password)) {
            $errors[] = 'Password must contain at least one lowercase letter';
        }

        if (!preg_match('/[0-9]/', $password)) {
            $errors[] = 'Password must contain at least one number';
        }

        if (!preg_match('/[^A-Za-z0-9]/', $password)) {
            $errors[] = 'Password must contain at least one special character';
        }

        // Check against common passwords
        $common_passwords = ['password', '12345678', 'qwerty', 'abc123', 'password123'];
        if (in_array(strtolower($password), $common_passwords)) {
            $errors[] = 'Password is too common';
        }

        return [
            'valid' => empty($errors),
            'errors' => $errors
        ];
    }

    /**
     * Generate random secure password
     *
     * @param int $length Password length
     * @return string Generated password
     */
    public static function generate($length = 16) {
        $chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789!@#$%^&*()-_=+';
        $password = '';

        for ($i = 0; $i < $length; $i++) {
            $password .= $chars[random_int(0, strlen($chars) - 1)];
        }

        return $password;
    }
}

/**
 * Migration script to hash existing plaintext passwords
 * RUN ONCE ONLY!
 */
function migrate_passwords_to_hashed() {
    $db = Database::getInstance();

    // Get all users with plaintext passwords
    $users = $db->fetchAll("SELECT id, password FROM registration");

    $count = 0;
    foreach ($users as $user) {
        // Check if already hashed (hashes start with $2y$ or $argon2id$)
        if (strpos($user['password'], '$2y$') === 0 ||
            strpos($user['password'], '$argon2id$') === 0) {
            continue; // Already hashed
        }

        // Hash plaintext password
        $hashed = PasswordManager::hash($user['password']);

        // Update database
        $db->query(
            "UPDATE registration SET password = ? WHERE id = ?",
            'si',
            [$hashed, $user['id']]
        );

        $count++;
    }

    return "Migrated $count passwords to hashed format";
}
```

**Installation:**
1. Save as `/Functions/password_manager.php`
2. Update registration.php to use `PasswordManager::hash()`
3. Update login.php to use `PasswordManager::verify()`
4. Run migration: `php -r "require 'config/config.inc.php'; echo migrate_passwords_to_hashed();"`

---

## Patch 003: Secure Bidding System

**File to Patch:** `/getbid.php`

**Purpose:** Fix SQL injection and race conditions in bidding logic

```php
<?php
/**
 * Secure Bid Placement Handler
 * Fixes SQL injection and race condition vulnerabilities
 */

require_once('config/config.inc.php');
require_once('config/database.php');
require_once('Functions/csrf.php');

session_start();

// Enable error logging (not display)
ini_set('display_errors', 0);
error_reporting(E_ALL);
ini_set('log_errors', 1);

header('Content-Type: application/json');

// Verify CSRF token
if (!CSRFProtection::validate()) {
    http_response_code(403);
    echo json_encode(['success' => false, 'error' => 'Invalid request']);
    exit;
}

// Check authentication
if (!isset($_SESSION['userid']) || !is_numeric($_SESSION['userid'])) {
    http_response_code(401);
    echo json_encode(['success' => false, 'error' => 'Not authenticated']);
    exit;
}

$user_id = (int)$_SESSION['userid'];
$auction_id = isset($_POST['auction_id']) ? (int)$_POST['auction_id'] : 0;

if ($auction_id <= 0) {
    http_response_code(400);
    echo json_encode(['success' => false, 'error' => 'Invalid auction ID']);
    exit;
}

try {
    $db = Database::getInstance();

    // Start transaction with row locking
    $db->beginTransaction();

    // Lock user row and get bid balance
    $user = $db->fetchRow(
        "SELECT id, username, bid_balance, status
         FROM registration
         WHERE id = ?
         FOR UPDATE",
        'i',
        [$user_id]
    );

    if (!$user) {
        throw new Exception('User not found');
    }

    if ($user['status'] !== 'active') {
        throw new Exception('Account is not active');
    }

    if ($user['bid_balance'] < 1) {
        throw new Exception('Insufficient bids');
    }

    // Lock auction row and verify status
    $auction = $db->fetchRow(
        "SELECT id, title, current_price, time_remaining, status,
                current_winner, total_bids, bid_increment
         FROM auction
         WHERE id = ? AND status = 'active'
         FOR UPDATE",
        'i',
        [$auction_id]
    );

    if (!$auction) {
        throw new Exception('Auction not available');
    }

    // Prevent user from bidding on own auction
    if ($auction['current_winner'] == $user_id) {
        throw new Exception('You are already the highest bidder');
    }

    // Check if auction has ended
    if ($auction['time_remaining'] <= 0) {
        throw new Exception('Auction has ended');
    }

    // Deduct bid from user account
    $db->query(
        "UPDATE registration
         SET bid_balance = bid_balance - 1
         WHERE id = ?",
        'i',
        [$user_id]
    );

    // Calculate new price
    $bid_increment = $auction['bid_increment'] ?: 0.01;
    $new_price = $auction['current_price'] + $bid_increment;

    // Insert bid record
    $db->query(
        "INSERT INTO bids (auction_id, bidder_id, bid_amount, auction_price_at_bid, bid_time, ip_address)
         VALUES (?, ?, ?, ?, NOW(), ?)",
        'iidds',
        [$auction_id, $user_id, $bid_increment, $new_price, $_SERVER['REMOTE_ADDR']]
    );

    $bid_id = $db->getInsertId();

    // Update auction
    $time_extension = 10; // seconds
    $db->query(
        "UPDATE auction
         SET current_price = ?,
             current_winner = ?,
             total_bids = total_bids + 1,
             time_remaining = time_remaining + ?,
             updated_at = NOW()
         WHERE id = ?",
        'diii',
        [$new_price, $user_id, $time_extension, $auction_id]
    );

    // Insert transaction record
    $db->query(
        "INSERT INTO bidaccount (regid, auction_id, bid_type, amount, transaction_type, created_at)
         VALUES (?, ?, 'paid', 1, 'debit', NOW())",
        'ii',
        [$user_id, $auction_id]
    );

    // Commit transaction
    $db->commit();

    // Update shared memory cache for real-time updates
    updateAuctionCache($auction_id);

    // Send success response
    echo json_encode([
        'success' => true,
        'bid_id' => $bid_id,
        'new_price' => number_format($new_price, 2),
        'new_balance' => $user['bid_balance'] - 1,
        'current_winner' => $user['username'],
        'total_bids' => $auction['total_bids'] + 1
    ]);

} catch (Exception $e) {
    // Rollback transaction on error
    $db->rollback();

    error_log('Bid placement error: ' . $e->getMessage() . ' | User: ' . $user_id . ' | Auction: ' . $auction_id);

    http_response_code(400);
    echo json_encode([
        'success' => false,
        'error' => $e->getMessage()
    ]);
}

/**
 * Update shared memory cache for real-time updates
 */
function updateAuctionCache($auction_id) {
    $db = Database::getInstance();

    $auction = $db->fetchRow(
        "SELECT id, current_price, current_winner, time_remaining, total_bids
         FROM auction
         WHERE id = ?",
        'i',
        [$auction_id]
    );

    if ($auction) {
        // Update JSON cache for Node.js server
        $cache_file = 'update_results.json';
        $cache_data = [];

        if (file_exists($cache_file)) {
            $cache_data = json_decode(file_get_contents($cache_file), true) ?: [];
        }

        $cache_data[$auction_id] = [
            'auction_id' => $auction['id'],
            'current_price' => $auction['current_price'],
            'current_winner' => $auction['current_winner'],
            'time_remaining' => $auction['time_remaining'],
            'total_bids' => $auction['total_bids'],
            'timestamp' => time()
        ];

        file_put_contents($cache_file, json_encode($cache_data));
    }
}
```

**Installation:**
1. Backup existing `/getbid.php`
2. Replace with patched version
3. Test thoroughly before production deployment

---

## Patch 004: Authentication Security

**File to Patch:** `/backendadmin/password.php` (Admin Login)

**Purpose:** Fix SQL injection and implement secure authentication

```php
<?php
/**
 * Secure Admin Login
 * Fixes authentication bypass and SQL injection
 */

require_once('../config/config.inc.php');
require_once('../config/database.php');
require_once('../Functions/password_manager.php');
require_once('../Functions/csrf.php');

session_start();

// Security headers
header('X-Content-Type-Options: nosniff');
header('X-Frame-Options: SAMEORIGIN');
header('X-XSS-Protection: 1; mode=block');

// Rate limiting
$max_attempts = 5;
$lockout_time = 900; // 15 minutes

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    // Validate CSRF token
    if (!CSRFProtection::validate()) {
        die('Invalid request');
    }

    $username = $_POST['username'] ?? '';
    $password = $_POST['password'] ?? '';

    // Basic validation
    if (empty($username) || empty($password)) {
        $error = 'Username and password required';
    } else {
        // Check rate limiting
        $ip = $_SERVER['REMOTE_ADDR'];
        $db = Database::getInstance();

        // Get failed login attempts
        $attempts = $db->fetchRow(
            "SELECT COUNT(*) as count, MAX(attempt_time) as last_attempt
             FROM login_attempts
             WHERE ip_address = ? AND attempt_time > DATE_SUB(NOW(), INTERVAL ? SECOND)",
            'si',
            [$ip, $lockout_time]
        );

        if ($attempts && $attempts['count'] >= $max_attempts) {
            $time_remaining = $lockout_time - (time() - strtotime($attempts['last_attempt']));
            $error = "Too many failed attempts. Please try again in " . ceil($time_remaining / 60) . " minutes";
        } else {
            // Attempt login
            $admin = $db->fetchRow(
                "SELECT id, username, password, email, status
                 FROM admin
                 WHERE username = ?",
                's',
                [$username]
            );

            if ($admin && PasswordManager::verify($password, $admin['password'])) {
                // Successful login
                if ($admin['status'] !== 'active') {
                    $error = 'Account is not active';
                } else {
                    // Regenerate session ID
                    session_regenerate_id(true);

                    // Set session variables
                    $_SESSION['admin_id'] = $admin['id'];
                    $_SESSION['admin_username'] = $admin['username'];
                    $_SESSION['admin_logged_in'] = true;
                    $_SESSION['login_time'] = time();
                    $_SESSION['ip_address'] = $_SERVER['REMOTE_ADDR'];
                    $_SESSION['user_agent'] = $_SERVER['HTTP_USER_AGENT'];

                    // Clear failed attempts
                    $db->query(
                        "DELETE FROM login_attempts WHERE ip_address = ?",
                        's',
                        [$ip]
                    );

                    // Log successful login
                    $db->query(
                        "INSERT INTO admin_activity_log (admin_id, action, ip_address, created_at)
                         VALUES (?, 'login', ?, NOW())",
                        'is',
                        [$admin['id'], $ip]
                    );

                    // Check if password needs rehashing
                    if (PasswordManager::needsRehash($admin['password'])) {
                        $new_hash = PasswordManager::hash($password);
                        $db->query(
                            "UPDATE admin SET password = ? WHERE id = ?",
                            'si',
                            [$new_hash, $admin['id']]
                        );
                    }

                    // Redirect to dashboard
                    header('Location: index.php');
                    exit;
                }
            } else {
                // Failed login
                $db->query(
                    "INSERT INTO login_attempts (username, ip_address, attempt_time)
                     VALUES (?, ?, NOW())",
                    'ss',
                    [$username, $ip]
                );

                $error = 'Invalid username or password';
            }
        }
    }
}

// Generate CSRF token for form
$csrf_token = CSRFProtection::generate();
?>
<!DOCTYPE html>
<html>
<head>
    <title>Admin Login - Exhibia</title>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f5f5f5;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
        }
        .login-box {
            background: white;
            padding: 40px;
            border-radius: 8px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            width: 100%;
            max-width: 400px;
        }
        h1 {
            margin: 0 0 30px 0;
            font-size: 24px;
            text-align: center;
        }
        .form-group {
            margin-bottom: 20px;
        }
        label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
        }
        input[type="text"],
        input[type="password"] {
            width: 100%;
            padding: 10px;
            border: 1px solid #ddd;
            border-radius: 4px;
            box-sizing: border-box;
        }
        button {
            width: 100%;
            padding: 12px;
            background: #007bff;
            color: white;
            border: none;
            border-radius: 4px;
            font-size: 16px;
            cursor: pointer;
        }
        button:hover {
            background: #0056b3;
        }
        .error {
            background: #f8d7da;
            color: #721c24;
            padding: 10px;
            border-radius: 4px;
            margin-bottom: 20px;
        }
    </style>
</head>
<body>
    <div class="login-box">
        <h1>Admin Login</h1>

        <?php if (isset($error)): ?>
            <div class="error"><?php echo htmlspecialchars($error); ?></div>
        <?php endif; ?>

        <form method="POST" action="">
            <input type="hidden" name="csrf_token" value="<?php echo htmlspecialchars($csrf_token); ?>">

            <div class="form-group">
                <label for="username">Username</label>
                <input type="text" id="username" name="username" required autofocus>
            </div>

            <div class="form-group">
                <label for="password">Password</label>
                <input type="password" id="password" name="password" required>
            </div>

            <button type="submit">Login</button>
        </form>
    </div>
</body>
</html>
```

---

## Patch 005: CSRF Protection

**File to Create:** `/Functions/csrf.php`

**Purpose:** Implement CSRF token generation and validation

```php
<?php
/**
 * CSRF Protection
 * Generate and validate CSRF tokens for all forms
 */

class CSRFProtection {

    /**
     * Generate CSRF token
     *
     * @return string CSRF token
     */
    public static function generate() {
        if (session_status() === PHP_SESSION_NONE) {
            session_start();
        }

        if (!isset($_SESSION['csrf_token'])) {
            $_SESSION['csrf_token'] = bin2hex(random_bytes(32));
        }

        return $_SESSION['csrf_token'];
    }

    /**
     * Validate CSRF token
     *
     * @return bool True if valid
     */
    public static function validate() {
        if (session_status() === PHP_SESSION_NONE) {
            session_start();
        }

        $token = $_POST['csrf_token'] ?? $_GET['csrf_token'] ?? '';

        if (empty($token) || !isset($_SESSION['csrf_token'])) {
            return false;
        }

        // Use hash_equals to prevent timing attacks
        return hash_equals($_SESSION['csrf_token'], $token);
    }

    /**
     * Get HTML input field for CSRF token
     *
     * @return string HTML input field
     */
    public static function getField() {
        $token = self::generate();
        return '<input type="hidden" name="csrf_token" value="' .
               htmlspecialchars($token, ENT_QUOTES, 'UTF-8') . '">';
    }

    /**
     * Get CSRF token for JavaScript AJAX requests
     *
     * @return string CSRF token
     */
    public static function getToken() {
        return self::generate();
    }
}
```

**Usage in Forms:**
```php
<form method="POST" action="getbid.php">
    <?php echo CSRFProtection::getField(); ?>
    <!-- other form fields -->
</form>
```

**Usage in AJAX:**
```javascript
$.ajax({
    url: 'getbid.php',
    method: 'POST',
    data: {
        auction_id: 123,
        csrf_token: '<?php echo CSRFProtection::getToken(); ?>'
    }
});
```

---

## Patch 006: File Upload Security

**File to Create:** `/Functions/file_upload.php`

**Purpose:** Secure file upload validation

```php
<?php
/**
 * Secure File Upload Handler
 * Validates file type, size, and content
 */

class SecureFileUpload {

    private $allowed_extensions = ['jpg', 'jpeg', 'png', 'gif'];
    private $allowed_mime_types = ['image/jpeg', 'image/png', 'image/gif'];
    private $max_file_size = 5242880; // 5 MB
    private $upload_directory = '/var/www/html/exhibia/uploads/';

    /**
     * Validate and upload file
     *
     * @param array $file $_FILES array element
     * @param string $subdirectory Optional subdirectory
     * @return array ['success' => bool, 'filename' => string, 'error' => string]
     */
    public function upload($file, $subdirectory = '') {
        // Check if file was uploaded via HTTP POST
        if (!isset($file['tmp_name']) || !is_uploaded_file($file['tmp_name'])) {
            return ['success' => false, 'error' => 'Invalid file upload'];
        }

        // Check for upload errors
        if ($file['error'] !== UPLOAD_ERR_OK) {
            return ['success' => false, 'error' => $this->getUploadError($file['error'])];
        }

        // Validate file size
        if ($file['size'] > $this->max_file_size) {
            return ['success' => false, 'error' => 'File too large (max 5 MB)'];
        }

        // Validate file extension
        $file_extension = strtolower(pathinfo($file['name'], PATHINFO_EXTENSION));
        if (!in_array($file_extension, $this->allowed_extensions)) {
            return ['success' => false, 'error' => 'Invalid file type'];
        }

        // Validate MIME type
        $finfo = finfo_open(FILEINFO_MIME_TYPE);
        $mime_type = finfo_file($finfo, $file['tmp_name']);
        finfo_close($finfo);

        if (!in_array($mime_type, $this->allowed_mime_types)) {
            return ['success' => false, 'error' => 'Invalid file format'];
        }

        // Validate image dimensions (ensures it's a real image)
        $image_info = getimagesize($file['tmp_name']);
        if ($image_info === false) {
            return ['success' => false, 'error' => 'Invalid image file'];
        }

        // Generate random filename to prevent overwrites and directory traversal
        $new_filename = bin2hex(random_bytes(16)) . '.' . $file_extension;

        // Construct upload path
        $upload_path = $this->upload_directory;
        if (!empty($subdirectory)) {
            $subdirectory = preg_replace('/[^a-z0-9_-]/i', '', $subdirectory);
            $upload_path .= $subdirectory . '/';

            if (!is_dir($upload_path)) {
                mkdir($upload_path, 0755, true);
            }
        }

        $full_path = $upload_path . $new_filename;

        // Move uploaded file
        if (move_uploaded_file($file['tmp_name'], $full_path)) {
            // Set restrictive permissions (read-only)
            chmod($full_path, 0644);

            return [
                'success' => true,
                'filename' => $new_filename,
                'path' => $subdirectory . '/' . $new_filename
            ];
        } else {
            return ['success' => false, 'error' => 'Failed to save file'];
        }
    }

    private function getUploadError($error_code) {
        switch ($error_code) {
            case UPLOAD_ERR_INI_SIZE:
            case UPLOAD_ERR_FORM_SIZE:
                return 'File too large';
            case UPLOAD_ERR_PARTIAL:
                return 'File upload incomplete';
            case UPLOAD_ERR_NO_FILE:
                return 'No file uploaded';
            case UPLOAD_ERR_NO_TMP_DIR:
                return 'Server configuration error';
            case UPLOAD_ERR_CANT_WRITE:
                return 'Failed to write file to disk';
            case UPLOAD_ERR_EXTENSION:
                return 'File upload blocked by extension';
            default:
                return 'Unknown upload error';
        }
    }
}
```

**Usage:**
```php
if (isset($_FILES['product_image'])) {
    $uploader = new SecureFileUpload();
    $result = $uploader->upload($_FILES['product_image'], 'products');

    if ($result['success']) {
        echo "File uploaded: " . $result['filename'];
    } else {
        echo "Error: " . $result['error'];
    }
}
```

---

## Patch 007: Input Validation

**File to Replace:** `/Functions/chkInput.php`

**Purpose:** Replace weak blacklist-based sanitization

```php
<?php
/**
 * Secure Input Validation
 * Replaces weak chkInput() function
 */

class InputValidator {

    /**
     * Validate and sanitize integer input
     *
     * @param mixed $input Input value
     * @param int $min Minimum value
     * @param int $max Maximum value
     * @return int|null Validated integer or null
     */
    public static function integer($input, $min = null, $max = null) {
        if (!is_numeric($input)) {
            return null;
        }

        $value = (int)$input;

        if ($min !== null && $value < $min) {
            return null;
        }

        if ($max !== null && $value > $max) {
            return null;
        }

        return $value;
    }

    /**
     * Validate and sanitize string input
     *
     * @param mixed $input Input value
     * @param int $max_length Maximum length
     * @return string Sanitized string
     */
    public static function string($input, $max_length = null) {
        $value = trim($input);

        if ($max_length !== null && strlen($value) > $max_length) {
            $value = substr($value, 0, $max_length);
        }

        return $value;
    }

    /**
     * Validate email address
     *
     * @param string $email Email to validate
     * @return string|null Valid email or null
     */
    public static function email($email) {
        $email = filter_var($email, FILTER_SANITIZE_EMAIL);

        if (filter_var($email, FILTER_VALIDATE_EMAIL)) {
            return $email;
        }

        return null;
    }

    /**
     * Validate URL
     *
     * @param string $url URL to validate
     * @return string|null Valid URL or null
     */
    public static function url($url) {
        $url = filter_var($url, FILTER_SANITIZE_URL);

        if (filter_var($url, FILTER_VALIDATE_URL)) {
            return $url;
        }

        return null;
    }

    /**
     * Validate username (alphanumeric + underscore)
     *
     * @param string $username Username to validate
     * @return string|null Valid username or null
     */
    public static function username($username) {
        $username = trim($username);

        if (preg_match('/^[a-zA-Z0-9_]{3,20}$/', $username)) {
            return $username;
        }

        return null;
    }

    /**
     * Sanitize HTML output
     *
     * @param string $html HTML to sanitize
     * @return string Escaped HTML
     */
    public static function escapeHTML($html) {
        return htmlspecialchars($html, ENT_QUOTES | ENT_HTML5, 'UTF-8');
    }

    /**
     * Sanitize for JavaScript context
     *
     * @param mixed $data Data to sanitize
     * @return string JSON-encoded data
     */
    public static function escapeJS($data) {
        return json_encode($data, JSON_HEX_TAG | JSON_HEX_AMP | JSON_HEX_APOS | JSON_HEX_QUOT);
    }

    /**
     * Validate and sanitize filename
     *
     * @param string $filename Filename to validate
     * @return string|null Sanitized filename or null
     */
    public static function filename($filename) {
        // Remove path information
        $filename = basename($filename);

        // Allow only alphanumeric, dash, underscore, and dot
        $filename = preg_replace('/[^a-zA-Z0-9._-]/', '', $filename);

        if (strlen($filename) > 0 && strlen($filename) <= 255) {
            return $filename;
        }

        return null;
    }
}

// Backward compatibility (but encourage using InputValidator directly)
function chkInput($data, $type = 's') {
    error_log('Warning: chkInput() is deprecated. Use InputValidator class instead.');

    if ($type === 'i') {
        return InputValidator::integer($data);
    } else {
        return InputValidator::string($data);
    }
}
```

---

## Patch 008: Session Security

**File to Create:** `/Functions/session_manager.php`

**Purpose:** Implement secure session management

```php
<?php
/**
 * Secure Session Management
 */

class SessionManager {

    public static function start() {
        if (session_status() === PHP_SESSION_ACTIVE) {
            return;
        }

        // Configure secure session settings
        ini_set('session.cookie_httponly', 1);
        ini_set('session.cookie_secure', 1);  // HTTPS only
        ini_set('session.cookie_samesite', 'Strict');
        ini_set('session.use_strict_mode', 1);
        ini_set('session.use_only_cookies', 1);
        ini_set('session.cookie_lifetime', 0);  // Session cookie

        // Set session name (change default PHPSESSID)
        session_name('EXHIBIA_SESSION');

        session_start();

        // Validate session
        self::validate();

        // Regenerate session ID periodically
        self::regenerateIfNeeded();
    }

    private static function validate() {
        // Check if session variables are set
        if (!isset($_SESSION['initiated'])) {
            $_SESSION['initiated'] = true;
            $_SESSION['ip_address'] = $_SERVER['REMOTE_ADDR'];
            $_SESSION['user_agent'] = $_SERVER['HTTP_USER_AGENT'];
            $_SESSION['last_activity'] = time();
            $_SESSION['created_at'] = time();
            return;
        }

        // Validate IP address
        if ($_SESSION['ip_address'] !== $_SERVER['REMOTE_ADDR']) {
            self::destroy();
            header('Location: /login.php?error=security');
            exit;
        }

        // Validate user agent
        if ($_SESSION['user_agent'] !== $_SERVER['HTTP_USER_AGENT']) {
            self::destroy();
            header('Location: /login.php?error=security');
            exit;
        }

        // Check session timeout (30 minutes)
        if (isset($_SESSION['last_activity']) &&
            (time() - $_SESSION['last_activity']) > 1800) {
            self::destroy();
            header('Location: /login.php?error=timeout');
            exit;
        }

        $_SESSION['last_activity'] = time();
    }

    private static function regenerateIfNeeded() {
        // Regenerate session ID every 5 minutes
        if (!isset($_SESSION['last_regeneration'])) {
            $_SESSION['last_regeneration'] = time();
        } elseif (time() - $_SESSION['last_regeneration'] > 300) {
            session_regenerate_id(true);
            $_SESSION['last_regeneration'] = time();
        }
    }

    public static function destroy() {
        if (session_status() === PHP_SESSION_ACTIVE) {
            $_SESSION = [];

            if (isset($_COOKIE[session_name()])) {
                setcookie(session_name(), '', time() - 3600, '/');
            }

            session_destroy();
        }
    }

    public static function isLoggedIn() {
        return isset($_SESSION['userid']) && isset($_SESSION['logedin']) && $_SESSION['logedin'] === true;
    }

    public static function requireLogin() {
        if (!self::isLoggedIn()) {
            header('Location: /login.php');
            exit;
        }
    }
}
```

---

## Patch 009: Environment Configuration

**File to Create:** `/.env.example`

**Purpose:** Move sensitive credentials to environment variables

```bash
# Database Configuration
DB_HOST=localhost
DB_NAME=exhibia
DB_USER=exhibia_user
DB_PASS=YourSecurePasswordHere

# Site Configuration
SITE_URL=https://yourdomain.com/
BASE_DIR=/var/www/html/exhibia

# Currency
CURRENCY_SYMBOL=$
CURRENCY_NAME=USD

# Email Configuration
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USER=noreply@yourdomain.com
SMTP_PASS=YourEmailPasswordHere
SMTP_FROM=noreply@yourdomain.com
SMTP_FROM_NAME=Exhibia

# Payment Gateway - PayPal
PAYPAL_MODE=sandbox
PAYPAL_CLIENT_ID=YourPayPalClientID
PAYPAL_CLIENT_SECRET=YourPayPalClientSecret

# Payment Gateway - Authorize.net
AUTHNET_MODE=test
AUTHNET_API_LOGIN=YourAuthorizeNetLogin
AUTHNET_TRANSACTION_KEY=YourTransactionKey

# Security
SESSION_LIFETIME=1800
ENABLE_DEBUG=false
```

**File to Create:** `/config/env_loader.php`

```php
<?php
/**
 * Environment Variable Loader
 * Load configuration from .env file
 */

function loadEnv($file = '.env') {
    if (!file_exists($file)) {
        return false;
    }

    $lines = file($file, FILE_IGNORE_NEW_LINES | FILE_SKIP_EMPTY_LINES);

    foreach ($lines as $line) {
        // Skip comments
        if (strpos(trim($line), '#') === 0) {
            continue;
        }

        // Parse KEY=VALUE
        if (strpos($line, '=') !== false) {
            list($key, $value) = explode('=', $line, 2);
            $key = trim($key);
            $value = trim($value);

            // Remove quotes if present
            $value = trim($value, '"\'');

            // Set environment variable
            putenv("$key=$value");
            $_ENV[$key] = $value;
            $_SERVER[$key] = $value;
        }
    }

    return true;
}

// Load .env file
loadEnv(__DIR__ . '/../.env');
```

**Usage in config.inc.php:**
```php
require_once('env_loader.php');

$DBSERVER = getenv('DB_HOST');
$DATABASENAME = getenv('DB_NAME');
$USERNAME = getenv('DB_USER');
$PASSWORD = getenv('DB_PASS');
```

---

## Patch 010: Payment Gateway Security

**File to Patch:** `/payment.php`

**Purpose:** Fix path traversal in payment gateway loading

```php
<?php
/**
 * Secure Payment Processing
 * Fixes path traversal vulnerability
 */

require_once('config/config.inc.php');
require_once('config/database.php');
require_once('Functions/csrf.php');
require_once('Functions/session_manager.php');

SessionManager::start();
SessionManager::requireLogin();

// Validate CSRF token
if (!CSRFProtection::validate()) {
    die('Invalid request');
}

$user_id = (int)$_SESSION['userid'];
$payment_method = $_POST['paymentmethod'] ?? '';

// Whitelist allowed payment gateways
$allowed_gateways = ['paypal', 'authorize', 'ccavenue'];

// Validate payment method
if (!in_array($payment_method, $allowed_gateways)) {
    die('Invalid payment method');
}

// Construct and validate gateway path
$gateway_path = realpath("$BASE_DIR/modules/gateways/$payment_method/process.php");

// Ensure path is within expected directory
$expected_base = realpath("$BASE_DIR/modules/gateways/");
if ($gateway_path === false || strpos($gateway_path, $expected_base) !== 0) {
    die('Payment gateway not found');
}

// Verify file exists and is readable
if (!file_exists($gateway_path) || !is_readable($gateway_path)) {
    die('Payment gateway not available');
}

// Load payment gateway
require($gateway_path);
```

---

## Installation Instructions

### Step 1: Backup Current Installation

```bash
# Backup files
cd /var/www/html
sudo tar -czf exhibia_backup_$(date +%Y%m%d).tar.gz exhibia/

# Backup database
mysqldump -u root -p exhibia > exhibia_backup_$(date +%Y%m%d).sql
```

### Step 2: Apply Database Schema Changes

```sql
-- Add required tables for patches

-- Login attempts tracking
CREATE TABLE IF NOT EXISTS login_attempts (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(100),
    ip_address VARCHAR(45),
    attempt_time DATETIME,
    INDEX idx_ip_time (ip_address, attempt_time)
) ENGINE=InnoDB;

-- Admin activity log
CREATE TABLE IF NOT EXISTS admin_activity_log (
    id INT AUTO_INCREMENT PRIMARY KEY,
    admin_id INT,
    action VARCHAR(100),
    details TEXT,
    ip_address VARCHAR(45),
    created_at DATETIME,
    INDEX idx_admin (admin_id),
    INDEX idx_action (action),
    INDEX idx_created (created_at)
) ENGINE=InnoDB;

-- Modify registration table to support longer password hashes
ALTER TABLE registration MODIFY COLUMN password VARCHAR(255);
ALTER TABLE admin MODIFY COLUMN password VARCHAR(255);
```

### Step 3: Deploy Patches

```bash
cd /var/www/html/exhibia

# Create necessary directories
mkdir -p config Functions

# Copy patch files
# ... copy each patch file to appropriate location ...

# Set permissions
sudo chown -R www-data:www-data .
sudo find . -type d -exec chmod 755 {} \;
sudo find . -type f -exec chmod 644 {} \;
```

### Step 4: Run Migration Scripts

```bash
# Migrate passwords to hashed format
php -r "require 'config/config.inc.php'; require 'Functions/password_manager.php'; echo migrate_passwords_to_hashed();"
```

### Step 5: Update All Forms

Add CSRF protection to all forms throughout the application:

```php
<?php require_once('Functions/csrf.php'); ?>
<form method="POST">
    <?php echo CSRFProtection::getField(); ?>
    <!-- form fields -->
</form>
```

### Step 6: Test Thoroughly

1. Test user registration
2. Test login/logout
3. Test bid placement
4. Test payment processing
5. Test admin panel
6. Test file uploads
7. Monitor error logs

---

## Post-Patch Verification

### Security Checklist

- [ ] All database queries use prepared statements
- [ ] Passwords are hashed (verify in database)
- [ ] CSRF tokens on all forms
- [ ] File upload validation working
- [ ] Session security implemented
- [ ] Environment variables for credentials
- [ ] Error logging enabled (display disabled)
- [ ] Rate limiting on login
- [ ] Input validation on all endpoints

### Testing Commands

```bash
# Test database connection
php -r "require 'config/database.php'; \$db = Database::getInstance(); echo 'Connected';"

# Test password hashing
php -r "require 'Functions/password_manager.php'; echo PasswordManager::hash('test123');"

# Check for remaining mysql_* calls (should return empty)
grep -r "mysql_query" /var/www/html/exhibia/

# Verify CSRF protection
grep -r "CSRFProtection" /var/www/html/exhibia/
```

---

## Support

For issues with patches or additional security questions, consult:
- Security Audit: `docs/03-SECURITY-AUDIT.md`
- Architecture Documentation: `docs/02-ARCHITECTURE.md`

---

**CRITICAL:** These patches address the most severe vulnerabilities but do not make the application completely secure. A full security audit and code review is still required before production deployment.
