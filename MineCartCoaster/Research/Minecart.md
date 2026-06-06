# Minecart Mechanics and Programming Research

This document details the physical behavior, environmental interactions, and programmatic control of Minecarts in Minecraft (Java Edition).

---

## 1. Core Physics & Environment

Minecarts are entities that follow rails but are subject to Minecraft's discrete-time physics engine (20 ticks per second).

### A. Movement & Velocity
- **Terminal Velocity:** In vanilla (pre-1.21), the maximum speed is **8 m/s** (0.4 blocks per tick).
- **Momentum:** Occupied minecarts (players/mobs) retain momentum significantly better than empty ones.
- **Friction/Drag:** Carts lose approximately **0.5%** of their velocity per rail block. On non-rail blocks, they slow down drastically.
- **Powered Rails:** Provide an acceleration boost. A single powered rail can propel an occupied cart for ~80 blocks on level ground.

### B. New Experimental Physics (v1.21.2+)
Mojang introduced an overhauled physics system for minecarts:
- **`minecartMaxSpeed` Gamerule:** Allows increasing the speed cap far beyond 8 m/s (up to 1000 blocks/sec).
- **Airborne Behavior:** Carts now maintain velocity when flying off a rail, allowing for "jumps" across gaps.
- **Cornering:** At extremely high speeds, carts can derail if they hit a 90-degree turn without proper banking or speed reduction.

---

## 2. Programmatic Control (Paper/Spigot API)

To control minecarts via a plugin, you use the `org.bukkit.entity.Minecart` interface.

### A. Essential Methods
```java
Minecart cart = (Minecart) world.spawnEntity(location, EntityType.MINECART);

// Increase the speed limit (Vanilla default is 0.4)
cart.setMaxSpeed(1.2); 

// Control deceleration
cart.setSlowWhenEmpty(false);

// Apply custom momentum
Vector velocity = new Vector(1.0, 0, 0); // Move +X direction
cart.setVelocity(velocity);
```

### B. Event Handling
You can hook into minecart behavior using events:
- **`VehicleMoveEvent`:** Triggered every time the cart moves. Useful for "magnetic" rails or custom speed logic.
- **`VehicleEntityCollisionEvent`:** Can be cancelled to allow carts to pass through players or other carts without losing momentum.
- **`VehicleEnterEvent` / `VehicleExitEvent`:** To track when players mount/dismount.

---

## 3. Advanced Programming Patterns

### The "Constant Speed" Loop
To create a "High-Speed Rail" system that ignores vanilla friction:
1. Listen to `VehicleMoveEvent`.
2. Check if the vehicle is a `Minecart`.
3. Normalize its current velocity vector.
4. Multiply it by your `desired_speed`.
5. Re-apply with `setVelocity()`.

### Rail-Less Movement
By setting the velocity manually every tick, a minecart can be forced to move across flat ground or even fly, though it will naturally try to "snap" to any rail it passes over.

---

## 4. Interaction Types

| Interaction | Result |
| :--- | :--- |
| **Player Right-Click** | Mounts the minecart. |
| **Redstone (Activator Rail)** | Triggers specific cart types (e.g., ejects player, ignites TNT). |
| **Redstone (Powered Rail)** | Accelerates or brakes the cart. |
| **Entity Collision** | Transfers momentum (bouncing) unless cancelled via API. |
| **Hopper (Block)** | Can pull from/push to Chest/Hopper minecarts above/below it. |

---

## 5. Resources for Further Development
- **[Minecraft Wiki - Minecart Physics](https://minecraft.wiki/w/Minecart#Physics)**
- **[PaperMC Javadocs - Minecart](https://jd.papermc.io/paper/1.21/org/bukkit/entity/Minecart.html)**
- **[Mojang Experimental Snapshot 24w33a](https://www.minecraft.net/en-us/article/minecraft-snapshot-24w33a)** (Physics Overhaul Details)
