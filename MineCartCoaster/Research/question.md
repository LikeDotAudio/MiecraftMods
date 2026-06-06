# Roller Coaster Plugin: G-Force & Player Animation Research

This document explores the technical feasibility and implementation strategy for a Minecraft roller coaster plugin that tracks G-forces and triggers custom player animations (mouth opening, eyes widening, and arm flailing).

---

## 1. G-Force Calculation Logic

G-force is a measure of acceleration relative to Earth's gravity ($g \approx 9.81 \, \text{m/s}^2$). In a minecart, there are three primary forces to track:

### A. Vertical G-Force ($G_z$)
This is the "weight" felt when going over hills or through valleys.
- **Formula:** $G_z = \frac{v^2}{r \cdot g} + \cos(\theta)$
- $v$ = velocity, $r$ = radius of vertical curve, $\theta$ = angle of the track.
- **Result:** $>1G$ feels heavy (valley), $<1G$ feels light/airtime (hill).

### B. Lateral G-Force ($G_y$)
The "side-push" felt during turns.
- **Formula:** $G_y = \frac{v^2}{r \cdot g}$
- $r$ = radius of the horizontal turn.
- **Result:** This is what makes the player "flail" side to side.

### C. Implementation in Paper API
To calculate this, you must track the minecart's velocity and the change in its direction vector every tick ($1/20$ second).
```java
Vector currentVel = cart.getVelocity();
Vector lastVel = ...; // Stored from last tick
Vector acceleration = currentVel.subtract(lastVel).multiply(20); // m/s^2
double gForce = acceleration.length() / 9.81;
```

---

## 2. Detecting the Key Press

Minecraft does not send raw keyboard events to the server. You must use "surrogate" triggers:

1.  **Modern Method (1.21.3+):** Use `PlayerInputEvent`. This detects **WASD, Shift, Ctrl, and Space** natively.
2.  **Legacy Method:** 
    - **Shift:** `PlayerToggleSneakEvent`.
    - **F (Swap Hand):** `PlayerSwapHandItemsEvent`.
    - **Q (Drop Item):** `PlayerDropItemEvent`.
3.  **The UI Method:** If a player is in the cart, pressing a key (like Shift) can toggle a "G-Force HUD" using Action Bar messages or Titles.

---

## 3. Controlling Player Animations via API

This is the most complex part. The standard Minecraft player model is rigid and does not have a "mouth" or "widening eyes" by default.

### A. Java Edition (Server-Side)
There is no native `player.openMouth()` method. You must use these advanced techniques:

- **1. Display Entities (1.19.4+):**
    - The server can spawn an **Item Display** entity that looks like the player's head.
    - Unlike players, Display Entities can be **scaled, rotated, and transformed** smoothly via the API.
    - To "open the mouth," you would use a custom resource pack where the "head" item has a separate jaw part that moves via transformation matrices.
- **2. ProtocolLib (Packets):**
    - You can send `PacketPlayOutAnimation` to force the "Swing Arm" animation.
    - For "flailing," you would send these packets rapidly or use **NMS** to manipulate the player's limb rotations ($0.0$ to $2\pi$).
- **3. Resource Packs (CEM):**
    - Using **Custom Entity Models**, you can define animations that trigger based on "entity metadata."
    - For example, if the player is set on fire or has a specific "score," the resource pack can trigger an animation of the eyes widening.

### B. Bedrock Edition (Geyser/Floodgate API)
Bedrock is much better for this because it has a native **Emote System**.
- **Geyser API:** `playerEntity.showEmote(UUID emoteId)`.
- You can trigger a "Scream" or "Flail" emote directly if that emote exists in the player's library or the server's resource pack.

---

## 4. Proposed Animation Flow

1.  **Threshold Check:** If $G_y > 1.5$ (Hard Turn) or $G_z < 0.5$ (Airtime).
2.  **Mouth/Eyes:** 
    - **Java:** Send a packet to the player to change their "Skin Layer" or swap their head for a Display Entity with a "Screaming" texture.
    - **Bedrock:** Execute the `showEmote` packet for a "Surprise" animation.
3.  **Arm Flailing:**
    - Loop a task that sends "Swing Left Arm" and "Swing Right Arm" packets every 2-3 ticks.
    - Use `player.setVelocity()` to slightly nudge the player side-to-side to match the lateral G-forces.

---

## 5. Summary of API Control

| Animation | API / Method | Difficulty |
| :--- | :--- | :--- |
| **G-Force Tracking** | `Vector` math in `VehicleMoveEvent` | Medium |
| **Arm Flailing** | `ProtocolLib` (Animation Packets) | Medium |
| **Open Mouth** | **Resource Pack + Item Display** (Java) or **Emotes** (Bedrock) | High |
| **Wide Eyes** | **Custom Skin/Texture Swap** | High |
