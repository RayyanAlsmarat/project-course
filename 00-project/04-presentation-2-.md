---
project_outline: "[[00-project/01-project-outline]]"
---

<!-- 5xl -->
# Real-Time Procedural Terrain Generation and Level-of-Detail Management

Author: Rayyan Alsmarat  
Neptun: Y0J3P8  
Supervisor: Péter NOVÁK  
Project ID: 2026-NP-03

---

<!-- 2xl -->
[prmd.atom-forge.eu/docs](https://prmd.atom-forge.eu/docs)

---

<!-- 2xl -->
## Specification summary

Build a **real-time procedural terrain demonstrator** using Unity and C#.

- Generate terrain using heightmaps.
- Combine Perlin Noise with fBm to create natural-looking terrain.
- Divide terrain into manageable chunks.
- Load, update, and remove chunks as the viewer moves.
- Compare distance-based LOD and screen-space-error LOD.
- Measure visual quality and performance.

The project is a technical demonstrator, not a complete open-world game.

---

<!-- 2xl -->
## Main user journeys and requirements

### User Journey 1: Explore Terrain

1. Start the demonstrator.
2. Generate terrain and nearby chunks.
3. Select the LOD level for each chunk.
4. Move through the terrain.
5. Load new chunks and remove distant ones.
6. Observe terrain quality and performance.

### User Journey 2: Compare LOD Approaches

1. Select distance-based or screen-space-error LOD.
2. Run the same camera movement scenario.
3. Record performance and geometry measurements.
4. Repeat with the other approach.
5. Compare the results.

**Main requirements:** custom terrain generation, chunk management, both LOD approaches, smooth chunk transitions, and repeatable performance tests.

---

<!-- 2xl -->
## Initial technical proposal

**Development environment:**
- Game engine: Unity
- Programming language: C#
- Terrain representation: Heightmap converted into mesh geometry

**Procedural terrain generation:**
- Use Perlin Noise combined with fractional Brownian motion (fBm).
- Combine multiple noise octaves to create large and small terrain features.
- Convert the generated heightmap into terrain meshes.

**LOD approaches:**
- **Distance-based LOD:** detail is selected according to the camera's distance from each chunk.
- **Screen-Space-Error LOD:** detail is selected according to the projected visual error on the screen.

Both approaches will use the same terrain and chunk system to ensure a fair comparison. LOD selection and terrain generation will be implemented by the project, rather than relying on Unity's built-in systems.

---

<!-- 2xl -->
## Semester-2 implementation plan

1. **Research and design** – Review Perlin Noise, fBm, both LOD approaches, and chunk transitions.
2. **Terrain prototype** – Set up Unity and implement heightmap generation and mesh creation in C#.
3. **Chunk management** – Implement chunk loading, updating, and unloading.
4. **LOD implementation** – Develop distance-based and screen-space-error LOD.
5. **Testing and comparison** – Run repeatable tests and record performance results.
6. **Evaluation** – Compare results, discuss trade-offs, and document limitations.

**Measurements:** generation time, frame/CPU cost, memory use, geometry size, and chunk-loading latency.

---

<!-- 2xl -->
## Open risks and next steps

**Potential risks:**
- Different LOD levels may create cracks between neighbouring chunks.
- High-resolution heightmaps may increase memory and processing costs.
- Chunk generation may cause delays during movement.
- Screen-space-error calculations may be difficult to tune.

**Next steps:**
- Set up the Unity project.
- Create a basic Perlin Noise + fBm heightmap.
- Generate the first terrain mesh.
- Prototype terrain chunks and their loading system.
- Implement and test both LOD approaches.
- Run controlled experiments and compare the results.
