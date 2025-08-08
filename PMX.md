# PMX Document Overview
**Overview**

This document outlines the current expectations for programming tasks to be completed before turning over a PMX machine to the QA department. These standards will evolve as we gain more experience with PMX systems. Any changes will be communicated accordingly.

---

# Programming Responsibilities

## **System Setup**
### Sub Tools
1. Navigate to the **Configuration > Machine** tab, then select the **Robot** tab.
2. In the **Tools** section, select your tool.
3. In the **Sub Offsets** section, click the ➕ (plus) icon to add a new sub-offset.
4. Select an available **Output** for the new sub-offset.
5. Rename the new sub-offset to `Valve Rotary`.
6. Go to the **Coordinates** page.
7. Select your tool and rotate it to the correct sub-tool orientation.
8. Teach this position by aligning Tool to the ➕ on the **Calibration Plate**.

## **Test Process Requirements**
  - Must include **all features** programmed into the machine:
    - Fiducial checks
    - Laser Height Sensors (LHS)
    - Custom-programmed features
    - **Gauge & Low Level Monitoring**
      - All gauges and low-level sensors must have a card added to both the **Start Pressure Monitor** and **Low Level** lanes.
       - End Pressure Monitor Lane Awareness
         - If a card exists in the **Start Pressure Monitor** lane, but **not** in the **End Pressure Monitor** lane, the system will continue to monitor the 
         - This is not inherently wrong, but it’s important for QA and programming teams to be aware of this behavior.
reading.

   - Test path must be written using the test board **PCB-015 Rev C**.
     - (Note: Six of these boards are on order for shared use between departments.)
    - **Reference Image**
      - The default image for the test boards is attached for programming reference.

## **Turnover Email** 

  - When turning a PMX machine over to QA, include a note in the email with the following format:

   ```
   PMX Programming complete, ready for QA.  
   Custom Code that was added:  
   - List 'None' if no custom code was created.
   ```

  - Be sure to clearly describe any non-standard features or logic to help QA identify potential high-risk areas. 

# **Bug Reporting**
  - If a PMX bug is discovered:
    - Programming is responsible for fixing the issue (if possible).
    - A **bug report must be submitted to PD**.

# Contacts for PMX-Related Questions

If you have any questions or need clarification, please reach out to:

- Ryan Winne  
- Ethan Scime  
- John Allen  
- Cory McKinney
