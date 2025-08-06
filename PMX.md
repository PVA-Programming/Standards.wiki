# PMX Machine Programming & QA Handoff Expectations

### Last Updated: August 7, 2024  
**Document Authors:** Cory McKinney, Ethan Scime, Ryan Winne  
**Distribution:** Programming & QA Teams

---

## Overview

This document outlines the current expectations for programming tasks to be completed before turning over a PMX machine to the QA department. These standards will evolve as we gain more experience with PMX systems. Any changes will be communicated accordingly.

---

## Programming Responsibilities (Pre-QA Handoff)

- **Process Setup**
  - Test path must be written using the test board **PCB-015 Rev C**.
  - (Note: Six of these boards are on order for shared use between departments.)

- **Test Path Requirements**
  - Must include **all features** programmed into the machine:
    - Fiducial checks
    - Laser Height Sensors (LHS)
    - Custom-programmed features

- **Turnover Email**
  - Must contain a description of all **custom features** not part of standard Product Development (PD) code.

- **Bug Reporting**
  - If a PMX bug is discovered:
    - Programming is responsible for fixing the issue (if possible).
    - A **bug report must be submitted to PD**.

- **Reference Image**
  - The default image for the test boards is attached for programming reference.

---

## Additional QA Notes (Added 8/7/2024)

- **Gauge & Low Level Monitoring**
  - All gauges and low-level sensors must have a card added to both the **Start Pressure Monitor** and **Low Level** lanes.

- **End Pressure Monitor Lane Awareness**
  - If a card exists in the **Start Pressure Monitor** lane, but **not** in the **End Pressure Monitor** lane, the system will continue to monitor the reading.
    - This is not inherently wrong, but it’s important for QA and programming teams to be aware of this behavior.

---

## Contacts for PMX-Related Questions

If you have any questions or need clarification, please reach out to:

- Ryan Winne  
- Ethan Scime  
- John Allen  
- Cory McKinney
