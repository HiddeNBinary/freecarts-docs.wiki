# Commands Reference

## Main Command
All commands start with `/freecart`

## Player Commands

### Basic Usage
| Command | Description | Permission |
|---------|-------------|------------|
| `/freecart give` | Get a freecart item | `freecarts.give` |
| `/freecart spawn` | Spawn a cart at your location | `freecarts.spawn` |
| `/freecart pick` | Pick up the cart you're looking at | `freecarts.use` |
| `/freecart gui` | Open cart management menu | `freecarts.use` |
| `/freecart garage` | Open your garage | `freecarts.garage` |

### Customization
| Command | Description | Permission |
|---------|-------------|------------|
| `/freecart customize color` | Get color picker tool | `freecarts.use` |
| `/freecart customize name set <name>` | Name your cart | `freecarts.use` |
| `/freecart customize lore` | Customize cart lore | `freecarts.use` |
| `/freecart customize paint` | Change cart paint color | `freecarts.use` |
| `/freecart variant` | Purchase paint colors | `freecarts.variant` |

### Access Control
| Command | Description | Permission |
|---------|-------------|------------|
| `/freecart access add <player>` | Give player access to cart | `freecarts.use` |
| `/freecart access remove <player>` | Remove player access | `freecarts.use` |
| `/freecart access list` | List authorized players | `freecarts.use` |
| `/freecart access transfer <player>` | Transfer ownership | `freecarts.use` |

### Fuel & Delivery
| Command | Description | Permission |
|---------|-------------|------------|
| `/freecart delivery fuelcan <amount>` | Order fuel can delivery | `freecarts.delivery` |
| `/freecart delivery repairkit <amount>` | Order repair kit delivery | `freecarts.delivery` |

## Admin Commands

### Management
| Command | Description | Permission |
|---------|-------------|------------|
| `/freecart reload` | Reload configuration | `freecarts.admin` |
| `/freecart admin cleanup` | Clean orphaned data | `freecarts.admin` |
| `/freecart admin info` | View cart ownership info | `freecarts.admin` |
| `/freecart admin takeover [player]` | Take ownership of cart | `freecarts.admin.takeover` |
| `/freecart admin refuel` | Fully refuel a cart | `freecarts.admin` |
| `/freecart admin repair` | Fully repair a cart | `freecarts.admin` |
| `/freecart admin locate <name>` | Locate cart by name | `freecarts.admin.network` |

### Fuel Stations
| Command | Description | Permission |
|---------|-------------|------------|
| `/freecart fuelstation give [x,z,height]` | Get fuel station item | `freecarts.fuel` |
| `/freecart fuelstation model import <name>` | Import block display model | `freecarts.admin` |
| `/freecart fuelstation model list` | List available models | `freecarts.admin` |
| `/freecart fuelstation model info` | Show active model | `freecarts.admin` |

### Cart Models
| Command | Description | Permission |
|---------|-------------|------------|
| `/freecart model list` | List available cart models | `freecarts.model` |
| `/freecart model set <model_id>` | Apply model to cart | `freecarts.model.set` |
| `/freecart model remove` | Remove cart model | `freecarts.model.remove` |

### Database Management
| Command | Description | Permission |
|---------|-------------|------------|
| `/freecart import` | Import garage data from YAML to SQL | `freecarts.admin` |
| `/freecart export` | Export garage data from SQL to YAML | `freecarts.admin` |

## Command Examples

### Give yourself a cart
```
/freecart give
/freecart give cart --block DIAMOND_BLOCK
/freecart give cart --model simple_red
```

### Manage cart access
```
/freecart access add Steve
/freecart access remove Alex
/freecart access transfer Notch
```

### Order supplies
```
/freecart delivery fuelcan 5
/freecart delivery repairkit 3
```