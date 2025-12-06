# Cart Custom Model Creation with Blockbench

## Overview
This comprehensive guide covers creating custom 3D cart models using Blockbench and integrating them into FreeCarts with custom model data.

## Requirements
- **Blockbench**: [Download Free](https://www.blockbench.net/)
- **FreeCarts**: v1.2 or higher
- **Minecraft**: 1.17+
- **Basic Minecraft resource pack knowledge**

---

## Table of Contents
1. [Understanding the System](#understanding)
2. [Blockbench Setup](#blockbench-setup)
3. [Creating Your Cart Model](#creating-model)
4. [Exporting and Setup](#exporting)
5. [Resource Pack Configuration](#resource-pack)
6. [Plugin Configuration](#plugin-config)
7. [Testing Your Model](#testing)
8. [Paint Color Variants](#paint-variants)
9. [Troubleshooting](#troubleshooting)

---

## Understanding the System {#understanding}

### How Cart Models Work

FreeCarts uses **Custom Model Data** + **Armor Stands** to display 3D models:

```
[Player] rides → [Armor Stand (invisible)] rides → [Minecart]
                  ↓
            Wears carved pumpkin helmet
            with custom_model_data
                  ↓
            Your 3D model displays!
```

**Key Components:**
1. **3D Model** - Created in Blockbench
2. **Custom Model Data** - Unique integer ID (e.g., 11189801)
3. **Resource Pack** - Contains model files and textures
4. **Plugin Config** - Maps model IDs to cart variants

### Model Naming Convention

```
<base_name>_<color>
```

**Examples:**
- `simple_blue` - Simple cart, blue variant
- `simple_red` - Simple cart, red variant
- `hatchback_black` - Hatchback, black variant
- `racing_yellow` - Racing cart, yellow variant

**Rules:**
- Base name identifies the model type
- Color suffix must match `paint_colors.yml`
- Use lowercase with underscores
- Keep names under 32 characters

---

## Creating Your Cart Model {#creating-model}

### Project Setup

**Step 1: Create New Project**
1. **File** → **New** → **Java Block/Item**
2. Project Name: `cart_model_blue` (example)
3. Resolution: 16x16 (Minecraft standard)
4. Click **Confirm**

**Important Settings:**
- **Texture Size**: 16x16 or 32x32 (power of 2)

### Step 2: Understanding the Canvas

**Coordinate System:**
```
     Y (Up)
     |
     |
     +------ X (Right)
    /
   /
  Z (Forward)
```

**Size Reference:**
- 1 Blockbench unit = 1 pixel
- 16 units = 1 full Minecraft block
- Minecart hitbox: ~16x8x16 (WxHxD)

**Recommended Cart Dimensions:**
```
Width (X):  12-20 units
Height (Y): 6-12 units
Depth (Z):  16-24 units
```

### Step 3: Building the Cart Base

**Create Main Body:**
1. Click **Add Cube** (or press CTRL+B)
2. Set dimensions: 16x6x20 (basic cart body)
3. Position: Center at origin (0, 0, 0)
4. Name: "cart_body"

**Add Wheels (Example):**
1. Add cube: 4x4x4
2. Position: Front-left (-6, -3, 8)
3. Duplicate (CTRL+D) for other wheels
4. Name wheels: "wheel_fl", "wheel_fr", "wheel_bl", "wheel_br"

**Add Details:**
- Seats (cubes with different heights)
- Bumpers (thin rectangles)
- Decorative elements
- Lights or accessories

**Tips:**
- Use symmetry (CTRL+D to duplicate and mirror)
- Keep total cubes under 50 for performance
- Test visibility from player perspective (eye level ~24 units up)

### Step 4: UV Mapping and Texturing

**Create Texture:**
1. Go to **Paint** tab
2. Click **Create Texture**
3. Name: `cart_blue` (matches variant)
4. Size: 32x32 (recommended) or 64x64 for details
5. Click **Confirm**

**Assign UV Mapping:**
1. Select all cubes (CTRL+A)
2. Go to **UV** tab
3. Click **Auto UV**
4. Adjust UV faces manually if needed

**Paint Your Texture:**
- Select **Paint** tab
- Use color palette for base color
- Add gradients, shading, details
- Keep design simple for clarity
- Use contrasting colors for visibility

**Color Recommendations:**
```
Blue Cart:   #2E86DE (main), #1B62B5 (shading)
Red Cart:    #E74C3C (main), #C0392B (shading)
Black Cart:  #2C3E50 (main), #1A252F (shading)
Green Cart:  #27AE60 (main), #1E8449 (shading)
Yellow Cart: #F39C12 (main), #D68910 (shading)
```

### Step 5: Model Rotation and Position

**Adjust Display Settings:**
1. Go to **Display** tab
2. Select **Head** (armor stand head slot)
3. Adjust settings:

```json
"head": {
  "rotation": [0, 0, 0],
  "translation": [0, 13, 0],
  "scale": [1, 1, 1]
}
```

**Fine-Tuning:**
- **Translation Y**: Controls height above armor stand
  - Default: 13-15 units
  - Higher = cart floats more
  - Lower = cart closer to ground
- **Scale**: Uniform scaling
  - 1.0 = normal size
  - 1.2 = 20% larger
  - 0.8 = 20% smaller
- **Rotation**: Usually [0, 0, 0]
  - Only adjust if model faces wrong way

### Step 6: Add Detail Elements (Optional)

**Steering Wheel:**
```
Size: 2x2x1
Position: Center-front, higher than body
```

**Headlights:**
```
Size: 2x1x1
Position: Front corners
Material: Bright yellow/white texture
```

**Exhaust Pipe:**
```
Size: 1x1x4
Position: Rear-bottom
```

**Seat Details:**
```
Size: 8x2x8
Position: Center, slightly elevated
```

---

## Exporting and Setup {#exporting}

### Export Model from Blockbench

**Step 1: Export JSON**
1. **File** → **Export** → **Export Block/Item Model**
2. Save as: `cart_blue.json`
3. Location: Your resource pack folder (temporary)

**Step 2: Export Texture**
1. Go to **Paint** tab
2. Click **Save Texture**
3. Save as: `cart_blue.png`
4. Location: Same folder as model

**Verify Exports:**
- `cart_blue.json` - Model geometry
- `cart_blue.png` - Texture file

### Step 3: Prepare Files

**Check JSON Structure:**
```json
{
  "textures": {
    "0": "item/carts/cart_blue",
    "particle": "item/carts/cart_blue"
  },
  "elements": [
    {
      "from": [0, 0, 0],
      "to": [16, 6, 20],
      "faces": {...}
    },
    ...
  ],
  "display": {
    "head": {
      "rotation": [0, 0, 0],
      "translation": [0, 13, 0],
      "scale": [1, 1, 1]
    }
  }
}
```

**Fix Texture Paths (if needed):**
- Change `"texture"` to `"item/carts/cart_blue"`
- Ensure particle texture is set

---

## Resource Pack Configuration {#resource-pack}

### Resource Pack Structure

```
MyServerPack/
├── pack.mcmeta
├── pack.png
└── assets/
    └── minecraft/
        ├── models/
        │   └── item/                    (required for 1.17 - 1.21.2)
        │   |   ├── carved_pumpkin.json
        │   |   ├── minecart.json        (optional)
        │   └── carts/
        │       ├── cart_blue.json
        │       ├── cart_red.json
        │       ├── cart_black.json
        │       └── ...
        └── textures/
        |   └── item/
        |       └── carts/
        |           ├── cart_blue.png
        |           ├── cart_red.png
        |           ├── cart_black.png
        |           └── ...
        ├── items/                       (required for 1.21.3+)
        │      ├── carved_pumpkin.json
        │      ├── minecart.json         (optional)

```

### Step 1: Create Base Structure

**Create Folders:**
```bash
MyServerPack/
  assets/minecraft/models/carts/
  assets/minecraft/textures/item/carts/
```

**Add pack.mcmeta:**
```json
{
  "pack": {
    "pack_format": 36,
    "description": "FreeCarts Custom Models"
  }
}
```

**Pack Format by Version:**
- Check [Link](https://minecraft.wiki/w/Pack_format) for appropriate resource pack format version for your client version.

### Step 2: Move Model Files

**Copy Files:**
1. Move `cart_blue.json` → `models/carts/`
2. Move `cart_blue.png` → `textures/item/carts/`

**Repeat for Each Color Variant:**
- `cart_red.json` + `cart_red.png`
- `cart_black.json` + `cart_black.png`
- `cart_green.json` + `cart_green.png`
- etc.

### Step 3: Configure Carved Pumpkin Override

**Create/Edit: `models/item/carved_pumpkin.json`**

```json
{
  "parent": "minecraft:item/generated",
  "textures": {
    "layer0": "minecraft:item/carved_pumpkin"
  },
  "overrides": [
    {
      "predicate": {
        "custom_model_data": 11189801
      },
      "model": "item/carts/cart_blue"
    },
    {
      "predicate": {
        "custom_model_data": 11189802
      },
      "model": "item/carts/cart_black"
    },
    {
      "predicate": {
        "custom_model_data": 11189803
      },
      "model": "item/carts/cart_green"
    },
    {
      "predicate": {
        "custom_model_data": 11189804
      },
      "model": "item/carts/cart_red"
    },
    {
      "predicate": {
        "custom_model_data": 11189805
      },
      "model": "item/carts/cart_yellow"
    },
    {
      "predicate": {
        "custom_model_data": 11189806
      },
      "model": "item/carts/cart_purple"
    }
  ]
}
```

**Custom Model Data Guidelines:**
- Use unique integers (avoid conflicts)
- Recommended range: 11189800 - 11199999
- Sequential numbers for variants
- Document your ID ranges

### Step 4: Optional - Minecart Override

**For inventory display: `models/item/minecart.json`**

```json
{
  "parent": "minecraft:item/generated",
  "textures": {
    "layer0": "minecraft:item/minecart"
  },
  "overrides": [
    {
      "predicate": {
        "custom_model_data": 11189801
      },
      "model": "item/carts/cart_blue"
    },
    ....
  ]
}
```

**Note:** This shows your 3D model when cart is in inventory/hand.

---

## Plugin Configuration {#plugin-config}

### Step 1: Configure models.yml

**Location:** `plugins/FreeCarts/models/carts/models.yml`

**Add Your Models:**
```yaml
models:
  # Simple cart variants
  simple_blue:
    name: "Simple Blue"
    custom-model-data: 11189801
  
  simple_black:
    name: "Simple Black"
    custom-model-data: 11189802
  
  # Hatchback variants
  hatchback_blue:
    name: "Hatchback Blue"
    custom-model-data: 11189807
  
  hatchback_black:
    name: "Hatchback Black"
    custom-model-data: 11189808
  
  # Add more as needed...
```

**Field Descriptions:**
- **Model ID** (key): Must match naming convention
- **name**: Display name in game
- **custom-model-data**: Integer ID from resource pack

### Step 2: Verify Configuration

**Check Syntax:**
```bash
# In-game
/freecart model list
```

**Expected Output:**
```
Available Models:
- Simple Blue (ID: simple_blue)
- Simple Black (ID: simple_black)
- Simple Green (ID: simple_green)
- Hatchback Blue (ID: hatchback_blue)
...
```

### Step 3: Reload Plugin

```bash
/freecart reload
```

**Verify:**
- No errors in console
- Models appear in `/freecart model list`
- Resource pack is active on client

---

## Testing Your Model {#testing}

### Step 1: Install Resource Pack

**Server-Side (Automatic):**
1. Upload pack to hosting (Dropbox, GitHub, etc.)
2. Get direct download link
3. Add to `server.properties`:
```properties
resource-pack=https://your-url.com/pack.zip
resource-pack-sha1=<SHA1 hash>
require-resource-pack=true
```
4. Restart server

**Client-Side (Manual Testing):**
1. Zip your resource pack folder
2. Place in `.minecraft/resourcepacks/`
3. Enable in Minecraft: Options → Resource Packs
4. Join server

### Step 2: Spawn Test Cart

**Give Cart with Model:**
```bash
/freecart give cart YourName --model simple_blue
```

**Place Cart:**
1. Right-click to place on ground
2. Cart should appear with model

### Step 3: Verify Model Display

**Checks:**
- ✅ Model appears correctly
- ✅ Textures load properly
- ✅ Model scales appropriately
- ✅ No Z-fighting or flickering

**Common Issues:**
- ❌ Black/purple cube → Texture path wrong
- ❌ No model/Displaying a Carved Pumpkin → CMD not matching
- ❌ Model offset → Display settings wrong
- ❌ Model too big/small → Scale adjustment needed

### Step 4: Test Functionality

**Riding:**
1. Right-click cart to ride
2. Player should mount correctly
3. Model stays attached to cart

**Movement:**
- WASD controls
- Model follows cart perfectly
- No jittering or lag

**Rotation:**
- Cart rotates smoothly
- Model pitch matches terrain
- Model yaw matches direction

### Step 5: Performance Check

**FPS Test:**
- Check FPS with F3 (vanilla) or mod
- Should have minimal impact (<5 FPS drop)
- Test with multiple carts nearby

**If Performance Issues:**
- Reduce cube count
- Simplify textures (lower resolution)
- Remove unnecessary detail elements

---

## Paint Color Variants {#paint-variants}

### Creating Color Variants

**Set Your Base Model as parent**
1. Check how the example resource pack that comes with the plugin uses
   hatchback_blue as parent model for all other hatchback models

```

**Plugin Config:**
```yaml
models:
  simple_blue:
    name: "Simple Blue"
    custom-model-data: 11189801
  simple_red:
    name: "Simple Red"
    custom-model-data: 11189804
```

**Paint Colors Config:**
```yaml
colors:
  blue:
    hex: "#1E90FF"
    display-name: "Blue"
    cost: 1000.0
    material: "BLUE_CONCRETE"
  red:
    hex: "#DC143C"
    display-name: "Red"
    cost: 1000.0
    material: "RED_CONCRETE"
```

---

## Troubleshooting {#troubleshooting}

### Model Not Appearing

**Black/Purple Cube:**
```
Cause: Texture path incorrect
Fix: Check "textures" section in JSON
     Verify PNG file location matches path
```

**No Model at All/Carved Pumpkin:**
```
Cause: Custom Model Data mismatch
Fix: Verify CMD in carved_pumpkin.json matches models.yml
     Use /freecart model list to check IDs
```

**Model Offset from Cart:**
```
Cause: Display settings incorrect
Fix: Adjust "translation" in "head" display
     Y value typically 13-15
```

### Texture Issues

**Texture Not Loading:**
1. Check PNG file exists in correct folder
2. Verify texture path in JSON: `"item/carts/cart_blue"`
3. Ensure texture size is power of 2 (16, 32, 64, 128)
4. Reload resource pack: F3+T

**UV Mapping Wrong:**
1. Reopen in Blockbench
2. Select problematic face
3. Manually adjust UV in UV editor
4. Re-export JSON

### Resource Pack Issues

**Pack Not Loading:**
1. Check pack_format matches MC version
2. Verify pack.mcmeta syntax
3. Check console for errors
4. Test with vanilla resource pack first

**Models Work Offline but Not on Server:**
1. Verify server resource pack URL is correct
2. Check SHA1 hash matches
3. Ensure direct download link (not page link)
4. Test with small file size first

---

## FAQ

**Q: Can I import models from other plugins?**
A: If they're Java Item models, yes. Convert if needed.

**Q: How many variants can I have?**
A: Unlimited, as long as you have unique CMD IDs.

**Q: Do models work without resource pack?**
A: No, players need the resource pack to see models.

**Q: Can I use OptiFine CIT?**
A: Yes, but Custom Model Data is more reliable.

**Q: What if my model is too big?**
A: Adjust "scale" in display settings, or rebuild smaller.

**Q: Can I sell my models?**
A: Yes, you own models you create.

---

## Support Resources

- **Blockbench Wiki**: [blockbench.net/wiki](https://www.blockbench.net/wiki/)
- **MC Model Formats**: [Minecraft Wiki](https://minecraft.wiki/w/Model)
- **FreeCarts Discord**: [Mavenverse](https://discord.com/invite/RkvtGfGEfe)
- **Model Showcase**: Share your creations in Discord!

---

*Last Updated: December 2025 | FreeCarts v1.2+*
