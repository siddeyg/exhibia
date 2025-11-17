# Exhibia Installation Guide

**Version:** 1.0
**Last Updated:** 2025-11-17

---

## ⚠️ CRITICAL SECURITY WARNING

**DO NOT INSTALL THIS APPLICATION IN PRODUCTION WITHOUT ADDRESSING CRITICAL SECURITY VULNERABILITIES**

This application contains 50+ security vulnerabilities including:
- SQL Injection
- Authentication bypass
- Plaintext password storage
- Arbitrary file upload
- Remote code execution risks

See `docs/03-SECURITY-AUDIT.md` for complete vulnerability assessment.

**This guide is for development/testing purposes only.**

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Server Requirements](#server-requirements)
3. [Installation Steps](#installation-steps)
4. [Configuration](#configuration)
5. [Post-Installation](#post-installation)
6. [Troubleshooting](#troubleshooting)
7. [Upgrading](#upgrading)

---

## Prerequisites

### Required Software

- **Web Server**: Apache 2.4+ OR NGINX 1.18+
- **PHP**: 5.3+ (PHP 7.4+ recommended, requires mysqli migration)
- **Database**: MySQL 5.7+ OR MariaDB 10.3+
- **Node.js**: 14.x LTS or higher
- **NPM**: 6.x or higher
- **Shell Access**: SSH or terminal access for cron jobs

### Required PHP Extensions

```bash
# Check installed extensions
php -m

# Required extensions:
- mysqli (or mysql for PHP < 7.0)
- gd
- mbstring
- curl
- json
- session
- xml
- zip
- shmop
- iconv
- openssl
```

### Install Missing Extensions (Ubuntu/Debian)

```bash
sudo apt-get update
sudo apt-get install -y \
    php-mysql \
    php-gd \
    php-mbstring \
    php-curl \
    php-xml \
    php-zip \
    php-iconv
```

### Install Node.js (Ubuntu/Debian)

```bash
curl -fsSL https://deb.nodesource.com/setup_14.x | sudo -E bash -
sudo apt-get install -y nodejs
node --version  # Should show v14.x or higher
npm --version
```

---

## Server Requirements

### Minimum Requirements

| Component | Specification |
|-----------|--------------|
| CPU | 1 GHz single-core |
| RAM | 512 MB |
| Disk Space | 1 GB |
| Bandwidth | 100 Mbps |
| Concurrent Users | ~50 |

### Recommended Requirements

| Component | Specification |
|-----------|--------------|
| CPU | 2.4 GHz dual-core |
| RAM | 2 GB |
| Disk Space | 5 GB SSD |
| Bandwidth | 1 Gbps |
| Concurrent Users | ~500 |

### Production Requirements

| Component | Specification |
|-----------|--------------|
| CPU | 3.0 GHz quad-core |
| RAM | 8 GB |
| Disk Space | 20 GB SSD |
| Bandwidth | 10 Gbps |
| Concurrent Users | ~5000 |

---

## Installation Steps

### Step 1: Download and Extract Files

```bash
# Create directory for application
sudo mkdir -p /var/www/html/exhibia
cd /var/www/html/exhibia

# If downloading from repository
git clone https://github.com/yourusername/exhibia.git .

# OR extract from archive
unzip exhibia.zip
```

### Step 2: Set File Permissions

```bash
# Set ownership to web server user
sudo chown -R www-data:www-data /var/www/html/exhibia

# Set directory permissions
sudo find /var/www/html/exhibia -type d -exec chmod 755 {} \;

# Set file permissions
sudo find /var/www/html/exhibia -type f -exec chmod 644 {} \;

# Set writable directories
sudo chmod -R 775 /var/www/html/exhibia/uploads
sudo chmod -R 775 /var/www/html/exhibia/cache
sudo chmod 666 /var/www/html/exhibia/update_results.json

# Make installer accessible (temporarily)
sudo chmod 755 /var/www/html/exhibia/installer
```

### Step 3: Create MySQL Database

```bash
# Login to MySQL
mysql -u root -p

# In MySQL prompt:
```

```sql
-- Create database
CREATE DATABASE exhibia CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- Create database user with limited privileges
CREATE USER 'exhibia_user'@'localhost' IDENTIFIED BY 'YourSecurePassword123!';

-- Grant permissions (limited privileges for security)
GRANT SELECT, INSERT, UPDATE, DELETE ON exhibia.* TO 'exhibia_user'@'localhost';
FLUSH PRIVILEGES;

-- Exit MySQL
EXIT;
```

### Step 4: Import Database Schema

```bash
# If SQL file is provided
mysql -u exhibia_user -p exhibia < database/schema.sql

# OR use the web installer (see Step 6)
```

### Step 5: Configure Application

Edit configuration file:

```bash
nano /var/www/html/exhibia/config/config.inc.php
```

Update database credentials:

```php
<?php
// Database Configuration
$DBSERVER  = 'localhost';
$DATABASENAME  = 'exhibia';
$USERNAME  = 'exhibia_user';
$PASSWORD  = 'YourSecurePassword123!';  // CHANGE THIS!

// Site URL
$SITE_URL = 'https://yourdomain.com/';  // CHANGE THIS!

// Base Directory
$BASE_DIR = '/var/www/html/exhibia';

// Currency Settings
$Currency = "$";
$CurrencyName = "USD";
?>
```

### Step 6: Run Web Installer (If Available)

Navigate to:
```
https://yourdomain.com/installer.php
```

Follow on-screen instructions:
1. Database connection test
2. Admin account creation
3. Site settings configuration
4. License activation (if applicable)

**IMPORTANT:** Delete installer directory after completion:
```bash
sudo rm -rf /var/www/html/exhibia/installer
```

### Step 7: Configure Web Server

#### Apache Configuration

Create virtual host configuration:

```bash
sudo nano /etc/apache2/sites-available/exhibia.conf
```

```apache
<VirtualHost *:80>
    ServerName yourdomain.com
    ServerAlias www.yourdomain.com
    DocumentRoot /var/www/html/exhibia

    <Directory /var/www/html/exhibia>
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted

        # Security headers
        Header set X-Content-Type-Options "nosniff"
        Header set X-Frame-Options "SAMEORIGIN"
        Header set X-XSS-Protection "1; mode=block"
    </Directory>

    # Logging
    ErrorLog ${APACHE_LOG_DIR}/exhibia_error.log
    CustomLog ${APACHE_LOG_DIR}/exhibia_access.log combined

    # PHP settings
    php_value upload_max_filesize 20M
    php_value post_max_size 25M
    php_value max_execution_time 300
    php_value memory_limit 256M
</VirtualHost>
```

Enable site and modules:

```bash
# Enable rewrite module
sudo a2enmod rewrite
sudo a2enmod headers

# Enable site
sudo a2ensite exhibia.conf

# Test configuration
sudo apache2ctl configtest

# Restart Apache
sudo systemctl restart apache2
```

#### NGINX Configuration

Create NGINX configuration:

```bash
sudo nano /etc/nginx/sites-available/exhibia
```

```nginx
server {
    listen 80;
    server_name yourdomain.com www.yourdomain.com;
    root /var/www/html/exhibia;
    index index.php index.html;

    # Security headers
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-XSS-Protection "1; mode=block" always;

    # Maximum upload size
    client_max_body_size 20M;

    # Main location
    location / {
        try_files $uri $uri/ /index.php?$args;
    }

    # PHP processing
    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php7.4-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }

    # Deny access to sensitive files
    location ~ /\. {
        deny all;
    }

    location ~ /(config|data|Functions)/ {
        deny all;
    }

    # Static files caching
    location ~* \.(jpg|jpeg|png|gif|ico|css|js|svg|woff|woff2|ttf)$ {
        expires 30d;
        add_header Cache-Control "public, immutable";
    }

    # Logging
    access_log /var/log/nginx/exhibia_access.log;
    error_log /var/log/nginx/exhibia_error.log;
}
```

Enable site:

```bash
# Create symlink
sudo ln -s /etc/nginx/sites-available/exhibia /etc/nginx/sites-enabled/

# Test configuration
sudo nginx -t

# Restart NGINX
sudo systemctl restart nginx
```

### Step 8: Install SSL Certificate

```bash
# Install Certbot
sudo apt-get install certbot python3-certbot-apache

# For Apache
sudo certbot --apache -d yourdomain.com -d www.yourdomain.com

# For NGINX
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com

# Auto-renewal (add to crontab)
sudo crontab -e
# Add line:
0 3 * * * certbot renew --quiet
```

### Step 9: Install Node.js Dependencies

```bash
cd /var/www/html/exhibia
npm install

# Verify installations
ls node_modules/
# Should see: socket.io, mysql, forever, etc.
```

### Step 10: Configure and Start Node.js Server

Edit Node.js server configuration:

```bash
nano server.js
```

Update database credentials in server.js:

```javascript
var db = mysql.createConnection({
    host: 'localhost',
    user: 'exhibia_user',
    password: 'YourSecurePassword123!',
    database: 'exhibia'
});
```

Start Node.js server:

```bash
# Test run (foreground)
node server.js

# If successful, you should see:
# Socket.IO server running on port 8080
# Connected to database

# Press Ctrl+C to stop

# Production run (background with forever)
npm install -g forever
forever start server.js

# Check status
forever list

# Stop server
forever stop server.js
```

Create systemd service for automatic startup:

```bash
sudo nano /etc/systemd/system/exhibia-socket.service
```

```ini
[Unit]
Description=Exhibia WebSocket Server
After=network.target mysql.service

[Service]
Type=simple
User=www-data
WorkingDirectory=/var/www/html/exhibia
ExecStart=/usr/bin/node server.js
Restart=always
RestartSec=10
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=exhibia-socket

[Install]
WantedBy=multi-user.target
```

Enable and start service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable exhibia-socket
sudo systemctl start exhibia-socket
sudo systemctl status exhibia-socket
```

### Step 11: Configure Cron Jobs

Edit crontab:

```bash
sudo crontab -e
```

Add cron jobs:

```bash
# Update auction timers every 5 seconds (heavy load!)
* * * * * cd /var/www/html/exhibia && /usr/bin/php update_records.php
* * * * * sleep 5 && cd /var/www/html/exhibia && /usr/bin/php update_records.php
* * * * * sleep 10 && cd /var/www/html/exhibia && /usr/bin/php update_records.php
* * * * * sleep 15 && cd /var/www/html/exhibia && /usr/bin/php update_records.php
* * * * * sleep 20 && cd /var/www/html/exhibia && /usr/bin/php update_records.php
* * * * * sleep 25 && cd /var/www/html/exhibia && /usr/bin/php update_records.php
* * * * * sleep 30 && cd /var/www/html/exhibia && /usr/bin/php update_records.php
* * * * * sleep 35 && cd /var/www/html/exhibia && /usr/bin/php update_records.php
* * * * * sleep 40 && cd /var/www/html/exhibia && /usr/bin/php update_records.php
* * * * * sleep 45 && cd /var/www/html/exhibia && /usr/bin/php update_records.php
* * * * * sleep 50 && cd /var/www/html/exhibia && /usr/bin/php update_records.php
* * * * * sleep 55 && cd /var/www/html/exhibia && /usr/bin/php update_records.php

# Update auto-bidder every 5 seconds
* * * * * cd /var/www/html/exhibia && /usr/bin/php update_butler.php
* * * * * sleep 5 && cd /var/www/html/exhibia && /usr/bin/php update_butler.php
* * * * * sleep 10 && cd /var/www/html/exhibia && /usr/bin/php update_butler.php
* * * * * sleep 15 && cd /var/www/html/exhibia && /usr/bin/php update_butler.php
* * * * * sleep 20 && cd /var/www/html/exhibia && /usr/bin/php update_butler.php
* * * * * sleep 25 && cd /var/www/html/exhibia && /usr/bin/php update_butler.php
* * * * * sleep 30 && cd /var/www/html/exhibia && /usr/bin/php update_butler.php
* * * * * sleep 35 && cd /var/www/html/exhibia && /usr/bin/php update_butler.php
* * * * * sleep 40 && cd /var/www/html/exhibia && /usr/bin/php update_butler.php
* * * * * sleep 45 && cd /var/www/html/exhibia && /usr/bin/php update_butler.php
* * * * * sleep 50 && cd /var/www/html/exhibia && /usr/bin/php update_butler.php
* * * * * sleep 55 && cd /var/www/html/exhibia && /usr/bin/php update_butler.php

# Daily database backup at 2 AM
0 2 * * * /usr/bin/mysqldump -u exhibia_user -p'YourSecurePassword123!' exhibia > /var/backups/exhibia_$(date +\%Y\%m\%d).sql

# Weekly log rotation at 3 AM Sunday
0 3 * * 0 find /var/log/exhibia -name "*.log" -mtime +7 -delete
```

---

## Configuration

### Payment Gateway Configuration

#### PayPal

1. Login to admin panel: `https://yourdomain.com/backendadmin/`
2. Navigate to: **Settings → Payment Settings**
3. Enable PayPal
4. Enter credentials:
   - Client ID
   - Client Secret
   - Mode (Sandbox/Live)
5. Save settings

#### Authorize.net

1. Navigate to: **Settings → Payment Settings**
2. Enable Authorize.net
3. Enter credentials:
   - API Login ID
   - Transaction Key
   - Mode (Test/Live)
4. Save settings

### Email Configuration

1. Navigate to: **Settings → Email Settings**
2. Configure SMTP:
   - SMTP Host
   - SMTP Port (587 for TLS, 465 for SSL)
   - SMTP Username
   - SMTP Password
   - From Email
   - From Name
3. Test email sending
4. Configure email templates in **Communication → Email Templates**

### Site Settings

1. Navigate to: **Settings → Site Settings**
2. Configure:
   - Site Name
   - Site URL
   - Admin Email
   - Currency
   - Timezone
   - Date/Time Format
   - Bid Increment (default $0.01)
   - Timer Extension (seconds per bid)
3. Save settings

### Addon Configuration

1. Navigate to: **Settings → Addons**
2. Enable/disable addons:
   - Bingo Game
   - Chat System
   - Social Login
   - User Levels
   - Email Campaigns
   - Etc.
3. Configure individual addon settings

---

## Post-Installation

### Security Hardening

#### 1. Remove Installer

```bash
sudo rm -rf /var/www/html/exhibia/installer
```

#### 2. Protect Sensitive Directories

Add to `.htaccess` (Apache):

```apache
# Deny access to sensitive directories
<FilesMatch "\.(php|inc|conf)$">
    Order Deny,Allow
    Deny from all
</FilesMatch>

# Protect config directory
<DirectoryMatch "^.*(config|data|Functions).*$">
    Order Deny,Allow
    Deny from all
</DirectoryMatch>
```

#### 3. Disable Directory Listing

```apache
Options -Indexes
```

#### 4. Change Default Admin Credentials

1. Login to admin panel
2. Navigate to: **Settings → Admin Accounts**
3. Change default admin username and password
4. Use strong password (16+ characters, mixed case, numbers, symbols)

#### 5. Configure Firewall

```bash
# UFW (Ubuntu)
sudo ufw allow 22/tcp    # SSH
sudo ufw allow 80/tcp    # HTTP
sudo ufw allow 443/tcp   # HTTPS
sudo ufw allow 8080/tcp  # WebSocket (or restrict to localhost)
sudo ufw enable

# Restrict WebSocket to localhost only
sudo ufw delete allow 8080/tcp
# Configure NGINX/Apache to proxy WebSocket requests
```

#### 6. Enable Fail2Ban

```bash
sudo apt-get install fail2ban

# Create custom jail for application
sudo nano /etc/fail2ban/jail.local
```

```ini
[exhibia-auth]
enabled = true
port = http,https
filter = exhibia-auth
logpath = /var/log/apache2/exhibia_error.log
maxretry = 5
bantime = 3600
```

### Performance Optimization

#### 1. Enable OPcache

```bash
sudo nano /etc/php/7.4/apache2/php.ini
```

```ini
[opcache]
opcache.enable=1
opcache.memory_consumption=128
opcache.interned_strings_buffer=8
opcache.max_accelerated_files=10000
opcache.revalidate_freq=2
```

#### 2. Configure MySQL

```bash
sudo nano /etc/mysql/my.cnf
```

```ini
[mysqld]
innodb_buffer_pool_size = 1G
innodb_log_file_size = 256M
max_connections = 200
query_cache_size = 64M
query_cache_type = 1
```

#### 3. Enable Gzip Compression (Apache)

```apache
<IfModule mod_deflate.c>
    AddOutputFilterByType DEFLATE text/html text/plain text/xml text/css text/javascript application/javascript
</IfModule>
```

#### 4. Browser Caching

```apache
<IfModule mod_expires.c>
    ExpiresActive On
    ExpiresByType image/jpeg "access plus 1 month"
    ExpiresByType image/png "access plus 1 month"
    ExpiresByType text/css "access plus 1 week"
    ExpiresByType application/javascript "access plus 1 week"
</IfModule>
```

### Testing

1. **Homepage**: `https://yourdomain.com/`
2. **User Registration**: Create test account
3. **Bid Placement**: Place test bid on auction
4. **Real-time Updates**: Open auction in multiple browsers, verify updates
5. **Payment**: Test bid pack purchase with sandbox account
6. **Admin Panel**: `https://yourdomain.com/backendadmin/`
7. **WebSocket**: Check browser console for Socket.io connection

---

## Troubleshooting

### Common Issues

#### Issue: White Screen / Blank Page

**Cause:** PHP error with display_errors disabled

**Solution:**
```bash
# Enable error display temporarily
sudo nano /etc/php/7.4/apache2/php.ini
# Set: display_errors = On
sudo systemctl restart apache2

# Check error logs
tail -f /var/log/apache2/exhibia_error.log
```

#### Issue: Database Connection Failed

**Cause:** Incorrect credentials or MySQL not running

**Solution:**
```bash
# Check MySQL status
sudo systemctl status mysql

# Test connection
mysql -u exhibia_user -p exhibia

# Verify credentials in config.inc.php
```

#### Issue: Real-time Updates Not Working

**Cause:** Node.js server not running or port blocked

**Solution:**
```bash
# Check Node.js server status
forever list

# Check if port 8080 is listening
sudo netstat -tulpn | grep 8080

# Restart Node.js server
forever restart server.js

# Check firewall
sudo ufw status
```

#### Issue: File Upload Fails

**Cause:** Permission issues or PHP upload limits

**Solution:**
```bash
# Fix permissions
sudo chmod -R 775 /var/www/html/exhibia/uploads
sudo chown -R www-data:www-data /var/www/html/exhibia/uploads

# Increase PHP limits
sudo nano /etc/php/7.4/apache2/php.ini
# Set:
upload_max_filesize = 20M
post_max_size = 25M
```

#### Issue: Cron Jobs Not Running

**Cause:** Incorrect path or permissions

**Solution:**
```bash
# Check cron logs
grep CRON /var/log/syslog

# Test script manually
cd /var/www/html/exhibia
php update_records.php

# Verify crontab
sudo crontab -l
```

#### Issue: 404 Errors on Sub-pages

**Cause:** mod_rewrite not enabled or .htaccess not working

**Solution:**
```bash
# Enable mod_rewrite
sudo a2enmod rewrite
sudo systemctl restart apache2

# Verify .htaccess permissions
ls -la /var/www/html/exhibia/.htaccess

# Check Apache config allows .htaccess
# In VirtualHost: AllowOverride All
```

---

## Upgrading

### Backup Before Upgrade

```bash
# Backup files
cd /var/www/html
sudo tar -czf exhibia_backup_$(date +%Y%m%d).tar.gz exhibia/

# Backup database
mysqldump -u exhibia_user -p exhibia > exhibia_db_backup_$(date +%Y%m%d).sql
```

### Upgrade Process

1. Download new version
2. Extract to temporary directory
3. Copy new files over existing (preserve config.inc.php)
4. Run database migration scripts (if provided)
5. Clear cache
6. Test thoroughly
7. Monitor error logs

---

## Support

### Documentation

- Project Overview: `docs/01-PROJECT-OVERVIEW.md`
- Architecture: `docs/02-ARCHITECTURE.md`
- Security Audit: `docs/03-SECURITY-AUDIT.md`

### Logs

- Apache: `/var/log/apache2/exhibia_error.log`
- NGINX: `/var/log/nginx/exhibia_error.log`
- PHP: `/var/log/php/errors.log`
- MySQL: `/var/log/mysql/error.log`
- Node.js: `~/.forever/*.log`

### Community

- GitHub Issues: Report bugs and request features
- Documentation: Check docs folder for detailed guides

---

## Next Steps

1. Complete security hardening (see Security Audit)
2. Configure payment gateways
3. Create test auctions
4. Set up email templates
5. Customize design/branding
6. Launch marketing campaign
7. Monitor system performance

---

**Installation Complete!**

Remember to address all security vulnerabilities before accepting real users or payments.
