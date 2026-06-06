# Roller Coaster Track Components & Voxel Mapping

This document outlines the standard and complex track pieces used in coaster design and how they can be mapped to a voxel environment (like Minecraft).

---

## 1. Standard Track Elements

| Component | Description | Voxel Mapping Strategy |
| :--- | :--- | :--- |
| **Block Brakes** | Sections used to divide the track into blocks to prevent collisions. | Flat track with "Brake" metadata or specialized block texture. |
| **Sharp Turns** | High-lateral G turns with a small radius. | 2x2 or 3x3 L-shaped footprint. |
| **Level to Steep** | A transition piece from 0° to ~60°. | A sequence of 2-3 blocks rising rapidly. |
| **S-Bend** | Two opposing turns in quick succession. | A "Z" shaped horizontal layout. |
| **Gradients** | Sustained inclines or declines. | Diagonal stair-stepping of track blocks. |
| **Sloped Turns** | A turn that occurs while simultaneously changing elevation. | Helical block placement (Up 1, Side 1). |
| **Spirals** | Continuous circular elevation change. | A vertical cylinder of track blocks. |
| **Looping** | A vertical 360-degree inversion. | A large vertical ring (Requires custom entity or multi-block structures). |
| **Corkscrew** | A forward-moving spiral inversion. | A "stretched" spring shape across several voxels. |

---

## 2. Gradient & Turn Library

### Basic Gradients
- **Straight:** Flat track on a single Y-level.
- **Slight Slope:** 1 block rise over 2 blocks horizontal (1:2).
- **Steep Slope:** 1 block rise over 1 block horizontal (1:1).
- **Vertical:** Straight up (90 degrees).

### Basic Turns
- **45 Degree:** Diagonal transition.
- **90 Degree Wide:** Large radius turn (e.g., 5x5 area).
- **90 Degree Sharp:** Tight radius turn (e.g., 2x2 area).

### Complex Pieces
- **Diagonal Track:** Tracks placed at 45 degrees to the voxel grid (requires custom hitbox/model).
- **Top Hat:** Vertical up -> 180 degree crest -> Vertical down.
- **Vertical Twist:** A vertical track that rotates the train 90-180 degrees while climbing.

---

## 3. Coaster-Specific Restrictions

Different coaster types have different mechanical limits on which "voxels" they can navigate.

### Category A: Limited Incline
*Cannot use steep slopes or vertical inclines.*
- **Junior Coaster:** Designed for low intensity; restricted to slight slopes.
- **Steeplechase:** Single-rail horse-themed; limited to gentle terrain.
- **Swan Boats:** Aquatic only; restricted to 0° (flat) gradient.

### Category B: No Vertical Inclines
*Can use steep slopes (1:1), but not 90-degree vertical track.*
- **Mine Train:** Focuses on lateral turns and rapid transitions.
- **Wooden Coaster:** Structural limits prevent 90-degree verticality.
- **Wild Mouse:** Characterized by flat, sharp "hairpin" turns.
- **Water Coaster:** Hybrid track; requires specific splash-down segments.

### Category C: Special Vertical Handling
*Can achieve verticality, but often requires specialized "Inverted" or "Launch" lift hill logic rather than standard chain lifts.*
- **Inverted Coaster:** Train sits below the track; requires wider voxel clearance for the "swing" of the cars.
- **Flying Coaster:** Riders lie prone; requires specialized "lay-to-fly" transition pieces.

---

## 4. Voxel Implementation Strategy

In a voxel engine, these pieces are best represented using **Multi-Block Metadata** or **Entity-Based Tracks**:

1. **Hitbox Mapping:** For complex pieces (Loops/Corkscrews), the collision should be a series of invisible entities or custom bounding boxes that follow the spline, rather than full voxel cubes.
2. **Pathing:** The train should follow a **Bezier Spline** calculated between the centers of the track voxels to ensure smooth motion across the "stair-step" grid.
3. **Directional Vectors:** Each track voxel should store a `Next` and `Previous` vector to tell the Minecart which way to orient its pitch, roll, and yaw.
