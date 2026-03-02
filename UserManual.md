# SMTP Relay User Manual

## 📋 Table of Contents
1. [Introduction](#introduction)
2. [Quick Start Guide](#quick-start-guide)
3. [Configuration Guide](#configuration-guide)
4. [Windows Usage](#windows-usage)
5. [Linux Usage](#linux-usage)
6. [Queue System](#queue-system)
7. [Troubleshooting](#troubleshooting)
8. [Advanced Features](#advanced-features)
9. [FAQs](#faqs)
10. [Support and Resources](#support-and-resources)
11. [Conclusion](#conclusion)

## Introduction

SMTP Relay is a professional email relay server that acts as a local SMTP server and forwards emails to external SMTP services like Office 365 or any SMTP server. It supports queuing, retry logic, and cross-platform operation.

### Key Features
- **Local SMTP Server**: Accepts emails on port 1025 (configurable)
- **Office 365 Relay**: Supports OAuth2 authentication for Office 365
- **External SMTP Relay**: Can relay to any SMTP server
- **Email Queuing**: Persistent queue with automatic retry
- **Cross-Platform**: Windows (GUI & Console), Linux (x64, ARM, ARM64)
- **Professional Logging**: Windows SMTP format compatible logs
- **System Tray Integration**: Windows GUI with system tray

## Quick Start Guide

### For Windows Users
1. **Download the binary**: Use `smtp-relay-windows.exe`
2. **Create configuration**: Copy `config.yaml.example` to `config.yaml` and edit it
3. **Run the application**: Double-click `smtp-relay-windows.exe`
4. **Check system tray**: Look for the SMTP Relay icon in your system tray
5. **Start the server**: Right-click the system tray icon → "Start Server"
6. **Send test email**: Use your email client to send to `localhost:1025`

### For Linux Users
1. **Download the binary**: Use appropriate binary
   - `smtp-relay-linux` for 64-bit Linux
   - `smtp-relay-linux-arm` for Raspberry Pi (ARM)
   - `smtp-relay-linux-arm64` for ARM64 systems
2. **Make executable**: `chmod +x smtp-relay-linux`
3. **Create configuration**: Copy `config.yaml.example` to `config.yaml` and edit it
4. **Run the server**: `./smtp-relay-linux`
5. **Send test email**: Use `sendmail` or your email client to send to `localhost:1025`

## Configuration Guide

### Configuration File Structure
Create a `config.yaml` file in the same directory as the executable:

```yaml
# SMTP Relay Configuration
# Save this as config.yaml in the application directory

server:
  listen_addr: ":1025"          # Local listening address/port
  domain: "localhost"           # EHLO/HELO domain
  max_message_bytes: 10485760   # 10 MiB maximum message size

tls:
  enabled: true                 # Enable STARTTLS for local SMTP server
  cert_file: "server.crt"       # TLS certificate file (PEM format)
  key_file:  "server.key"       # TLS private key file (PEM format)

accepted_domains:
  - example.com                 # Only accept emails for these domains
  - yourdomain.com             # Add your organization's domains

# Relay Configuration
relay:
  type: "smtp"  # "office365" or "smtp"
  
  # Office 365 Configuration (used when type: "office365")
  office365:
    client_id: "your-azure-app-client-id"
    client_secret: "your-azure-app-client-secret"
    tenant_id: "your-tenant-id-or-common"
    username: "relay@yourdomain.com"
    host: "smtp.office365.com"
    port: "587"
  
  # External SMTP Configuration (used when type: "smtp")
  smtp:
    host: "smtp.yourdomain.com"
    port: "25"                    # 587 for STARTTLS, 465 for SSL/TLS
    username: ""                  # SMTP username (empty for no auth)
    password: ""                  # SMTP password
    auth_type: "plain"            # "plain", "login", or "none"
    use_tls: false                # Use TLS/STARTTLS for connection
    insecure: true                # Skip certificate verification

logging:
  level: info                     # debug, info, warn, error
  file: "logs/smtp-relay.log"     # Log file path
  max_size: 10                    # Maximum log file size in MB
  max_files: 5                    # Maximum number of rotated log files

# Queue Configuration
queue:
  enabled: true                    # Enable email queuing system
  max_retries: 3                   # Maximum retry attempts
  retry_interval: 1                # Base retry interval in minutes
  save_sent_emails: true           # Save sent emails to disk
  cleanup_sent_after_hours: 24     # Cleanup sent emails after X hours
  cleanup_sent_after_minutes: 0    # Cleanup after X minutes (overrides hours)
  cleanup_badmail_after_days: 7    # Cleanup badmail after X days
```

### Configuration Details

#### Server Configuration
- `listen_addr`: The port where the local SMTP server listens (default: `:1025`)
- `domain`: The domain announced in EHLO/HELO commands
- `max_message_bytes`: Maximum email size (default: 10MB)

#### TLS Configuration
- Generate self-signed certificate:
  ```bash
  openssl req -x509 -newkey rsa:4096 -keyout server.key -out server.crt -days 365 -nodes
  ```

#### Accepted Domains
- Only emails sent to these domains will be accepted
- Add your organization's email domains
- Example: `["company.com", "department.company.com"]`

#### Relay Types

##### Office 365 Relay
1. **Create Azure App Registration**:
   - Go to Azure Portal → Azure Active Directory → App Registrations
   - Create new registration
   - Add API permission: `SMTP.Send` (Application permission)
   - Create client secret

2. **Configuration**:
   - `client_id`: Application (client) ID from Azure
   - `client_secret`: Client secret value
   - `tenant_id`: Directory (tenant) ID or "common"
   - `username`: Office 365 account for sending emails

##### External SMTP Relay
- Supports any SMTP server
- Authentication types: `plain`, `login`, or `none`
- TLS/STARTTLS support
- Insecure mode for self-signed certificates

#### Queue Configuration
- `enabled`: Enable/disable queuing system
- `max_retries`: Number of retry attempts (exponential backoff)
- `retry_interval`: Base interval in minutes (1, 4, 9 minutes for 3 retries)
- `save_sent_emails`: Save sent emails to disk for debugging
- Cleanup settings control automatic removal of old files

## Windows Usage

### GUI Application (System Tray)
1. **Starting the Application**:
   - Double-click `smtp-relay-windows.exe`
   - Application runs in system tray (notification area)

2. **System Tray Menu**:
   - **Start Server**: Start the SMTP relay server
   - **Stop Server**: Stop the SMTP relay server
   - **Restart Server**: Restart the SMTP relay server
   - **Developer Credits**: Show application information
   - **Quit**: Exit the application

3. **Auto-start Feature**:
   - Application automatically attempts to start the server on launch
   - If configuration is missing, shows error message

4. **Logging**:
   - Logs are saved to `logs/smtp-relay.log`
   - Windows Event Log compatible format

### Console Application
1. **Starting the Server**:
   ```bash
   smtp-relay-windows-console.exe
   ```

2. **Command Line Options**:
   ```bash
   # Specify config file
   smtp-relay-windows-console.exe -config custom-config.yaml
   
   # Run in foreground
   smtp-relay-windows-console.exe -foreground
   ```

3. **Stopping the Server**:
   - Press `Ctrl+C` in the console
   - Or send SIGTERM signal

## Linux Usage

### Running as Service

#### Systemd Service (Recommended)
Create `/etc/systemd/system/smtp-relay.service`:
```ini
[Unit]
Description=SMTP Relay Server
After=network.target

[Service]
Type=simple
User=smtp-relay
Group=smtp-relay
WorkingDirectory=/opt/smtp-relay
ExecStart=/opt/smtp-relay/smtp-relay-linux
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Setup steps:
```bash
# Create user and directory
sudo useradd -r -s /bin/false smtp-relay
sudo mkdir -p /opt/smtp-relay
sudo chown smtp-relay:smtp-relay /opt/smtp-relay

# Copy files
sudo cp smtp-relay-linux /opt/smtp-relay/
sudo cp config.yaml /opt/smtp-relay/

# Enable and start service
sudo systemctl daemon-reload
sudo systemctl enable smtp-relay
sudo systemctl start smtp-relay

# Check status
sudo systemctl status smtp-relay

# View logs
sudo journalctl -u smtp-relay -f
```

## Queue System

### How Queue Works
1. **Email Reception**: Local SMTP server accepts emails
2. **Queue Storage**: Emails are saved to `queue/` directory as JSON files
3. **Immediate Attempt**: First delivery attempt happens immediately
4. **Retry Logic**: Failed emails are retried with exponential backoff
5. **Badmail Handling**: After max retries, emails moved to `badmail/` directory
6. **Sent Email Storage**: Successful emails saved to `sent/` directory (if enabled)
7. **Cleanup**: Old files automatically removed based on configuration

### Queue Directory Structure
```
queue/
├── queue/          # Pending emails (JSON files)
├── sent/           # Successfully sent emails (if save_sent_emails: true)
└── badmail/        # Failed emails after max retries
```

### Queue Configuration Examples

#### Basic Queue (Default)
```yaml
queue:
  enabled: true
  max_retries: 3
  retry_interval: 1
  save_sent_emails: true
  cleanup_sent_after_hours: 24
  cleanup_badmail_after_days: 7
```

#### No Sent Email Storage
```yaml
queue:
  enabled: true
  save_sent_emails: false  # Don't save sent emails
  # cleanup settings ignored when save_sent_emails: false
```

#### Aggressive Retry
```yaml
queue:
  enabled: true
  max_retries: 5           # 5 retry attempts
  retry_interval: 2        # Base 2 minutes (2, 8, 18, 32, 50 minutes)
```

#### Fast Cleanup
```yaml
queue:
  enabled: true
  save_sent_emails: true
  cleanup_sent_after_minutes: 30  # Cleanup after 30 minutes
  cleanup_badmail_after_days: 1   # Cleanup badmail after 1 day
```

### Queue Statistics
The application logs queue statistics:
```
[localhost] Queue stats: queued=5, badmail=2, sent=15
```

## Troubleshooting

### Common Issues

#### 1. "Failed to read config" Error
**Problem**: Configuration file not found or invalid
**Solution**:
```bash
# Check if config.yaml exists
ls -la config.yaml

# Verify YAML syntax
yamllint config.yaml

# Check file permissions
chmod 644 config.yaml
```

#### 2. "Port already in use" Error
**Problem**: Port 1025 is already being used
**Solution**:
```bash
# Check what's using the port
netstat -ano | findstr :1025  # Windows
lsof -i :1025                 # Linux/Mac

# Change port in config.yaml
server:
  listen_addr: ":1026"  # Use different port
```

#### 3. Office 365 Authentication Failed
**Problem**: Cannot authenticate with Office 365
**Solution**:
1. Verify Azure App Registration has `SMTP.Send` permission
2. Check client secret hasn't expired
3. Verify tenant ID is correct
4. Ensure username has sending permissions

#### 4. Queue Not Working
**Problem**: Emails not being queued
**Solution**:
```yaml
# Enable queue in config.yaml
queue:
  enabled: true

# Check queue directory exists and is writable
ls -la queue/
chmod 755 queue/
```

#### 5. Cleanup Not Working
**Problem**: Old files not being removed
**Solution**:
```yaml
# Enable sent email saving
queue:
  save_sent_emails: true
  
# Set cleanup interval
cleanup_sent_after_hours: 24
# OR
cleanup_sent_after_minutes: 60
```

### Log Analysis

#### Log Location
- **Windows**: `logs/smtp-relay.log`
- **Linux**: `logs/smtp-relay.log` or journalctl

#### Common Log Messages
```
# Server started
[localhost] SMTP server listening on :1025

# Email accepted
[localhost] Inbound relay accepted: FROM=<sender@example.com> TO=<recipient@example.com> SIZE=1024

# Email queued
[localhost] Email queued for delivery: FROM=<sender@example.com> TO=<recipient@example.com> SIZE=1024 ID=abc123

# Email sent
[localhost] Outbound relay completed: FROM=<sender@example.com> TO=<recipient@example.com>

# Queue cleanup
[localhost] Cleaned up 5 old sent files (older than 24h0m0s)
```

#### Debug Mode
Enable detailed logging:
```yaml
logging:
  level: debug  # Change from 'info' to 'debug'
```

### Performance Issues

#### High Memory Usage
**Solution**:
```yaml
server:
  max_message_bytes: 5242880  # Reduce from 10MB to 5MB
```

#### Slow Email Processing
**Solution**:
```yaml
queue:
  max_retries: 2  # Reduce retry attempts
  retry_interval: 5  # Increase retry interval
```

## Advanced Features

### Multiple Configuration Files
```bash
# Use different config file
smtp-relay-linux -config production.yaml

# Environment-specific configs
cp config.yaml config-dev.yaml
cp config.yaml config-prod.yaml
```

### Environment Variables
Override configuration with environment variables:
```bash
# Set Office 365 credentials
export OFFICE365_CLIENT_ID="your-client-id"
export OFFICE365_CLIENT_SECRET="your-client-secret"
export OFFICE365_TENANT_ID="your-tenant-id"

# Set SM