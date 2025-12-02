# Permissions Reference

## Permission Nodes

### Basic Permissions
| Permission | Description | Default |
|------------|-------------|---------|
| `freecarts.use` | Basic cart usage | `true` |
| `freecarts.spawn` | Spawn freecarts | `op` |
| `freecarts.give` | Give cart items | `op` |
| `freecarts.delivery` | Order deliveries | `true` |

### Fuel System
| Permission | Description | Default |
|------------|-------------|---------|
| `freecarts.fuel` | Manage fuel stations | `op` |
| `freecarts.fuel.place` | Place fuel stations | `op` |
| `freecarts.fuel.remove` | Remove fuel stations | `op` |
| `freecarts.fuel.use` | Refuel at stations | `true` |
| `freecarts.fuel.infinite` | Free refueling | `op` |

### Garage System
| Permission | Description | Default |
|------------|-------------|---------|
| `freecarts.garage` | Access garage | `true` |
| `freecarts.garage.slots.1` | Unlock up to 1 slot | `true` |
| `freecarts.garage.slots.2` | Unlock up to 2 slots | `false` |
| `freecarts.garage.slots.5` | Unlock up to 5 slots | `false` |
| `freecarts.garage.slots.9` | Unlock up to 9 slots | `false` |
| `freecarts.garage.slots.18` | Unlock maximum slots | `op` |

### Admin Permissions
| Permission | Description | Default |
|------------|-------------|---------|
| `freecarts.admin` | All admin commands | `op` |
| `freecarts.admin.destroy` | Destroy any cart | `op` |
| `freecarts.admin.takeover` | Take ownership | `op` |
| `freecarts.admin.pick` | Pick up any cart | `op` |
| `freecarts.admin.refuel` | Admin refuel | `op` |
| `freecarts.bypass.cartlimit` | Bypass cart limit | `op` |

### Model Permissions
| Permission | Description | Default |
|------------|-------------|---------|
| `freecarts.model` | Use model commands | `op` |
| `freecarts.model.set` | Set cart models | `op` |
| `freecarts.model.remove` | Remove models | `op` |
| `freecarts.variant` | Purchase paint colors | `true` |

## Permission Examples

### LuckPerms Setup
```
# Give VIP players 5 garage slots
/lp group vip permission set freecarts.garage.slots.5 true

# Give premium unlimited carts
/lp group premium permission set freecarts.bypass.cartlimit true

# Allow moderators to manage fuel stations
/lp group mod permission set freecarts.fuel true
```

### Permission Groups Example
```yaml
# Example for PermissionsEx or similar
groups:
  default:
    permissions:
      - freecarts.use
      - freecarts.garage
      - freecarts.garage.slots.1
      - freecarts.fuel.use
      - freecarts.delivery
  
  vip:
    permissions:
      - freecarts.garage.slots.5
      - freecarts.fuel.infinite
  
  admin:
    permissions:
      - freecarts.*
```