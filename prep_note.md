# Factorio prep note

**Submitter:** Mohd Sufyan  
**Date:** October 23

---

## 1. Summary / state
- Save file included: `GettingCloser.zip` (located at root of `prep_submission/`).  
- Blueprints provided in `blueprints.txt` (Smelting Block, Green Circuit Assembly, Belt Balancer / Reverser, Solar Panel Column, etc).  
- Screenshots included: production graph, miner UI, furnace UI, assembler UI, splitter UI, minimap.  
- Recording included: `recording.mp4`. 3 minute capture of the base followed by about 1.5 minute of concluding the tutorial. Here's the [link to YouTube upload.](https://youtu.be/QsdjgKXsC5I)

**Note on UI metadata (version / seed):**  
- While preparing screenshots I discovered the tutorial objectives overlay obscures the pause overlay. As a result the pause overlay screenshot did not display the game version in the top-left as requested. I obtained the game version from the **main menu / title screen** and included it in `screenshots/version_info.png` and below.
- The Load Game screen in this demo did not present an exportable seed string in the UI on my run. I have included `GettingCloser.zip`, the main save file, as it contains the save metadata.

---

## 2. Game / metadata
- **Factorio version:** 2.0.69
- **Playtime (approx):** 4h on main save
- **Mods:** None (demo version)

---

## 3. Measured values / answers

### Items/min on one yellow belt
- **Measured value (10-min average, production graph):** `800` iron ore / min (see `screenshots/prod_graph_green_circuits.png` for tooltip and 10-min window). 

### Iron plates / min required for 120 green circuits / min
- **Calculation & result:**  
  - Recipe for **electronic (green) circuit**: *1 × iron plate + 3 × copper cable* per green circuit.  
  - **Copper cable**: 1 copper plate → 2 copper cables → so 3 cables require 1.5 copper plates.  
  - Therefore per green circuit: **1 iron plate** and **1.5 copper plates**.  
  - For **120 green circuits / min** → **iron plates required = 120 iron plates / min**.  
  - (Copper plates required = 120 × 1.5 = 180 copper plates / min).  
- **Note:** My current setup produces 50 green circuits/min (see production graph recording); I used the above calculation to determine theoretical input.


### Oil Processing etc
- Not included in the demo.

---

## 4. One bottleneck / Simplification

In an older design of the logistic science pack production, I was using a complicated net of conveyors and inserters and chests, because I put the input and output on a shared conveyor due to lack of space. Ended up redoing the whole thing which massively increased research speeds and also recycled unused iron plated and gear wheels.

---

## 5. Blueprints
- Blueprints are included in `blueprints.txt`. Each blueprint corresponds to one of:
  - Solar Panel Column
  - Smelting Block
  - Green Circuit Assembly
  - Belt Balancer / Reverser
  - Science Pack Production

--- 
## 6. Additional notes / limitations
- The tutorial overlay can hide the pause overlay (clock/version) and some load-screen metadata. I have documented this explicitly above and included the save archive to allow verifiers to check seed/version inside the save if required.

---

### End.
