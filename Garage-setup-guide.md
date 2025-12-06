# Garage System Complete Setup Guide

## Overview
The Garage System allows players to store, manage, and organize their FreeCarts. It features upgradeable storage slots based on rank, role or permissions, cross-server synchronization, and progressive feature unlocking.

---

## Table of Contents
1. [Initial Configuration](#initial-config)
2. [Storage Backends](#storage-backends)
3. [Slot System](#slot-system)
4. [Garage Upgrades](#garage-upgrades)
5. [Permissions Setup](#permissions)
6. [Network Configuration](#network-config)
7. [Migration & Backup](#migration)
8. [Troubleshooting](#troubleshooting)

---

## Initial Configuration {#initial-config}

### Step 1: Enable Garage System

Edit `plugins/FreeCarts/config.yml`:
```yaml
freecarts:
  garage:
    enabled: true              # Enable garage system
    
    upgrades:
      enabled: true            # Enable upgrade progression
    
    finder:
      enabled: true            # Allow browsing other garages
      show-offline: true       # Show offline players in finder
```

**Key Settings:**
- `enabled: true` - Activates garage commands and storage
- `upgrades.enabled: true` - Requires leveling for features
- `finder.enabled: true` - Social garage browsing

### Step 2: Choose Storage Backend
```yaml
freecarts:
  database:
    enabled: false             # true for SQL, false for YAML
    storage-type: yaml         # "yaml" or "sql"
```

**Recommendations:**
- **YAML** - Single server, < 100 players
- **SQL** - Networks, > 100 players, cross-server

### Step 3: Configure Cart Limits
```yaml
freecarts:
  ownership:
    max-carts-per-player: 5    # -1 for unlimited
```

This limits carts **in the world**, not garage slots.

### Step 4: Restart Server
```bash
/stop
# Restart server
```

Check console for:
```
[FreeCarts] Garage system enabled!
[FreeCarts] Using YAML storage
```

---

## Storage Backends {#storage-backends}

### YAML Storage (Local Files)

**Advantages:**
✅ No database setup required
✅ Easy to backup (just copy files)
✅ Human-readable format
✅ Perfect for single servers

**Disadvantages:**
❌ Not suitable for networks
❌ Slower with many players
❌ No cross-server sync

**Configuration:**
```yaml
freecarts:
  database:
    enabled: false
    storage-type: yaml
```

**File Structure:**
```
plugins/FreeCarts/garage/playerdata/
├── <player-uuid-1>.yml
├── <player-uuid-2>.yml
└── <player-uuid-3>.yml
```

**Example Data File:**
```yaml
# <uuid>.yml
unlocked-slots: 3
garage-level: 2

carts:
  0: "eyJ0eXBlIjoiTUlORUNBUlQiLCJtZXRhIjp..."
  1: "eyJ0eXBlIjoiTUlORUNBUlQiLCJtZXRhIjp..."
  2: "eyJ0eXBlIjoiTUlORUNBUlQiLCJtZXRhIjp..."
```

**Backup:**
```bash
# Stop server first
cp -r plugins/FreeCarts/garage/ backups/garage-$(date +%Y%m%d)/
```

---

### SQL Storage (Database)

**Advantages:**
✅ Shared across network servers
✅ Handles large player bases
✅ Faster queries with proper indexing
✅ Real-time synchronization

**Disadvantages:**
❌ Requires MySQL/MariaDB setup
❌ More complex configuration

**Configuration:**
```yaml
freecarts:
  database:
    enabled: true
    storage-type: sql
    host: localhost
    port: 3306
    database: freecarts
    username: freecarts_user
    password: "SecurePassword123"
    table-prefix: "fc_"        # Customize for shared databases
```

**Connection Pool (Advanced):**
```yaml
freecarts:
  database:
    pool:
      maximum-size: 10         # Max concurrent connections
      minimum-idle: 2          # Keep-alive connections
      connection-timeout: 30000
      idle-timeout: 600000
      max-lifetime: 1800000
```

**Table Structure:**
```sql
-- Garage slots tracking
CREATE TABLE `fc_garage_slots` (
  `player_uuid` VARCHAR(36) NOT NULL,
  `unlocked_slots` INT NOT NULL DEFAULT 1,
  `garage_level` INT NOT NULL DEFAULT 0,
  PRIMARY KEY (`player_uuid`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- Cart storage
CREATE TABLE `fc_garage_carts` (
  `id` INT AUTO_INCREMENT PRIMARY KEY,
  `player_uuid` VARCHAR(36) NOT NULL,
  `slot_index` INT NOT NULL,
  `cart_data` TEXT NOT NULL,
  UNIQUE KEY `unique_slot` (`player_uuid`, `slot_index`),
  INDEX `idx_player` (`player_uuid`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

**Security Best Practices:**
1. Create dedicated database user
2. Grant only necessary permissions
3. Use strong passwords
4. Enable SSL for remote connections
5. Regular backups

**Setup Example (MySQL):**
```sql
-- Create database
CREATE DATABASE freecarts CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- Create user
CREATE USER 'freecarts_user'@'localhost' IDENTIFIED BY 'SecurePassword123';

-- Grant permissions
GRANT SELECT, INSERT, UPDATE, DELETE ON freecarts.* TO 'freecarts_user'@'localhost';

FLUSH PRIVILEGES;
```

---

## Slot System {#slot-system}

### Understanding Slots

Garage has **18 maximum slots** per player. Access is controlled by:
1. **Permissions** - Define maximum allowed slots
2. **Unlock Requirements** - Resources/money to unlock each slot

**Slot Access Formula:**
```
Accessible Slots = MIN(Permission Level, Unlocked Slots)
```

### Permission-Based Limits

Configure in your permission plugin:

**LuckPerms Example:**
```bash
# Default players: 1 slot
lp group default permission set freecarts.garage.slots.1 true

# VIP: 5 slots
lp group vip permission set freecarts.garage.slots.5 true

# Premium: 9 slots  
lp group premium permission set freecarts.garage.slots.9 true

# Admin: All 18 slots
lp group admin permission set freecarts.garage.slots.18 true
```

**PermissionsEx Example:**
```yaml
groups:
  default:
    permissions:
      - freecarts.garage.slots.1
  
  vip:
    permissions:
      - freecarts.garage.slots.5
  
  admin:
    permissions:
      - freecarts.garage.slots.18
```

**Available Permissions:**
```
freecarts.garage.slots.1   (default: true)
freecarts.garage.slots.2
freecarts.garage.slots.3
freecarts.garage.slots.5
freecarts.garage.slots.7
freecarts.garage.slots.9
freecarts.garage.slots.11
freecarts.garage.slots.15
freecarts.garage.slots.18  (default: op)
```

### Unlock Requirements

Edit `plugins/FreeCarts/garage/garage-slots.yml`:
```yaml
slot-unlock:
  # Slot 1 is free by default
  
  slot-2:
    material: IRON_INGOT
    amount: 10
    cost: 500.0
  
  slot-3:
    material: IRON_BLOCK
    amount: 5
    cost: 1000.0
  
  slot-4:
    material: GOLD_INGOT
    amount: 16
    cost: 1500.0
  
  slot-5:
    material: GOLD_BLOCK
    amount: 3
    cost: 2000.0
  
  slot-6:
    material: DIAMOND
    amount: 8
    cost: 3000.0
  
  slot-7:
    material: DIAMOND
    amount: 16
    cost: 5000.0
  
  slot-8:
    material: DIAMOND_BLOCK
    amount: 2
    cost: 7500.0
  
  slot-9:
    material: DIAMOND_BLOCK
    amount: 5
    cost: 10000.0
  
  slot-10:
    material: NETHERITE_INGOT
    amount: 2
    cost: 15000.0
  
  slot-11:
    material: NETHERITE_INGOT
    amount: 4
    cost: 20000.0
  
  slot-12:
    material: NETHERITE_BLOCK
    amount: 1
    cost: 25000.0
  
  slot-13:
    material: NETHERITE_BLOCK
    amount: 2
    cost: 30000.0
  
  slot-14:
    material: NETHERITE_BLOCK
    amount: 3
    cost: 40000.0
  
  slot-15:
    material: NETHERITE_BLOCK
    amount: 4
    cost: 50000.0
  
  slot-16:
    material: NETHERITE_BLOCK
    amount: 5
    cost: 75000.0
  
  slot-17:
    material: NETHERITE_BLOCK
    amount: 6
    cost: 100000.0
  
  slot-18:
    material: NETHERITE_BLOCK
    amount: 10
    cost: 150000.0
```

**Customization Options:**

**Free Unlock:**
```yaml
slot-2:
  material: none
  amount: 0
  cost: 0.0
```

**Material Only:**
```yaml
slot-2:
  material: DIAMOND
  amount: 5
  cost: 0.0
```

**Money Only:**
```yaml
slot-2:
  material: none
  amount: 0
  cost: 1000.0
```

**Reload After Changes:**
```bash
/freecart reload
```

---

## Garage Upgrades {#garage-upgrades}

### Understanding Upgrade Levels

Garage upgrades unlock customization features progressively:

| Level | Feature Unlocked | Default Cost |
|-------|------------------|--------------|
| **0** | Basic garage | Free |
| **1** | Cart Renaming | 1000 |
| **2** | Name Color Customization | 2500 |
| **3** | Custom Lore | 5000 |
| **4** | Paint Customization | 10000 |

### Configuring Upgrades

Edit `plugins/FreeCarts/garage/garage-upgrades.yml`:
```yaml
garage-upgrades:
  level-1:
    material: IRON_BLOCK
    amount: 5
    cost: 1000.0
    unlocks: "Cart Renaming"
  
  level-2:
    material: GOLD_BLOCK
    amount: 5
    cost: 2500.0
    unlocks: "Name Color Customization"
  
  level-3:
    material: DIAMOND_BLOCK
    amount: 3
    cost: 5000.0
    unlocks: "Custom Lore"
  
  level-4:
    material: NETHERITE_BLOCK
    amount: 2
    cost: 10000.0
    unlocks: "Paint Customization"
```

**Customization Examples:**

**Easy Mode:**
```yaml
garage-upgrades:
  level-1:
    material: IRON_INGOT
    amount: 10
    cost: 100.0
    unlocks: "Cart Renaming"
  
  level-2:
    material: GOLD_INGOT
    amount: 10
    cost: 500.0
    unlocks: "Name Color Customization"
```

**Hard Mode:**
```yaml
garage-upgrades:
  level-1:
    material: DIAMOND_BLOCK
    amount: 10
    cost: 5000.0
    unlocks: "Cart Renaming"
  
  level-4:
    material: NETHERITE_BLOCK
    amount: 32
    cost: 50000.0
    unlocks: "Paint Customization"
```

**Money Only:**
```yaml
garage-upgrades:
  level-1:
    material: none
    amount: 0
    cost: 10000.0
    unlocks: "Cart Renaming"
```

### Disabling Upgrades

To give all players all features immediately:
```yaml
freecarts:
  garage:
    upgrades:
      enabled: false         # Disable upgrade system
```

**Effect:**
- All customization features unlocked for everyone
- No upgrade menu in garage

---

## Permissions Setup {#permissions}

### Core Permissions
```yaml
freecarts.garage:
  description: Access garage system
  default: true

freecarts.garage.slots.X:
  description: Maximum X slots allowed
  default: varies  # slots.1 = true, others = false

freecarts.admin:
  description: View all garages, bypass costs
  default: op
```

### Recommended Permission Groups

**Default Players:**
```yaml
permissions:
  - freecarts.garage
  - freecarts.garage.slots.1
  - freecarts.use
  - freecarts.delivery
```

**VIP Tier:**
```yaml
permissions:
  - freecarts.garage.slots.5
  - freecarts.fuel.infinite      # Free refueling without cost
  - freecarts.bypass.cartlimit   # Can place Unlimited carts in world
```

**Premium Tier:**
```yaml
permissions:
  - freecarts.garage.slots.9
  - freecarts.fuel.infinite
  - freecarts.bypass.cartlimit
```

**Staff:**
```yaml
permissions:
  - freecarts.garage.slots.18
  - freecarts.admin
  - freecarts.admin.*
```

### LuckPerms Full Setup
```bash
# Create groups
lp creategroup default
lp creategroup vip
lp creategroup premium
lp creategroup staff

# Default group
lp group default permission set freecarts.garage true
lp group default permission set freecarts.garage.slots.1 true
lp group default permission set freecarts.use true

# VIP group
lp group vip parent add default
lp group vip permission set freecarts.garage.slots.5 true
lp group vip permission set freecarts.fuel.infinite true

# Premium group
lp group premium parent add vip
lp group premium permission set freecarts.garage.slots.9 true
lp group premium permission set freecarts.bypass.cartlimit true

# Staff group
lp group staff permission set freecarts.garage.slots.18 true
lp group staff permission set freecarts.admin true

# Assign users
lp user PlayerName parent set vip
```

---

## Network Configuration {#network-config}

### Multi-Server Garage Sync

Enable shared garage across multiple servers:

**Requirements:**
- MySQL/MariaDB database (accessible from all servers)
- Same FreeCarts version on all servers
- Network connectivity between servers and DB

### Configuration

**On EACH server, edit `config.yml`:**
```yaml
freecarts:
  database:
    enabled: true
    storage-type: sql
    host: mysql.yournetwork.com     # Central database
    port: 3306
    database: freecarts_network
    username: freecarts_user
    password: "YourSecurePassword"
    table-prefix: "fc_"              # Same on all servers!
```

**Key Points:**
- ✅ All servers must use **SAME** database
- ✅ All servers must have **SAME** `table-prefix`
- ✅ Database must be accessible from all servers
- ❌ Don't mix YAML and SQL on same network

### Separate Cart Inventories Per Server

For shared garage but separate cart storage contents:
```yaml
freecarts:
  multi-server:
    enabled: true
    server-name: "survival"          # UNIQUE per server!
```

**Example Network:**
```yaml
# Survival server
server-name: "survival"

# Creative server
server-name: "creative"

# Minigames server
server-name: "minigames"
```

**How It Works:**
1. Player accesses garage on **Survival** server
2. Garage shows all stored carts (shared)
3. Cart storage inventory = **Survival** items
4. Player moves to **Creative** server
5. Same garage, same carts
6. Cart storage inventory = **Creative** items

**Use Case:**
- Prevent item duplication across servers
- Keep economy balanced per-server
- Share cart collection across network

**Disable Separate Inventories:**
```yaml
freecarts:
  multi-server:
    enabled: false                   # Cart storage syncs too
```

### Testing Network Setup

**1. Verify Database Connection:**
```bash
# On each server console
/freecart admin dbstats
```

Expected output:
```
Database Statistics:
Connection Pool: Active: 1, Idle: 2, Total: 10, Waiting: 0
Connection Test: ✓ Success
```

**2. Test Garage Sync:**
1. Login to Server A
2. Store a cart in garage
3. Logout
4. Login to Server B
5. Open garage - cart should appear

**3. Test Storage Separation (if enabled):**
1. Put items in cart storage on Server A
2. Move to Server B
3. Check cart storage - should be empty
4. Return to Server A - items reappear

---

## Migration & Backup {#migration}

### YAML to SQL Migration

**Step 1: Backup YAML Data**
```bash
# Stop all servers
cp -r plugins/FreeCarts/garage/ backups/garage-yaml-$(date +%Y%m%d)/
```

**Step 2: Configure Database**
```yaml
freecarts:
  database:
    enabled: true
    storage-type: sql
    # ... connection details
```

**Step 3: Start Server**
```bash
# Database tables are created automatically
```

**Step 4: Import Data**
```bash
/freecart import
```

**Output:**
```
Importing garage data from YAML to SQL...
Processed 45 players
- Imported 45 garage configurations
- Imported 123 stored carts
✓ Migration complete!
```

**Step 5: Verify**
```bash
# Check a few players
/freecart garage PlayerName
```

**Step 6: Backup YAML (Keep as Backup)**
```bash
# Don't delete YAML files immediately
# Keep for 1-2 weeks in case of issues
```

---

### SQL to YAML Migration

**Step 1: Backup Database**
```bash
mysqldump -u freecarts_user -p freecarts > backups/freecarts-$(date +%Y%m%d).sql
```

**Step 2: Export Data**
```bash
/freecart export
```

**Output:**
```
Exporting garage data from SQL to YAML...
Processed 45 players
- Exported 45 garage configurations
- Exported 123 stored carts
✓ Export complete!
```

**Step 3: Verify Files Created**
```bash
ls -la plugins/FreeCarts/garage/playerdata/
```

**Step 4: Switch to YAML**
```yaml
freecarts:
  database:
    enabled: false
    storage-type: yaml
```

**Step 5: Restart Server**
```bash
/stop
# Restart
```

---

### Regular Backups

**YAML Backup Script:**
```bash
#!/bin/bash
# backup-garage.sh

DATE=$(date +%Y%m%d-%H%M%S)
BACKUP_DIR="/backups/freecarts"
PLUGIN_DIR="/server/plugins/FreeCarts"

mkdir -p "$BACKUP_DIR"
tar -czf "$BACKUP_DIR/garage-$DATE.tar.gz" "$PLUGIN_DIR/garage/"

# Keep only last 7 days
find "$BACKUP_DIR" -name "garage-*.tar.gz" -mtime +7 -delete

echo "Backup completed: garage-$DATE.tar.gz"
```

**SQL Backup Script:**
```bash
#!/bin/bash
# backup-database.sh

DATE=$(date +%Y%m%d-%H%M%S)
BACKUP_DIR="/backups/freecarts-sql"
DB_NAME="freecarts"
DB_USER="freecarts_user"
DB_PASS="YourPassword"

mkdir -p "$BACKUP_DIR"
mysqldump -u $DB_USER -p$DB_PASS $DB_NAME > "$BACKUP_DIR/freecarts-$DATE.sql"
gzip "$BACKUP_DIR/freecarts-$DATE.sql"

# Keep only last 14 days
find "$BACKUP_DIR" -name "freecarts-*.sql.gz" -mtime +14 -delete

echo "Database backup completed: freecarts-$DATE.sql.gz"
```

**Cron Setup:**
```bash
# Edit crontab
crontab -e

# Add daily backup at 3 AM
0 3 * * * /path/to/backup-garage.sh
0 3 * * * /path/to/backup-database.sh
```

---

## Troubleshooting {#troubleshooting}

### Common Issues

#### Issue: "Garage is full" but slots should be unlocked

**Diagnosis:**
```bash
# Check player's permissions
/lp user PlayerName permission check freecarts.garage.slots.X

# Check unlocked slots
SELECT unlocked_slots FROM fc_garage_slots WHERE player_uuid='<uuid>';
```

**Solutions:**
1. Verify permission is set correctly
2. Check if player needs to unlock more slots
3. Ensure permission number matches unlocked slots

---

#### Issue: Carts not appearing in garage

**Symptoms:**
- Garage opens but shows empty
- "No carts" message

**Diagnosis:**
1. Check storage backend:
```bash
/freecart admin dbstats     # For SQL
ls plugins/FreeCarts/garage/playerdata/  # For YAML
```

2. Check console for errors during garage open

**Solutions:**
- **YAML**: Verify `.yml` file exists for player
- **SQL**: Check database connection
- Run `/freecart reload`
- Check for data corruption (restore from backup)

---

#### Issue: Database connection errors

**Symptoms:**
```
[FreeCarts] Failed to connect to database: Communications link failure
```

**Solutions:**
1. Verify MySQL is running:
```bash
systemctl status mysql
```

2. Test connection manually:
```bash
mysql -h localhost -u freecarts_user -p freecarts
```

3. Check firewall rules (for remote DB)
4. Verify credentials in config.yml
5. Check MySQL user permissions:
```sql
SHOW GRANTS FOR 'freecarts_user'@'localhost';
```

---

#### Issue: Carts disappearing from garage

**Symptoms:**
- Cart stored successfully
- Disappears after restarting or switching servers

**Diagnosis:**
1. Check if multi-server is enabled:
```yaml
freecarts:
  multi-server:
    enabled: true
```

2. Verify server-name is unique per server

**Solutions:**
- Ensure `server-name` is different on each server
- Check database for cart data:
```sql
SELECT * FROM fc_garage_carts WHERE player_uuid='<uuid>';
```
- Restore from backup if data loss occurred

---

#### Issue: Upgrade menu not showing

**Symptoms:**
- Can't see upgrade button in garage
- Features locked despite having resources

**Solutions:**
1. Check if upgrades enabled:
```yaml
freecarts:
  garage:
    upgrades:
      enabled: true
```

2. Verify `garage-upgrades.yml` exists
3. Run `/freecart reload`
4. Check console for config errors

---

#### Issue: Permission errors

**Symptoms:**
```
You can only unlock slots in your own garage!
```

**Solutions:**
- Player trying to unlock slots in someone else's garage
- Use `/freecart garage` to open own garage first
- Admin can use `/freecart garage PlayerName` to view others

---

### Performance Optimization

**For Large Networks:**

**1. Increase Connection Pool:**
```yaml
freecarts:
  database:
    pool:
      maximum-size: 20        # Increase for more concurrent players
      minimum-idle: 5
```

**2. Index Optimization:**
```sql
-- Add indexes for faster queries
CREATE INDEX idx_garage_player ON fc_garage_slots(player_uuid);
CREATE INDEX idx_cart_player ON fc_garage_carts(player_uuid);
CREATE INDEX idx_cart_slot ON fc_garage_carts(player_uuid, slot_index);
```

**3. Regular Maintenance:**
```sql
-- Optimize tables monthly
OPTIMIZE TABLE fc_garage_slots;
OPTIMIZE TABLE fc_garage_carts;

-- Analyze tables for query optimization
ANALYZE TABLE fc_garage_slots;
ANALYZE TABLE fc_garage_carts;
```

**4. Monitor Performance:**
```bash
# Check slow queries
/freecart admin dbstats

# MySQL slow query log
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 2;  # Log queries taking >2 seconds
```

---

## Best Practices

### Configuration
✅ Start with YAML for testing
✅ Backup before enabling SQL
✅ Use strong database passwords
✅ Set reasonable unlock costs
✅ Balance slot unlocks with progression

### Permissions
✅ Create clear permission tiers
✅ Document permission structure
✅ Test with different ranks
✅ Avoid giving everyone slots.18

### Network Setup
✅ Use dedicated database server
✅ Enable connection pooling
✅ Monitor database performance
✅ Regular backups (daily minimum)
✅ Test migration before production

### Player Experience
✅ Clear progression path
✅ Reasonable unlock costs
✅ Helpful error messages
✅ Tutorial or guide for players
✅ Announce features in-game

---

## Support

- **Discord**: [Mavenverse](https://discord.com/invite/RkvtGfGEfe)

---

*Last Updated: November 2025 | FreeCarts v1.2+*