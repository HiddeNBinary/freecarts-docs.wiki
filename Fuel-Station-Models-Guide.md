# Fuel Station Custom Models Guide

## Overview
FreeCarts supports custom 3D models using BlockDisplays. This guide covers creating, importing, and managing custom fuel station models.
I created default fuel station models using a web editor called BDEngine which i will use for the guide.

## Requirements
- **Minecraft Version**: 1.19.4+ (Block Display entities)
- **FreeCarts**: Latest version

---

## Table of Contents
1. [Creating Models with BDEngine](#creating-models)
2. [Model File Structure](#file-structure)
3. [Importing Models](#importing-models)
4. [Model Metadata](#metadata)
5. [Hitbox Configuration](#hitbox)
6. [Managing Models](#managing)
7. [Troubleshooting](#troubleshooting)

---

## Creating Models with BDEngine {#creating-models}

### Step 1: Go to BDEngine web editor : [link](https://bdengine.app/)

### Step 2: Create Your Model
1. Use BDEngine's editor to build your fuel station
2. Position blocks to form your desired shape
3. Test visibility and scale

**Tips:**
- Keep models under 50 blocks for performance
- Consider player interaction points (where they click)
- Models spawn at the base fuel station block location
- Use barrier blocks for the hitbox (configured separately)

### Step 3: Generate Summon Command
1. Once satisfied, generate the summon command
2. BDEngine will output a `/summon` command
3. Copy the ENTIRE command (it will be long)

**Example Output:**
```
/summon minecraft:block_display ~ ~ ~ {
  Tags:["fuel_station_model"],
  transformation:{
    left_rotation:[0f,0f,0f,1f],
    right_rotation:[0f,0f,0f,1f],
    translation:[0f,0f,0f],
    scale:[1f,1f,1f]
  },
  block_state:{Name:"minecraft:iron_block"},
  Passengers:[...]
}
```

### Step 4: Save the Command
1. Create a text file with your model name
2. Save as: `<model_name>.txt`
3. Place ONE model per file
4. For multi-entity models, you can have multiple `/summon` lines

---

## Model File Structure {#file-structure}

### Directory Layout
```
plugins/FreeCarts/models/fuelstation/
├── README.md
├── default/                          # Built-in models
│   ├── gas_pump(towards-x).txt
│   ├── gas_pump(towards-x).meta
│   ├── gas_pump(towards-z).txt
│   ├── gas_pump(towards-z).meta
│   ├── twin_pump(towards-x).txt
│   ├── twin_pump(towards-x).meta
│   ├── twin_pump(towards-z).txt
│   └── twin_pump(towards-z).meta
├── custom/                           # Your custom models
│   ├── mystation.txt
│   └── mystation.meta
└── active_model.txt                  # Currently active model
```

### Model File Format (.txt)
**Single Entity:**
```
/summon block_display ~ ~ ~ {Tags:["fuel_station_model"],transformation:{...},block_state:{...}}
```

**Multiple Entities:**
```
/summon block_display ~ ~ ~ {Tags:["fuel_station_model"],transformation:{...},block_state:{...}}
/summon block_display ~1 ~ ~ {Tags:["fuel_station_model"],transformation:{...},block_state:{...}}
/summon block_display ~ ~1 ~ {Tags:["fuel_station_model"],transformation:{...},block_state:{...}}
```

**Important:**
- You can place model files anywhere inside "fuelstation" folder or create your own sub folder inside it
- Each `/summon` command on a new line
- NO TRAILING SLASHES
- Commands can start with or without `/`
- FreeCarts automatically adds required tags

---

## Importing Models {#importing-models}

### Method 1: Import Command (Recommended)

**Step 1: Prepare Your File**
```bash
plugins/FreeCarts/models/fuelstation/custom/mystation.txt
```

**Step 2: Import**
```bash
/freecart fuelstation model import mystation
```
Or with subfolder:
```bash
/freecart fuelstation model import custom/mystation
```

**Result:**
- Model is validated and imported
- Copied to `active_model.txt`
- Ready to spawn on new fuel stations

### Method 2: Manual Import

1. Copy your `.txt` file to the fuelstation folder
2. Rename it to `active_model.txt`
3. Reload: `/freecart reload`

**Note:** Method 1 is safer as it validates the model first.

---

## Model Metadata (.meta files) {#metadata}

Metadata files configure model-specific settings like hitbox dimensions.

### Creating a .meta File

**File Name:** `<model_name>.meta` (name must match .txt file)

**Example: `mystation.meta`**
```yaml
# Model metadata for fuel station
name: "My Custom Station"
hitbox: 2,2,3
author: "YourName"
version: 1.0
description: "A custom fuel station with dual pumps"
```

### Metadata Fields

| Field | Type | Description | Required |
|-------|------|-------------|----------|
| `name` | String | Display name for the model | No |
| `hitbox` | String | Dimensions: `widthX,widthZ,height` | **Yes** |
| `author` | String | Creator name | No |
| `version` | Float | Model version | No |
| `description` | String | Model description | No |

### Hitbox Format
```
hitbox: X,Z,Y
```
- **X**: Width along X-axis (east-west)
- **Z**: Width along Z-axis (north-south)  
- **Y**: Height (vertical)

**Example:**
```yaml
hitbox: 3,2,2
```
Creates a hitbox:
- 3 blocks wide (X)
- 2 blocks deep (Z)
- 2 blocks tall (Y)

**Default:** If no `.meta` file exists, uses config default:
```yaml
freecarts:
  fuel:
    hitbox:
      width-x: 1
      width-z: 1
      height: 2
```

---

## Hitbox Configuration {#hitbox}

### Understanding Hitboxes

Fuel stations use **invisible barrier blocks** as hitboxes for player interaction.

**Visual Representation:**
```
[B] = Barrier block (invisible hitbox)
[M] = Model display entities
[F] = Base fuel station block

Side View (2x2x2):
  [B][B]
  [B][B]
  [F][M]

Top View (3x2):
  [B][B][B]
  [B][F][B]
```

### Setting Hitbox Size

**Method 1: Via Metadata (Per-Model)**
```yaml
# mystation.meta
hitbox: 3,2,2
```

**Method 2: Via Give Command**
```bash
/freecart fuelstation give 3,2,2
```

**Method 3: Via Config (Default)**
```yaml
freecarts:
  fuel:
    hitbox:
      width-x: 2
      width-z: 1
      height: 2
```

### Hitbox Best Practices

✅ **DO:**
- Match hitbox to model size
- Test interaction from all angles
- Use odd widths for centered stations (1, 3, 5)
- Keep hitboxes reasonable (max 5x5x5)

❌ **DON'T:**
- Make hitboxes too large (obstructs paths)
- Use heights over 3 blocks (hard to click top)
- Overlap with other blocks/models

### Testing Hitboxes

1. Place fuel station: `/freecart fuelstation give 2,2,2`
2. Place the item in the world
3. Walk around and test clicking from different angles
4. Adjust dimensions if needed
5. Update `.meta` file with final dimensions

---

## Managing Models {#managing}

### List Available Models
```bash
/freecart fuelstation model list
```

**Output:**
```
Available Models:
- default/gas_pump(towards-x)
- default/gas_pump(towards-z)
- default/twin_pump(towards-x)
- default/twin_pump(towards-z)
- custom/mystation
```

### Check Active Model
```bash
/freecart fuelstation model info
```

**Output:**
```
Active Model: custom/mystation
Hitbox: 3x2x2
```

### Switch Models

**Method 1: Re-import**
```bash
/freecart fuelstation model import gas_pump(towards-x)
```

**Method 2: Manual**
1. Copy desired model to `active_model.txt`
2. Run: `/freecart reload`

**Effect:**
- New fuel stations will use the new model
- Existing stations keep their current model
- Respawned stations (after explosion) use saved model

### Remove Models

**Remove Active Model:**
1. Delete `active_model.txt`
2. Reload: `/freecart reload`
3. New stations will use default barrier block only

**Remove Custom Model:**
1. Delete the `.txt` and `.meta` files
2. If it's active, remove as above

---

## Model Respawn System

Fuel stations can respawn after being destroyed (explosion, breaking).

### Configuration
```yaml
freecarts:
  fuel:
    respawn:
      enabled: true
      delay-seconds: 20        # Time before respawn
      notify-nearby: true      # Alert nearby players
      notify-radius: 20.0      # Notification range
```

### How It Works
1. Fuel station is destroyed (explosion)
2. Model is removed
3. Station data is stored (hitbox, model name)
4. After delay, station respawns at original location
5. Model is restored from saved data
6. Nearby players are notified

**Respawning:**
```
[20:15:32] The fuel station has respawned!
*Particle effects*
*Sound effect*
```

---

## Advanced Topics

### Directional Models

Create multiple variants for different orientations:
```
gas_pump(towards-x).txt   # Faces east/west
gas_pump(towards-z).txt   # Faces north/south
```

Players choose which to place based on their needs.

### Custom Textures

To add custom textures to your models:

1. Create resource pack with custom block textures
2. Use custom blocks in BDEngine
3. Reference in summon commands
4. Distribute resource pack to players

**Example Custom Block:**
```json
// resourcepack/assets/minecraft/models/block/custom_pump.json
{
  "parent": "block/cube_all",
  "textures": {
    "all": "block/custom_pump_texture"
  }
}
```

---

## Troubleshooting {#troubleshooting}

### Model Not Spawning

**Symptoms:**
- Only barrier block appears
- No visual model

**Solutions:**
1. Check Minecraft version (1.19.4+)
2. Verify `active_model.txt` exists
3. Check console for errors
4. Validate summon command syntax
5. Test with default models first

**Debug Commands:**
```bash
/freecart fuelstation model info
/freecart reload
```

### Model Spawns but Incorrectly

**Symptoms:**
- Model offset from station
- Wrong orientation
- Floating/underground

**Solutions:**
1. Check BDEngine coordinate offsets
2. Adjust transformation in summon command
3. Use relative coordinates (`~ ~ ~`)
4. Test hitbox alignment

### Model Disappears After Reload

**Symptoms:**
- Models gone after server restart
- Only hitbox remains

**Solutions:**
1. Models require `active_model.txt` OR model name in data
2. Check `fuel-stations.yml` for model names
3. Verify `.txt` files haven't been deleted
4. Respawn stations may need model files

**Check Data File:**
```yaml
# plugins/FreeCarts/fuel-stations.yml
fuel-stations:
  - "world,100,64,200;2,2,2;mystation"  # Has model name saved
```

### Hitbox Not Working

**Symptoms:**
- Can't click fuel station
- Click goes through model

**Solutions:**
1. Check hitbox dimensions in `.meta`
2. Verify barrier blocks placed
3. Test with `/freecart fuelstation give 3,3,3`
4. Ensure no overlapping blocks

### Import Fails

**Symptoms:**
```
Model import failed!
```

**Common Causes:**
1. **Invalid syntax** - Check `/summon` command format
2. **File not found** - Verify file path and name
3. **Missing entities** - Ensure command is complete
4. **Bad NBT data** - Validate NBT structure

**Validation Checklist:**
- [ ] File exists in correct folder
- [ ] File name matches import command
- [ ] Commands start with `summon` or `/summon`
- [ ] NBT brackets properly closed `{...}`
- [ ] No extra characters or line breaks in command

---

## Example: Complete Model Setup

### Step-by-Step: "Modern Station"

**1. Create with BDEngine**

**2. Save Command**
`plugins/FreeCarts/models/fuelstation/custom/modern_station.txt`:
```
/summon block_display ~ ~ ~ {Tags:["fuel_station_model","fuel_station_root"],transformation:{left_rotation:[0f,0f,0f,1f],right_rotation:[0f,0f,0f,1f],translation:[-0.5f,0f,-0.5f],scale:[1f,2f,1f]},block_state:{Name:"minecraft:iron_block"}}
/summon block_display ~ ~1 ~ {Tags:["fuel_station_model"],transformation:{left_rotation:[0f,0f,0f,1f],right_rotation:[0f,0f,0f,1f],translation:[0f,0f,0f],scale:[0.5f,0.5f,0.5f]},block_state:{Name:"minecraft:glass"}}
```

**3. Create Metadata**
`plugins/FreeCarts/models/fuelstation/custom/modern_station.meta`:
```yaml
name: "Modern Fuel Station"
hitbox: 2,2,3
author: "BuilderPro"
version: 1.0
description: "Sleek modern design with glass canopy"
```

**4. Import**
```bash
/freecart fuelstation model import custom/modern_station
```

**5. Test**
```bash
/freecart fuelstation give 2,2,3
# Place in world and test
```

**6. Verify**
```bash
/freecart fuelstation model info
# Should show: "Active Model: custom/modern_station"
```

---

## Best Practices

### Performance
✅ Keep models under 50 block displays
✅ Use simple shapes over complex
✅ Test on lower-end hardware
❌ Avoid excessive nesting (Passengers)
❌ Don't use animated/rotating entities

### Aesthetics  
✅ Match Minecraft's style
✅ Use appropriate blocks for theme
✅ Consider player perspective (eye level)
❌ Avoid ultra-realistic textures
❌ Don't obstruct gameplay

### User Experience
✅ Clear hitbox boundaries
✅ Visible from common angles
✅ Intuitive interaction point
❌ Models blocking paths
❌ Confusing placement

### Organization
✅ Use descriptive file names
✅ Create `.meta` for every model
✅ Document custom models
✅ Version your models
❌ Overwrite default models
❌ Mix model types in one file

---

## Support Resources
- **FreeCarts Discord**: [Mavenverse](https://discord.com/invite/RkvtGfGEfe)

---

## FAQ

**Q: Can I use models from other plugins?**  
A: Only if they output standard `/summon` commands. Convert if needed.

**Q: Do models work on older versions?**  
A: No, block displays require 1.19.4+. I did not provide fuel stations to the versions below it.

**Q: Can players see models without resource pack?**  
A: Yes! Block displays work with vanilla blocks and Custom head textures.

**Q: How many models can I have?**  
A: Unlimited. Only one active at a time, but you can import/switch freely.

**Q: Can I sell/share my models?**  
A: Yes! Just share the `.txt` and `.meta` files.

---

*Last Updated: November 2025 | FreeCarts v1.2+*