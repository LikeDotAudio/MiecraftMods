# Minecart "Egg Speed" Mechanic Research

This document explains how to implement a specialized mechanic where a player carrying an **Egg** in their inventory receives a speed boost while riding a minecart.

---

## 1. Logic Overview

The plugin must monitor players riding minecarts and check their inventories for the presence of `Material.EGG`. If found, the plugin will override the default vanilla speed limits.

### A. Detection Flow
1. **Event Trigger:** Listen to `VehicleMoveEvent`.
2. **Entity Check:** Verify the vehicle is a `Minecart`.
3. **Passenger Check:** Get the passenger (if any) and verify it is a `Player`.
4. **Inventory Search:** Scan the player's inventory for `Material.EGG`.
5. **Speed Application:** Increase the `maxSpeed` and apply a velocity multiplier.

---

## 2. API Implementation (Java)

### A. Checking for the Egg
You can check if a player has any eggs anywhere in their inventory:

```java
Player player = (Player) minecart.getPassenger();
if (player.getInventory().contains(Material.EGG)) {
    // Apply speed boost
}
```

### B. Modifying Minecart Speed
By default, minecarts are capped at **0.4 units (8 m/s)**. To go faster, you must first raise the cap.

```java
@EventHandler
public void onMinecartMove(VehicleMoveEvent event) {
    if (event.getVehicle() instanceof Minecart cart) {
        if (cart.getPassengers().isEmpty()) return;
        
        Entity passenger = cart.getPassengers().get(0);
        if (passenger instanceof Player player) {
            
            // Check if player has an egg
            if (player.getInventory().contains(Material.EGG)) {
                
                // 1. Raise the max speed limit (e.g., to 1.6 from default 0.4)
                cart.setMaxSpeed(1.6);
                
                // 2. Apply a velocity multiplier to current movement
                Vector velocity = cart.getVelocity();
                cart.setVelocity(velocity.multiply(1.2)); 
            } else {
                // Reset to default if no egg is present
                cart.setMaxSpeed(0.4);
            }
        }
    }
}
```

---

## 3. Advanced Considerations

### A. Scaling Speed with Egg Count
You can make the cart go faster based on how many eggs the player has:

```java
int eggCount = 0;
for (ItemStack item : player.getInventory().all(Material.EGG).values()) {
    eggCount += item.getAmount();
}

// Example: Every 16 eggs adds 0.1 to max speed
double speedBoost = (eggCount / 16.0) * 0.1;
cart.setMaxSpeed(0.4 + speedBoost);
```

### B. Visual Effects
To signal the "Egg Boost" is active, you can play particles at the minecart's location:

```java
player.getWorld().spawnParticle(Particle.CLOUD, cart.getLocation(), 5, 0.1, 0.1, 0.1, 0.02);
```

---

## 4. Summary Table

| Requirement | API Method |
| :--- | :--- |
| **Inventory Check** | `player.getInventory().contains(Material.EGG)` |
| **Speed Limit** | `cart.setMaxSpeed(double)` |
| **Force Acceleration** | `cart.setVelocity(Vector)` |
| **Event to Hook** | `VehicleMoveEvent` |
