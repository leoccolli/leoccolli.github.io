# Leonardo Colli — Mechanical Engineering Portfolio

**Mechanical Engineering @ Cal Poly San Luis Obispo, Class of 2030**
Mechanisms and robotics · FRC 971 team captain 2025–26

📧 [leoc.colli@gmail.com](mailto:leoc.colli@gmail.com) · 🔗 [linkedin.com/in/leocolli](https://www.linkedin.com/in/leocolli) · 🌐 [leoccolli.github.io](https://leoccolli.github.io)

| 36.3 in-lb | ~2x | 24% | 70 in |
|:---:|:---:|:---:|:---:|
| measured actuator torque (80% of ideal) | indexer throughput (6–7 → 13–14 balls/s) | lighter Baja gearbox tab flanges | elevator travel |

**Tools:** SolidWorks · Fusion 360 · ANSYS Mechanical · 3D printing (Bambu P1S) · lathe / mill / waterjet · ODrive · STM32 (learning)

---

## 1. Cycloidal Actuator

![Rev 1 cycloidal actuator CAD](images/hero-cycloidal-render.jpg)

**Goal:** a 3D-printed 10:1 cycloidal actuator able to accelerate a 2 lb payload on a 6 in arm at 1440°/s².

- Designed in SolidWorks
- 11 bearing-based outer rollers to cut sliding friction between the cycloidal disks and housing
- Multi-piece eccentric shaft rides on the ODrive D5312s D-shaft; eccentric parts joined with press-fit dowel pins
- ODrive S1 + D5312s motor integrated into the design, using the S1's onboard encoder for position control

**Testing & results**
- Clamped the actuator to a table, ran it at set input torques (from input current), and measured force on a scale with a 6 in arm
- **Measured 36.3 in-lb of torque, 80% of ideal**

<p>
  <img src="images/rev1-torque-test.jpg" width="45%" alt="6 in test arm pressing against scale">
  <img src="images/rev1-odrive-s1.jpg" width="45%" alt="ODrive S1 and D5312s mounted on actuator">
</p>

*Left: 6 in test arm pressing against scale. Right: ODrive S1 and D5312s mounted on the actuator.*

![Rev 1 section view CAD](images/rev1-section-cad.jpg)

### Rev 2 — in progress

**Goal:** a smaller, lighter gearbox suited to a multi-joint robot arm.

- Housing diameter reduced from **5.4 in to 3.4 in**
- Swapped heavy bearing rollers for smaller steel dowel pins
  - Tradeoff: rolling → sliding friction between disks and housing
  - Worth it for packaging
- Added an aluminum heat-spreader plate so the motor can take more current
- Switched to metric bolts and bearings for cost savings
- Considering Delrin disks for lower sliding friction

**Pressure angle optimization**
- Pressure angle: the angle between the normal force and the velocity vector where the disk contacts the pins
- Lower pressure angle → higher efficiency
- Increased disk eccentricity and decreased outer-pin diameter to lower it
- **67.75°–72° → 58.5°–65.5°**

![Rev 2 housing CAD](images/rev2-housing-cad.jpg)

![Pressure angle, Rev 1 (top) vs Rev 2 (bottom)](images/pressure-angle-graphs.jpg)
*Pressure angle, Rev 1 (top) vs Rev 2 (bottom).*

---

## 2. Cal Poly Racing Baja SAE — Powertrain: Key Shear Testing

**Goal:** determine the ultimate shear stress of the steel keys used in the gearbox.

- Built an adaptor between a torque meter and the key
- Keyed shaft welded onto a plate, which is clamped to resist torque
- Modeled the adaptor in Fusion; manufactured on lathe, mill, and waterjet
- Measured peak torque when the key ultimately sheared

**Analysis**
- Derived a function relating key length to ultimate shear stress
- Design had assumed 30 ksi ultimate shear strength (low end for carbon steel)
- **Measured results ~3x higher**
- Future: find a supplier with a more accurate shear rating
- Design around the key failing first, for repairability

<p>
  <img src="images/key-shear-rig.jpg" width="45%" alt="Key shear test rig">
  <img src="images/sheared-keys.jpg" width="45%" alt="Sheared keys">
</p>

---

## 3. Cal Poly Racing Baja SAE — Powertrain: Tab Optimization

**Goal:** reduce weight of the tabs connecting the F90 gearbox to the chassis.

- Modeled mounting tabs and chassis welds in Fusion for FEA
- Static structural analysis in ANSYS Mechanical
  - Bolt pretensions to simulate the bolted connection
  - Moments from bevel gear contact at 2,400 in-lb max output torque
  - Tubes fixed
- Compared against last year's tab FEA setup to sanity-check results
- FEA showed the wide side flanges carry little stress → switched them to 0.040 in steel
- **Side flanges 24% lighter (0.2 lb → 0.152 lb)**

<p>
  <img src="images/tab-fea.jpg" width="45%" alt="Tab FEA results">
  <img src="images/tab-cad.jpg" width="45%" alt="Tab and chassis CAD">
</p>

---

## 4. FRC 971 Spartan Robotics 2026 — Indexer

**Goal:** maximize ball throughput from hopper to both shooters while minimizing jams and keeping storage capacity.
As subsystem lead, I led the design, assembly, and testing of the indexer, delegating tasks when needed.

![FRC 971 2026 robot](images/frc971-2026-robot.jpg)

**Rev 1 — "Double Spindexer"**
- Two counter-rotating columns of mecanum wheels bring balls down into the shooter ramps
- Mirrored left and right assemblies to simplify manufacturing and assembly
- Maxed out at ~6–7 balls/s
- Frequently jammed as balls bridged across walls and intake; added a top roller at the cost of hopper capacity

**Rev 2 — "Roller Floor"**
- Tight 2-week timeline
- Moved the counter-rotating columns closer together
- Replaced the floor with 1.25 in × 0.030 in wall 6061 rollers on stub axles to save weight
- Much more powered contact area → more control over the balls; grip tape for traction
- Floor held by 2 bolts so the electronics underneath are easy to reach
- **Doubled throughput to ~13–14 balls/s**
- Helped the team reach the **top 2% worldwide** by points per match

▶️ [Watch the indexer run](https://drive.google.com/file/d/1gB9_EkjKLUL0MGtQJRkNOZMe4kqYr0GB/view?usp=sharing)

<p>
  <img src="images/indexer-rev1.jpg" width="30%" alt="Indexer Rev 1">
  <img src="images/indexer-top-roller.jpg" width="30%" alt="Rev 1 top roller">
  <img src="images/indexer-rev2-roller-floor.jpg" width="30%" alt="Indexer Rev 2 roller floor">
</p>

*Left: Rev 1 double spindexer. Middle: added top roller. Right: Rev 2 roller floor.*

---

## 5. FRC 971 Spartan Robotics 2025 — Elevator

**Goal:** elevate the arm 70 in to score game pieces quickly while maximizing stiffness.
As subsystem lead, I led the design, assembly, and testing of the elevator, delegating tasks when needed.

**Rev 1**
- Two Kraken X60s on a 7.75:1 ratio
- Cascade rigging with #35 chain and rope (switched from #25 after the chain skipped on sprockets)
- Diagonal tie-rod side supports for stiffness at max extension
- Flanged 1/16 in 5052 aluminum gusset base for stiffness without added weight
- IGUS cable carrier to bring power to the moving carriage

**Rev 2**
- Rev 1 wasn't stiff enough at max extension, slowing scoring
- Reinforced the top brace with 3/16 in 6061 plate to keep the tubes from separating under the arm's moment
- Added back-side stiffeners and C-clamps to keep the elevator square
- Team reached **division finals at the World Championship**

<p>
  <img src="images/elevator-cad.jpg" width="30%" alt="Elevator CAD">
  <img src="images/elevator-tie-rod-support.jpg" width="30%" alt="Diagonal tie-rod support">
  <img src="images/elevator-full-extension.jpg" width="30%" alt="Initial assembly at full extension">
</p>

*Left: elevator CAD. Middle: diagonal tie-rod support. Right: initial assembly at full extension.*

---

📧 [leoc.colli@gmail.com](mailto:leoc.colli@gmail.com) · 🔗 [LinkedIn](https://www.linkedin.com/in/leocolli) · Cal Poly SLO '30
