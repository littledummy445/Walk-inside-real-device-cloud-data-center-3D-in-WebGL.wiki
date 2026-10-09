# Architecture & Rendering Engine

This section documents the technical layout, render pipeline, and structural optimization mechanics that power the 3D data center environment.

## 🔄 Infinite Corridor Generation (Object Pooling)
To prevent web browser memory leaks and maintain a smooth frame rate during endless exploration, the engine utilizes a custom procedural loop:
* **Fixed Module Buffer:** The engine maintains a constant, small number of active server rack geometries and wall panels in memory.
* **Coordinate Re-indexing:** As the player position crosses predefined threshold boundaries along the movement axis, trailing rack components that fall outside the active camera frustum are instantly detached.
* **Far-Front Placement:** These recycled elements are projected directly ahead of the player's vector pathway, resetting their local coordinate matrices to seamlessly extend the hallway infinitely.

## 🌫️ Atmospheric Fog & Depth Culling
To emphasize the scale of a massive enterprise facility and smoothly mask the procedural recycling of hardware blocks, depth culling is tied to lighting effects:
* **Exponential Fog (`THREE.FogExp2`):** A deep, dark fog layer is layered into the scene graph, calculated using a soft exponential decay variable.
* **Natural Horizon Fade:** This causes the far ends of the data center aisles to dissolve naturally into pitch-black shadow, ensuring that newly spawning server modules fade into view cleanly instead of abruptly clipping onto the screen.

## 💡 Ambient & Indicator Lighting Pipelines
The lighting architecture is divided into separate pipelines to accurately capture the stark, industrial look of a real hardware test enclosure:
* **Reflective Material Shading:** The floor uses a highly specular, low-roughness material block. This allows the red and orange indicator lights to bounce realistic color reflections across the ground, mimicking a highly polished, dust-free anti-static facility floor.
* **Performance-Optimized Emissives:** Instead of attaching expensive, real-time casting dynamic point lights to every single individual status light, status grids utilize self-illuminating **emissive texture masks**. A single, localized low-intensity ambient light source is paired with target light clusters to keep rendering pipelines efficient for browser canvas views.
