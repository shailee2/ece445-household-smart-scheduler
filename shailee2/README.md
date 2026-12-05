# ECE 445 - Senior Design Lab Notebook

## Household Smart Scheduler

**Name:** Shailee Patel  
**NetID:** shailee2  
**Team:** 14  
**Team Members:** Amanda Schmitt and Maddy Sullivan  
**TA:** Tianda Huang  
**Semester:** Fall 2026  

---

## September 2, 2026 - Initial Project Proposal

### Work Completed

Our group decided to work on a Household Smart Scheduler. The goal of this project is to help people living in the same household manage their schedules and leave on time for their upcoming events.

We wanted to create a centralized display that would show each user's upcoming event, travel time, and how much time they have left before they need to leave.

Some of the features we discussed include:

- Supporting at least three users.
- Connecting to each user's calendar.
- Calculating travel times for different transportation methods.
- Displaying individual departure countdowns.
- Including a 2-5 minute buffer for getting ready.
- Using buttons and LEDs to indicate whether a user is home.
- Using weather and transportation information to determine
  when each user should leave.

### Proposal Feedback

Amanda submitted our initial proposal at 4:17 PM.

Later that evening, Professor Fliflet responded with two main concerns about our project:

- We need to use a microcontroller, such as an ESP32 or
  STM32, instead of a Raspberry Pi.
- Our project needs to incorporate more hardware since
  the initial proposal is too similar to a software application.

Based on this feedback, we need to make changes to our design and incorporate more physical components and sensors.

---

## September 3, 2026 - Proposal Revisions

### Work Completed

I worked on modifying our proposal to make the project more hardware focused. Instead of using a Raspberry Pi, I proposed using a microcontroller with Wi-Fi capabilities and designing our own PCB.

I also proposed replacing the home/away buttons with individual key hooks. Each hook would have a sensor that detects whether a user's keys are present.

If it is time for a user to leave and their keys are still on the hook, the system will trigger an alert. Removing the keys from the hook will clear the alert.

The hardware we are considering includes:

- Wi-Fi enabled microcontroller
- Custom PCB
- RGB LED display
- Mechanical switches or pressure sensors
- Individual status LEDs
- Piezo buzzer
- Voltage regulation circuitry

### Scheduling Logic

The system will calculate the departure time for each user based on their event time, travel time, and preparation buffer.

$$
t_{\mathrm{departure}} = t_{\mathrm{event}} - t_{\mathrm{travel}} - t_{\mathrm{buffer}}
$$

*Equation (1)*

The remaining time before departure can be calculated using:

$$
t_{\mathrm{remaining}} = t_{\mathrm{departure}} - t_{\mathrm{current}}
$$

*Equation (2)*

For example, if a user has an event at 2:00 PM, a travel time of 20 minutes, and a preparation buffer of 5 minutes, their departure time would be 1:35 PM.

### Proposal Updates

I submitted three revisions to our proposal today:

- 1:23 PM: Added a custom PCB, microcontroller, key hook
  sensors, LEDs, and audible alerts.
- 1:26 PM: Simplified the travel time calculations to reduce
  the software complexity of the project.
- 1:28 PM: Submitted another version of the proposal with
  more emphasis on the hardware components.

For now, we are considering using preset travel times instead of live travel estimates so that we can focus more on the hardware implementation.

### Initial Requirements

- Support at least three users.
- Display individual departure countdowns.
- Support multiple transportation methods.
- Detect key presence with at least 90% accuracy.
- Provide visual and audible departure alerts.

---

## September 10, 2026 - System Architecture and Requirements

### Display Design

We decided to use two 64x64 RGB LED matrices placed next to each other. This will give us more space to display multiple users and their upcoming events.

The total width of the display will be:

$$
W_{\mathrm{total}} = 2(64) = 128 \text{ pixels}
$$

*Equation (3)*

The total number of pixels will be:

$$
N_{\mathrm{pixels}} = 128 \times 64 = 8192
$$

*Equation (4)*

Each user will have their own section on the display. We want to display their name, upcoming event, departure countdowns, and any alerts.

### Travel Time Calculations

We want to incorporate live travel time estimates into our design so that users can determine when they need to leave based on different transportation methods.

The three transportation methods we plan to support are:

- Walking
- Driving
- Bus

Each transportation method will have its own departure countdown since the travel times will be different.

With a minimum of three users, the system will need to maintain at least nine individual countdowns.

$$
N_{\mathrm{countdowns}} = 3 \times 3 = 9
$$

*Equation (5)*

### High-Level Requirements

| Requirement | Target |
|---|---|
| Number of users | At least 3 |
| Display resolution | 128x64 pixels |
| Countdown refresh | Within 60 seconds |
| Departure time accuracy | Within 1 minute |
| Departure alert timing | Within 10 seconds |
| Key detection accuracy | At least 90% |
| Phone notification initiation | Within 30 seconds |

These are the initial design targets that we will use when developing our verification procedures.

The accuracy of the key detection subsystem can be calculated using:

$$
Accuracy = \frac{N_{\mathrm{correct}}}{N_{\mathrm{total}}} \times 100\%
$$

*Equation (6)*

---

## September 14, 2026 - PCB Assembly

### Work Completed

I recall receiving the PCB and starting soldering around September 14. The exact assembly date is uncertain; later KiCad backup dates do not establish when the original layout work was performed.

The PCB will serve as the main connection between the microcontroller and the other subsystems in our project.

While assembling the PCB, I need to account for:

- Component orientation and pin numbering.
- Alignment between components and their footprints.
- Solder bridges between adjacent pins.
- Power and ground connections.
- Connections between the PCB and external peripherals.

### PCB Verification Plan

Before connecting the RGB matrices, I want to verify that the PCB is receiving and distributing power correctly.

The planned testing procedure is:

1. Inspect the solder connections.
2. Use a multimeter to check for shorts between power
   and ground before applying power.
3. Check continuity between ground connections.
4. Connect the power supply to the PCB.
5. Measure the input voltage.
6. Measure the output of the voltage regulator.
7. Verify that the ESP32 is receiving 3.3V.
8. Attempt to upload a basic program to the ESP32.

Testing the PCB independently will make it easier to identify hardware issues before integrating the other subsystems.

---

## September 26, 2026 - PCB Layout and Component Placement

### KiCad Design Progress

The following saved PCB backups document layout states. Their timestamps are backup dates, not necessarily the dates when the original layout work was performed.

| Backup Time | Footprints | Routed Segments | Vias |
|---|---:|---:|---:|
| 11:26 AM | 57 | 0 | 0 |
| 11:36 AM | 57 | 0 | 0 |
| 11:47 AM | 57 | 0 | 0 |

At this stage, the board contains 57 footprints. Routing has not been completed in these PCB versions.

The next step is to connect the components according to the schematic while accounting for trace width, clearance, and power distribution.

### Routing Considerations

The power traces need to be able to handle the expected current without causing excessive voltage drops.

The resistance of a copper trace can be calculated using:

$$
R = \rho \frac{L}{wt}
$$

*Equation (7)*

Where:

- rho = resistivity of copper
- L = trace length
- w = trace width
- t = copper thickness

The voltage drop across the trace is:

$$
V_{\mathrm{drop}} = IR
$$

*Equation (8)*

Increasing the trace width reduces resistance and voltage drop. This is especially important for the power connections.

---

## September 28, 2026 - PCB Routing

### PCB Routing Progress

Five PCB backups were saved throughout the routing process. The first and last backups show the following progress:

| Parameter | First Backup | Last Backup |
|---|---:|---:|
| Footprints | 57 | 57 |
| Routed segments | 267 | 758 |
| Vias | 64 | 171 |

The routed segment count increased by 491 and the via count by 107.

The number of components remained the same throughout these revisions.

These counts show the progress of the PCB routing but do not necessarily indicate that every connection has been completed correctly.

### Verification Plan

Once routing is complete, we need to use the KiCad Design Rules Checker (DRC) to check for:

- Unconnected nets.
- Copper clearance violations.
- Shorted connections.
- Incorrect trace widths.
- Footprint and pad connection issues.

We also need to compare the final PCB layout against the schematic before submitting it for manufacturing.

---

## September 29, 2026 - PCB Refinement and Interface Research

### PCB Refinement

The PCB layout continued to be refined following the previous routing work.

Four PCB backups from this date contain the following routing statistics:

| Parameter | September 28 | September 29 |
|---|---:|---:|
| Footprints | 57 | 57 |
| Routed segments | 758 | 773 |
| Vias | 171 | 173 |

The latest backup added 15 routed segments and two vias.

The routing statistics show smaller changes compared to the previous PCB revisions.

### Google Calendar API Research

I researched the Google Calendar Events API to determine how we can retrieve upcoming events for each user.

The information we need from each calendar event includes:

- Event name
- Event start time
- Event location

The event start time and location will be used to calculate when the user needs to leave.

We also need to account for events that do not have a location or have missing information.

The ESP32 will need an internet connection to retrieve calendar information and update the displayed events.

### References

- [Google Calendar API - Events](https://developers.google.com/workspace/calendar/api/v3/reference/events)
- [ESP32 HUB75 MatrixPanel DMA Library](https://github.com/mrcodetastic/ESP32-HUB75-MatrixPanel-DMA)

---

## September 30, 2026 - Physical Design and Audio Subsystem

### Physical Design

We want the final product to be a wall-mounted board that household members can place near their front door.

The physical design will consist of:

- Two adjacent 64x64 RGB LED matrices.
- Six individual key hooks.
- Status LEDs associated with the key hooks.
- A speaker for departure alerts.
- A custom PCB to control the system.
- An enclosure to hold the electronics and wiring.

Each user will have their own section on the display and a corresponding key hook below the display.

Although our minimum requirement is to support three users, we want the physical design to accommodate up to six users.

![Physical Appearance Concept](visuals/figure01_physical_design.png)

*Figure 1: Physical appearance concept for the Household Smart Scheduler.*

### Display Layout

With six possible user sections, the available horizontal space for each user is approximately:

$$
W_{\mathrm{user}} = \frac{128}{6} \approx 21.33
$$

*Equation (9): Available display width per user in pixels*

We will allocate approximately 20 pixels to each user when all six user positions are active. The remaining pixels can be used for spacing and separating the individual sections.

Each section will contain the user's initial and countdowns for bus, car, and walking.

### Key Hook Mechanism

We are planning to use spring-loaded key hooks with mechanical switches to detect whether keys are present.

When keys are placed on a hook, their weight will cause the hook mechanism to move and change the state of the corresponding switch.

When the keys are removed, the spring will return the hook to its original position.

The MCP23017 I/O expander will allow the ESP32 to monitor multiple key switches without requiring a separate microcontroller GPIO pin for every input.

Some considerations for the mechanical design include:

- The hook should support different weights of keys.
- The spring should return the hook to its original
  position when the keys are removed.
- The switch should reliably distinguish between
  key-present and key-removed states.
- Repeated use should not damage the switch or hook.
- The hook should be easy for the user to access.

### Audio Subsystem

We decided to replace the original piezo buzzer with a speaker-based audio subsystem.

Instead of producing a single-frequency tone, the speaker will play a stored music clip when a user reaches their departure time.

The audio subsystem will require:

- Stored digital audio data.
- An I2S interface from the ESP32.
- A digital audio amplifier.
- A speaker.
- Firmware to control audio playback.

The ESP32 will send digital audio data to the amplifier through the I2S interface. The amplifier will then drive the speaker.

---

## October 2, 2026 - System Block Diagram and Design Document

### System Block Diagram

We organized our design into five main subsystems:

- Power Subsystem
- Central Control Subsystem
- Display Subsystem
- Hook Detection Subsystem
- Audio Alert Subsystem

The ESP32-S3 will act as the central controller and coordinate communication between the subsystems.

![System Block Diagram](visuals/figure02_block_diagram.png)

*Figure 2: Communication paths between the subsystems and external devices.*

### Subsystem Communication

Each subsystem requires a different method of communication with the central controller.

| Subsystem or Device | Interface |
|---|---|
| RGB LED matrices | HUB75 |
| Key detection | I2C |
| Audio amplifier | I2S |
| Google Calendar | Wi-Fi |
| Travel time API | Wi-Fi |
| Phone notifications | Wi-Fi |
| Firmware programming | USB |

One advantage of using these different interfaces is that we can separate the functionality of the subsystems while controlling everything through the ESP32.

### Power Subsystem

The power subsystem will provide a regulated 5V supply to the system.

The RGB matrices and audio amplifier will operate using the 5V rail. A voltage regulator will provide 3.3V to the ESP32 and low-voltage logic components.

All subsystems must share a common ground.

The electrical power consumed by a component can be calculated using:

$$
P = VI
$$

*Equation (10): Electrical power*

The total current drawn from the power supply will depend on the current requirements of each subsystem.

$$
I_{\mathrm{total}} = I_{\mathrm{display}} + I_{\mathrm{PCB}} + I_{\mathrm{audio}}
$$

*Equation (11): Estimated total supply current*

The RGB matrices are expected to consume the most power, especially when displaying bright colors across both panels.

### Subsystem Verification Planning

We need to develop individual verification procedures for each subsystem before integrating the entire system.

| Subsystem | Planned Verification |
|---|---|
| Power | Measure voltage rails using a multimeter |
| Central Control | Compare calculated departure times against reference values |
| Display | Verify countdowns, colors, and display updates |
| Hook Detection | Test repeated key placement and removal |
| Audio | Measure sound level and alert timing |
| Communication | Verify API responses and phone notifications |

Testing each subsystem independently should make it easier to determine the source of any issues that occur during system integration.

---

## October 6, 2026 - Component Selection and Subsystem Requirements

### Component Selection

My main hardware responsibilities include selecting PCB components, reviewing their footprints, and making sure the components are compatible with the ESP32 and the other subsystems.

The following components are being considered for our system:

| Component | Function |
|---|---|
| ESP32-S3-WROOM-1 | Central microcontroller |
| 64x64 HUB75 RGB matrices | Visual display |
| Logic level buffers | Interface between the ESP32 and matrices |
| 3.3V voltage regulator | Supply power to the ESP32 |
| MCP23017 | GPIO expansion |
| Mechanical microswitches | Key presence detection |
| MAX98357A | I2S audio amplifier |
| Speaker | Audible departure alerts |
| USB-C connector | Firmware programming |
| 5V external power supply | Main system power |

When selecting components, I need to consider:

- Operating voltage.
- Maximum current requirements.
- Communication interfaces.
- Package and footprint compatibility.
- Component availability.
- Soldering difficulty.
- Compatibility with the other subsystems.

### Voltage Regulator Considerations

A linear voltage regulator dissipates power when converting a higher input voltage to a lower output voltage.

The power dissipated by the regulator is:

$$
P_{\mathrm{loss}} = (V_{\mathrm{in}} - V_{\mathrm{out}})I_{\mathrm{out}}
$$

*Equation (12): Voltage regulator power dissipation*

For example, if the regulator supplies 300mA:

$$
P_{\mathrm{loss}} = (5 - 3.3)(0.3) = 0.51\ \mathrm{W}
$$

This example shows why the current rating and thermal characteristics of the regulator are important.

The ideal efficiency of a linear regulator, ignoring its quiescent current, is approximately:

$$
\eta = \frac{3.3}{5} \times 100\% = 66\%
$$

*Equation (13): Approximate linear regulator efficiency*

We need to make sure the selected regulator can handle the ESP32 current requirements, especially during Wi-Fi communication.

### Updated High-Level Requirements

We are developing more specific timing requirements for the system so that we can quantitatively verify its performance.

| Requirement | Target |
|---|---|
| Simultaneous users | At least 3 |
| Transportation modes per user | 3 |
| Countdown update interval | At most 60 seconds |
| Departure calculation error | At most 60 seconds |
| LEAVE_NOW transition error | At most 100ms |
| Key detection accuracy | At least 90% |
| Phone notification initiation | Within 1 second |
| Visual alert initiation | Within 100ms |
| Audio alert initiation | Within 100ms |
| Visual and audio synchronization | Within 100ms |
| Speaker volume at 1m | 65-85 dBA |

### Timing Tolerance Analysis

The controller will calculate and store departure timestamps locally.

This is important because Wi-Fi communication and external API requests may introduce delays that could affect when an alert is triggered.

The departure transition timing error can be calculated using:

$$
e_t = |t_{\mathrm{actual}} - t_{\mathrm{departure}}|
$$

*Equation (14): Departure transition timing error*

The difference between the visual and audio alert start times can be calculated using:

$$
e_{\mathrm{sync}} = |t_{\mathrm{visual}} - t_{\mathrm{audio}}|
$$

*Equation (15): Visual and audio synchronization error*

Both timing errors should be no greater than 100ms.

---

## October 8, 2026 - PCB Component Compatibility and BOM Review

### Logic Level Buffer Compatibility

The reviewed PCB layout specifies two 74AHCT244 logic level buffers, designated U4 and U5.

These buffers are responsible for interfacing the 3.3V ESP32 signals with the 5V RGB matrix signals.

The PCB footprint for these components is:

`SOIC-20W_7.5x12.8mm_P1.27mm`

One of the components I initially considered was the SN74HCT244QPWRG4Q1. However, this component uses a TSSOP-20 package, which does not match our PCB.

| Parameter | Required Footprint | Incorrect Component |
|---|---|---|
| Package | SOIC-20W | TSSOP-20 |
| Pin count | 20 | 20 |
| Pin pitch | 1.27mm | 0.65mm |
| Compatibility | Compatible | Incompatible |

The pin pitches differ by 0.62 mm.

Although both components have 20 pins, the difference in spacing prevents the TSSOP component from being properly soldered onto the SOIC footprint.

I identified the Nexperia 74AHCT244D,118 as a replacement candidate with the appropriate package.

### Voltage Regulator Compatibility

Another issue I encountered was determining which voltage regulator would fit our PCB.

The design document originally referenced an AP2112K 3.3V regulator. However, the PCB layout specifies an LM3940-3.3 regulator with a TO-220 footprint.

I also considered the LD1117S33CTR, but this component uses a SOT-223 package and is not a direct replacement for the TO-220 footprint.

| Regulator | Output Voltage | Package |
|---|---|---|
| AP2112K-3.3 | 3.3V | SOT-23-5 |
| LD1117S33CTR | 3.3V | SOT-223 |
| LM3940IT-3.3 | 3.3V | TO-220-3 |

The regulator footprint on our PCB is:

`Package_TO_SOT_THT:TO-220-3_Vertical`

The intended LM3940 pin assignments are:

| Pin | Function |
|---|---|
| 1 | 5V input |
| 2 | Ground |
| 3 | 3.3V output |

The schematic symbol references an L7805, while the component value specifies LM3940-3.3.

This is something we need to account for when reviewing the schematic and purchasing the regulator.

I identified the LM3940IT-3.3/NOPB as a candidate that matches the required package and output voltage.

### Regulator Capacitor Requirements

The PCB includes a 33uF output capacitor at C13.

The output capacitor is important for maintaining the stability of the voltage regulator.

In addition to capacitance, I need to verify the equivalent series resistance (ESR) requirements specified in the regulator datasheet.

A capacitor with the correct capacitance may still be unsuitable if its ESR is outside the regulator's required operating range.

### Component Candidates from BOM Review

| Reference | Component | Package | Quantity |
|---|---|---|---:|
| U2 | Wurth 82400102 | SOT-23-6 | 1 |
| U4, U5 | 74AHCT244D,118 | SOIC-20W | 2 |
| U6 | LM3940IT-3.3 | TO-220-3 | 1 |
| U7 | MAX98357AETE+T | TQFN-16 | 1 |
| C13 | 33uF capacitor | Radial | 1 |
| R1, R2 | 5.1k ohm resistor | 0805 | 2 |
| R8, R9 | 10k ohm resistor | 0805 | 2 |
| R12-R17 | 470 ohm resistor | 0805 | 6 |

The MCP23017 I/O expander also needs to match the SOIC-28W footprint specified on the PCB.

---

## October 29, 2026 - ESP32 Firmware and RGB Display Development

### RGB Matrix Configuration

I worked on configuring the display library to support two cascaded 64x64 RGB LED matrices.

The display configuration needs to account for:

| Parameter | Value |
|---|---|
| Individual panel width | 64 pixels |
| Individual panel height | 64 pixels |
| Number of panels | 2 |
| Combined width | 128 pixels |
| Combined height | 64 pixels |
| Interface | HUB75 |
| Controller | ESP32-S3 |

The goal is to treat both panels as one continuous display instead of controlling each panel separately.

The display library handles the continuous refreshing of the panels using DMA.

### GPIO Configuration

The firmware needs to assign GPIO pins to the following HUB75 signals:

- R1, G1, B1
- R2, G2, B2
- A, B, C, D, E
- CLK
- LAT
- OE

The total number of required display control signals is:

$$
N_{\mathrm{GPIO}} = 6 + 5 + 3 = 14
$$

*Equation (16): Number of HUB75 control signals*

The GPIO assignments in the firmware must match the physical connections on the PCB.

Incorrect GPIO assignments could result in incorrect colors, distorted images, flickering, or no display output.

### Display Layout Development

I started developing the display layout to organize each user's scheduling information into a separate region.

Each user region needs to contain:

- User initial or identifier.
- Bus departure countdown.
- Driving departure countdown.
- Walking departure countdown.
- Visual departure warnings.

Since the combined display resolution is only 128x64 pixels, I need to carefully consider the font size and positioning of the text.

The display code should calculate the starting horizontal position of each user region based on the user's index.

$$
x_i = iW_{\mathrm{user}}
$$

*Equation (17): Horizontal starting position of user region i*

For example, using 21-pixel-wide user regions:

| User Index | Starting X Coordinate |
|---:|---:|
| 0 | 0 |
| 1 | 21 |
| 2 | 42 |
| 3 | 63 |
| 4 | 84 |
| 5 | 105 |

These coordinates are an initial layout calculation. The final positions may need to be adjusted after testing the physical display.

### Scheduling State Machine

The display needs to respond to the scheduling state of each user independently.

The main scheduling states are:

| State | Condition | Display Behavior |
|---|---|---|
| NORMAL | Departure is outside warning window | Assigned user color |
| APPROACHING | Departure is within warning window | Yellow |
| LEAVE_NOW | Departure timestamp is reached | Red |
| LATE | Departure timestamp has passed | Late departure warning |

The remaining time is calculated using Equation (2).

The NORMAL state occurs when:

$$
t_{\mathrm{remaining}} > t_{\mathrm{warning}}
$$

*Equation (18): Normal state condition*

The APPROACHING state occurs when:

$$
0 < t_{\mathrm{remaining}} \leq t_{\mathrm{warning}}
$$

*Equation (19): Approaching state condition*

The departure alert becomes eligible when:

$$
t_{\mathrm{remaining}} \leq 0
$$

*Equation (20): Departure alert condition*

The firmware will need to distinguish the initial LEAVE_NOW transition from the subsequent LATE state to prevent repeatedly triggering the same alert.

### Current Progress

The initial display firmware is being developed, but the physical RGB matrices still need to be tested.

I need to verify the power connections and GPIO assignments before determining whether the display code works correctly on the hardware.

---

## November 1, 2026 - PCB Power-On Testing and ESP32 Verification

### PCB Inspection

After soldering the components onto the PCB, I inspected the board for potential assembly issues.

Some of the main things I checked include:

- Component orientation.
- Component placement.
- Solder joints.
- Potential solder bridges.
- Power and ground connections.
- USB-C connections.
- Microcontroller connections.

![Assembled PCB](visuals/figure03_assembled_pcb.png)

*Figure 3: Assembled custom PCB containing the ESP32-S3 and supporting circuitry.*

### Power Verification Results

| Test | Acceptance Criteria | Status |
|---|---|---|
| 5V supply | 4.75V to 5.25V | Confirmed |
| 3.3V supply | 3.201V to 3.399V | Confirmed |
| PCB power-on | Board receives power | Passed |
| ESP32 operation | Microcontroller functions | Passed |
| RGB matrix power | Panels receive appropriate power | In progress |
| Audio subsystem power | Amplifier receives appropriate power | Pending |

The initial voltage checks confirmed that the PCB could be powered and the ESP32 could operate.

The individual multimeter readings are unavailable, but the initial rail verification status is documented in my individual progress report.

Additional power testing is still required when both RGB matrices and the speaker are operating simultaneously.

### ESP32 Verification Results

| Test | Expected Result | Status |
|---|---|---|
| USB communication | ESP32 recognized by computer | Passed |
| Firmware upload | Program uploads successfully | Passed |
| Firmware execution | ESP32 executes uploaded program | Passed |
| Serial communication | Debugging information accessible | Confirmed |
| Display initialization | RGB matrices produce output | Pending |
| Audio playback | Speaker produces music | Pending |

### Current Subsystem Status

| Subsystem | Status |
|---|---|
| PCB assembly | Completed |
| Initial PCB power verification | Completed |
| ESP32 programming | Functional |
| RGB display firmware | Initial implementation completed |
| Physical RGB display output | Troubleshooting required |
| Speaker playback | Troubleshooting required |
| Complete system integration | Pending |

---

## November 2, 2026 - Individual Progress Report and Verification Planning

### Team Responsibilities

| Team Member | Main Responsibilities |
|---|---|
| Shailee | PCB assembly, component selection, ESP32 configuration, RGB display firmware |
| Amanda | Audio alerts, text notifications, scheduling firmware integration |
| Maddy | Physical audio circuitry, 3D-printed hooks, frame brackets |

All three of us will work together on final assembly and system-level verification.

### RGB Display Verification

Once the RGB matrices are functioning, I need to verify that the display code produces the expected output.

The first step will be testing basic colors and text. After confirming basic functionality, I will test the complete multi-user scheduling interface.

| Test | Verification Procedure | Expected Result |
|---|---|---|
| Initialization | Run basic display program | Both matrices produce output |
| Text rendering | Display known characters | Correct readable text |
| Color rendering | Display red, green, and blue | Correct colors |
| Panel cascading | Draw across both matrices | Continuous 128x64 display |
| User separation | Load three different users | Independent display regions |
| Countdown rendering | Load known countdown values | Correct values displayed |
| State transitions | Force different scheduling states | Correct warning colors |
| Continuous operation | Run display continuously | No noticeable flickering or resets |

### Departure Calculation Verification

To test the scheduling logic, I can use known event times, travel times, and preparation buffers.

The calculated departure times can then be compared against manually calculated reference values.

The departure calculation error is:

$$
e_T = |T_{\mathrm{calculated}} - T_{\mathrm{reference}}|
$$

*Equation (21): Departure calculation error*

The acceptable calculation error is:

$$
e_T \leq 60\ \mathrm{s}
$$

*Equation (22): Maximum allowable departure calculation error*

The following values can be used as controlled test inputs.

| User | Event Time | Travel Time | Buffer | Expected Departure |
|---|---|---|---|---|
| A | 2:00 PM | 20 min | 5 min | 1:35 PM |
| B | 3:30 PM | 15 min | 5 min | 3:10 PM |
| C | 5:00 PM | 30 min | 10 min | 4:20 PM |

These reference values will allow us to test whether the firmware correctly maintains separate scheduling information for multiple users.

### Audio Verification Planning

The audio subsystem needs to produce a noticeable music alert when the controller enters LEAVE_NOW.

The speaker output must be between 65 dBA and 85 dBA when measured at a distance of 1 meter.

The acceptable sound level range is:

$$
65 \leq L_A \leq 85\ \mathrm{dBA}
$$

*Equation (23): Acceptable speaker sound level*

We also need to verify that the visual and audio alerts begin within 100ms of the state transition and within 100ms of each other.

These tests will be performed after basic speaker playback is functioning.

---

## November 8, 2026 - Google Calendar Integration and Firmware Debugging

### Simulated Scheduling Test

I used an ESP32-C6 to test the scheduling logic before integrating it with the ESP32-S3 on our custom PCB.

The purpose of this test was to verify the software independently of the display hardware.

The scheduling states were represented using the following numerical values:

| State | Value |
|---|---:|
| NORMAL | 1 |
| APPROACHING | 2 |
| LEAVE_NOW | 3 |
| LATE | 4 |

I monitored the countdown values and state transitions using the Serial Monitor.

The simulated test showed that all nine countdowns could operate independently.

I also observed a countdown reaching -60 seconds and confirmed that the corresponding transition was detected once.

This is important because we do not want the same departure alert to repeatedly trigger every time the main loop executes.

### Initial HTTP Request Results

During integration, I observed different HTTP responses for the three users.

| User | HTTP Status | Event Found |
|---|---:|---|
| A | 200 | False |
| B | 403 | Not available |
| C | 200 | False |

An HTTP 200 response indicates that the request was successfully processed, but it does not necessarily mean that valid calendar information was returned.

An HTTP 403 response indicates that access to the requested resource was forbidden.

For User B, I need to review the calendar permissions and Apps Script deployment settings.

For Users A and C, I need to determine whether there are upcoming events that meet the script's search criteria.

### JSON Parsing Issue

Another issue I encountered was that the ESP32 continued displaying the NO_EVENT state even when scheduling information was returned.

The Google Apps Script response for User A contained a field named:

`leaveEpoch`

However, the ESP32 firmware expected three separate departure timestamp fields:

- walkingLeaveEpoch
- drivingLeaveEpoch
- busLeaveEpoch

Because the expected fields were missing, the firmware could not retrieve the individual departure timestamps.

This prevented the countdowns from being initialized correctly.

### Debugging the JSON Interface

The Apps Script response and ESP32 firmware need to use consistent field names.

The intended response structure should contain separate departure timestamps for each transportation method.

Example response structure:

```json
{
  "eventFound": true,
  "walkingLeaveEpoch": 1794166500,
  "drivingLeaveEpoch": 1794167400,
  "busLeaveEpoch": 1794166800
}
```

These timestamps are example values used to illustrate the required JSON structure.

The firmware should check whether each field exists before attempting to calculate a countdown.

If a field is missing or invalid, the firmware should handle that transportation method appropriately instead of using an incorrect departure timestamp.

### Epoch Timestamp Calculations

Using epoch timestamps makes it easier to calculate the remaining time until departure.

The remaining time in seconds is:

$$
t_{\mathrm{remaining}} = t_{\mathrm{leaveEpoch}} - t_{\mathrm{currentEpoch}}
$$

*Equation (24): Remaining time using epoch timestamps*

The remaining time can be converted to minutes using:

$$
t_{\mathrm{minutes}} = \frac{t_{\mathrm{remaining}}}{60}
$$

*Equation (25): Conversion from seconds to minutes*

For example, if the departure timestamp is 900 seconds ahead of the current timestamp:

$$
t_{\mathrm{minutes}} = \frac{900}{60} = 15
$$

The display should indicate that the user has approximately 15 minutes remaining before departure.

A negative remaining time indicates that the departure timestamp has already passed.

---

## November 9, 2026 - RGB Matrix Hardware Troubleshooting

### Initial Observations

When testing the RGB matrices, I noticed that the panels would briefly flash when resetting the ESP32.

However, the matrices were not consistently displaying the intended colors or patterns.

I also noticed that the matrices would briefly flash even when their dedicated power connections were disconnected and only the HUB75 ribbon cables were connected.

This suggests that some current may be reaching the matrices through the HUB75 signal connections.

This behavior is not intended, since the matrices should receive their operating power through their dedicated 5V and ground connections.

### Power Supply Verification

I used a digital multimeter to measure the voltage directly at the power terminals of both RGB matrices.

| Measurement Location | Measured Voltage | Expected Range |
|---|---:|---|
| Matrix 1 power terminals | Approximately 5.3V | 4.75-5.25V |
| Matrix 2 power terminals | Approximately 5.3V | 4.75-5.25V |

Both matrices are receiving power from the shared external power supply.

The measured voltage deviation from the nominal 5V supply is:

$$
e_V = \frac{|5.3 - 5.0|}{5.0} \times 100\% = 6\%
$$

*Equation (26): Measured matrix supply voltage deviation*

Our design specifies a maximum voltage deviation of 5%.

The measured voltage exceeds the upper limit by:

$$
V_{\mathrm{excess}} = 5.3 - 5.25 = 0.05\ \mathrm{V}
$$

*Equation (27): Voltage above the specified upper limit*

Although both matrices are receiving power, the measured voltage is slightly outside our specified range.

The voltage should be checked again under normal display operation.

### HUB75 Connector Verification

I reviewed the HUB75 connections on our PCB to make sure the firmware configuration corresponds to the physical connector pin assignments.

| Connector Pin | Signal | Function |
|---:|---|---|
| 1 | R1 | Upper red data |
| 2 | G1 | Upper green data |
| 3 | B1 | Upper blue data |
| 4 | GND | Ground |
| 5 | R2 | Lower red data |
| 6 | G2 | Lower green data |
| 7 | B2 | Lower blue data |
| 8 | E | Row address |
| 9 | A | Row address |
| 10 | B | Row address |
| 11 | C | Row address |
| 12 | D | Row address |
| 13 | CLK | Clock |
| 14 | LAT | Latch |
| 15 | OE | Output enable |
| 16 | GND | Ground |

There are 14 control signals and two ground connections on each HUB75 connector.

I need to make sure the ESP32 GPIO assignments match the corresponding signals on the PCB.

The HUB75 connector pin numbers should not be confused with the ESP32 GPIO numbers.

### Ribbon Cable Connections

Another potential source of the problem is the orientation of the HUB75 ribbon cables.

The RGB matrices have separate input and output connectors that allow multiple panels to be cascaded.

The intended connection order is:

```text
ESP32-S3
    |
Logic Level Buffers
    |
PCB HUB75 Connector
    |
Matrix 1 INPUT
    |
Matrix 1 OUTPUT
    |
Matrix 2 INPUT
```

*Figure 4: Intended HUB75 signal connection path.*

Both matrices also require their own connections to the external 5V power supply and common ground.

Connecting the ribbon cable to the wrong connector or reversing its orientation could prevent the matrices from receiving the intended signals.

### Solid-Color Display Testing

To isolate the problem, I tested basic solid-color patterns instead of running the complete scheduling interface.

The results showed that the red and green channels were functioning, but the blue channel was not displaying correctly.

| Requested Color | Expected Output | Observed Output | Status |
|---|---|---|---|
| Red | Red | Red | Passed |
| Green | Green | Green | Passed |
| Blue | Blue | No sustained blue output | Failed |
| Magenta | Red + Blue | Red | Failed |
| Cyan | Green + Blue | Green | Failed |

Both matrices exhibited the missing blue channel.

However, blue was visible briefly when resetting the ESP32.

This suggests that the blue LEDs themselves are capable of producing light, but the blue data signals may not be reaching the matrices correctly during normal operation.

---

## November 10, 2026 - Matrix Flickering and Brownout Troubleshooting

### Individual Matrix Testing

I tested the matrices separately to determine whether both panels exhibited the same behavior.

| Test Configuration | Observed Behavior |
|---|---|
| Matrix 1 connected individually | Matrix operates |
| Matrix 2 connected individually | Flickers or remains dark |
| Both matrices disconnected | ESP32 operates without brownout |
| Matrix 2 with HUB75 connected but dedicated power disconnected | Unexpected illumination observed |

Matrix 1 was able to operate independently, while Matrix 2 continued exhibiting inconsistent behavior.

This helped narrow down the issue to the second matrix, its connections, or the additional load placed on the power subsystem.

However, these observations do not confirm that Matrix 2 is permanently damaged.

### ESP32 Brownout Errors

I encountered brownout errors while troubleshooting the display subsystem.

A brownout occurs when the supply voltage drops below the minimum voltage required for reliable microcontroller operation.

The ESP32 detects this condition and resets to prevent unstable operation.

Potential causes of the brownout include:

- Sudden increases in matrix current consumption.
- Voltage drops across power supply wires.
- Insufficient voltage regulator capacity.
- Loose power or ground connections.
- Short circuits or unintended current paths.
- Voltage fluctuations during panel initialization.

When I disconnected the matrices, the ESP32 stopped experiencing brownout errors.

This suggests that connecting the display subsystem is contributing to the power instability.

### Back-Powering Investigation

One of the more concerning observations was that Matrix 2 briefly illuminated even when its dedicated 5V and ground connections were disconnected.

The HUB75 ribbon cable was still connected to the PCB during this observation.

This suggests that current may be entering the matrix through its signal connections.

This behavior is commonly referred to as back-powering.

The suspected current path is illustrated below.

```text
External Power Supply
         |
         v
       PCB
         |
         v
  Logic Level Buffers
         |
         v
   HUB75 Signal Lines
         |
         v
  Unpowered RGB Matrix
```

*Figure 5: Suspected unintended current path through the HUB75 interface.*

The exact current path has not been confirmed.

The HUB75 interface should only provide control signals and a ground reference. It should not provide the operating power required by the RGB matrices.

Continuing to operate the matrices in this configuration could potentially damage the components.

I need to make sure that the matrices have their dedicated power connections before applying control signals.

### Display Flickering

Matrix 2 continued flickering or remaining dark during individual testing.

Potential causes include:

| Potential Cause | Explanation |
|---|---|
| Power instability | Matrix voltage may fluctuate during operation |
| Incorrect cable orientation | Control signals may reach incorrect pins |
| Loose connection | Signals may become intermittent |
| Clock signal issue | Pixel data may not be transferred correctly |
| Output enable issue | LEDs may turn on and off incorrectly |
| Row address issue | Incorrect rows may be activated |
| Library configuration | Refresh timing may not match the panel |
| Matrix hardware issue | Individual panel circuitry may be damaged |

Since Matrix 1 operates independently, I want to compare the connections and configuration used for each matrix.

![RGB matrix troubleshooting](visuals/figure14_matrix_debugging.png)

*Figure 6: Unexpected vertical lines and incomplete RGB matrix output observed during display troubleshooting before final system integration.*

### Troubleshooting Summary

| Issue | Current Status |
|---|---|
| Matrix 1 individual operation | Functional |
| Matrix 2 individual operation | Inconsistent |
| ESP32 operation without matrices | Functional |
| Brownout errors | Associated with display connection |
| Back-powering | Suspected |
| Blue channel issue | Further investigation required |
| Stable two-panel operation | Not yet verified |
| Root cause | Not yet confirmed |

---

## November 23, 2026 - Dual-Matrix Rendering and Multi-User Display Debugging

### Multi-User Display Layout

I continued working on the display layout to separate the scheduling information for each user.

The six-position display layout uses vertical dividers at the following horizontal coordinates:

- x = 21
- x = 42
- x = 64
- x = 85
- x = 107

The dividers extend from y = 0 to y = 63.

Each user section contains an identifier and three transportation countdowns.

The display layout can be represented as follows:

```text
                 128 Pixels
+------+------+------+------+------+------+
| User | User | User | User | User | User |
|      |      |      |      |      |      |
| Walk | Walk | Walk | Walk | Walk | Walk |
|      |      |      |      |      |      |
| Car  | Car  | Car  | Car  | Car  | Car  |
|      |      |      |      |      |      |
| Bus  | Bus  | Bus  | Bus  | Bus  | Bus  |
+------+------+------+------+------+------+
                 64 Pixels High
```

*Figure 7: Conceptual six-position RGB display layout.*

### Display Update Function

I developed the updateMatrix() function to update the information displayed for all users.

The intended sequence is:

1. Check whether the matrix has initialized.
2. Clear the previous display contents.
3. Loop through the configured users.
4. Call drawUser() for each user.
5. Draw the vertical dividers between user sections.

The following code represents the general structure of the display update function.

```cpp
void updateMatrix(user users[]) {
    if (matrix == nullptr) {
        return;
    }

matrix->clearScreen();

for (int i = 0; i < NUM_USERS; i++) { drawUser(users[i], i); }

uint16_t gray = matrix->color565(50, 50, 50);

    matrix->drawLine(21, 0, 21, 63, gray);
    matrix->drawLine(42, 0, 42, 63, gray);
    matrix->drawLine(64, 0, 64, 63, gray);
    matrix->drawLine(85, 0, 85, 63, gray);
    matrix->drawLine(107, 0, 107, 63, gray);
}
```

The drawUser() function handles the positioning, countdowns, and colors for each individual user.

Separating these functions allows me to change the layout of one user section without modifying the entire display update function.

### Solid-Color Rectangle Test

To isolate the display rendering functionality, I temporarily commented out the normal user rendering code and introduced a solid-color rectangle test.

I wanted to fill User P's entire section with red to determine whether the display library could correctly render a specific user region.

The test rectangle uses the following parameters:

| Parameter | Value |
|---|---:|
| Starting X coordinate | 86 |
| Starting Y coordinate | 0 |
| Width | 21 pixels |
| Height | 64 pixels |
| Red | 255 |
| Green | 0 |
| Blue | 0 |

The corresponding test code is:

```cpp
matrix->fillRect(
    86, 0, 21, 64,
    matrix->color565(255, 0, 0)
);
```

The final horizontal coordinate of the rectangle is:

$$
x_{\mathrm{end}} = 86 + 21 - 1 = 106
$$

*Equation (28): Final horizontal coordinate of the test rectangle*

This rectangle is within the boundaries of the combined 128x64 display.

However, when testing with only one 64x64 matrix, the rectangle is outside the visible display area.

The valid horizontal coordinates for a single matrix are:

$$
0 \leq x \leq 63
$$

*Equation (29): Valid single-panel horizontal coordinates*

The valid horizontal coordinates for two cascaded matrices are:

$$
0 \leq x \leq 127
$$

*Equation (30): Valid dual-panel horizontal coordinates*

This means that the rectangle test requires the second panel to be visible.

For single-panel testing, I can use a full-screen color pattern or a rectangle within the first 64 columns.

### Display Clearing Issue

While reviewing the display update code, I noticed that clearing the screen after drawing the user information would immediately erase the output.

The correct order should be:

```text
Clear previous display
          |
          v
Draw user information
          |
          v
Draw section dividers
          |
          v
Display completed frame
```

*Figure 8: Intended display rendering sequence.*

The screen should be cleared before drawing the updated information, not after the frame has been completed.

### Scheduling Integration

I also monitored the scheduling information through the Serial Monitor to determine whether the controller was maintaining independent countdowns.

The following countdown values appeared during firmware debugging.

| User | Mode 1 | Mode 2 | Mode 3 |
|---|---:|---:|---:|
| A | -757 | -63 | -745 |
| S | -214 | 139 | -600 |

The countdown values are represented in seconds.

Negative values indicate that the corresponding departure time has already passed.

For User S, the positive countdown of 139 seconds corresponds to:

$$
t_{\mathrm{minutes}} = \frac{139}{60} \approx 2.32
$$

*Equation (31): Conversion of an observed countdown to minutes*

This is approximately 2 minutes and 19 seconds remaining before departure.

The serial output showed that different transportation methods could be in different scheduling states for the same user.

### Invalid Countdown Handling

I also observed the following value for users without valid scheduling information:

`-2147483648`

This value corresponds to the minimum value of a signed 32-bit integer.

$$
INT32_{\mathrm{min}} = -2^{31} = -2147483648
$$

*Equation (32): Minimum signed 32-bit integer value*

This value should not be displayed as a normal departure countdown.

The display code needs to check for invalid or unavailable scheduling information before converting the countdown into minutes.

Otherwise, an unavailable event could appear as an extremely overdue departure.

---

## November 27, 2026 - Phone Notifications and Scheduling Integration

### Notification Timing

The firmware uses the following notification thresholds relative to the departure timestamp.

| Threshold | Meaning |
|---:|---|
| 120 seconds | 2 minutes before departure |
| 0 seconds | Departure time reached |
| -300 seconds | 5 minutes after departure |

The notification timing is determined using the remaining departure time.

$$
t_{\mathrm{remaining}} = T_{\mathrm{departure}} - T_{\mathrm{current}}
$$

*Equation (33): Remaining time used for notification scheduling*

For a departure time of 2:00 PM, the expected notification schedule would be:

| Notification | Expected Time |
|---|---|
| Approaching departure | 1:58 PM |
| Departure reminder | 2:00 PM |
| Late reminder | 2:05 PM |

These are calculated reference times that can be used during notification testing.

### Duplicate Notification Issue

One issue I encountered was related to updating travel estimates throughout the day.

The Google Maps travel estimates can change due to traffic conditions and other factors.

When the calendar information is refreshed, the departure timestamps may also change.

However, updating a departure timestamp should not automatically reset the notification history for the same event.

Otherwise, a user could receive the same notification multiple times.

For example, consider the following scenario.

| Time | Action |
|---|---|
| 1:58 PM | Approaching departure notification sent |
| 1:58:30 PM | Calendar and travel information refreshed |
| 1:59 PM | Updated departure countdown displayed |
| 2:00 PM | Departure notification becomes eligible |

The calendar refresh should update the displayed countdown without sending another approaching departure notification that was already sent.

### Notification State Tracking

To prevent duplicate notifications, the firmware needs to maintain notification history independently of the current departure timestamp.

Each transportation method can maintain separate notification flags.

| Flag | Purpose |
|---|---|
| approachingSent | Track approaching notification |
| departureSent | Track departure notification |
| lateSent | Track late notification |

These names represent the intended notification tracking logic.

When a notification is sent successfully, its corresponding flag should be updated.

Refreshing the travel estimate should preserve these flags for the same event.

When a new event is retrieved, the notification flags can be reset for that event.

The intended notification logic is:

```text
Retrieve updated event information
                |
                v
       Is this a new event?
          /            \
        Yes             No
         |               |
 Reset notification   Preserve existing
       flags          notification flags
          \             /
           v           v
      Update departure timestamps
                |
                v
       Evaluate notifications
```

*Figure 9: Intended notification state tracking during calendar refreshes.*

### Blocking Execution Analysis

The current sequential execution structure can be represented as follows:

```text
Main firmware loop
        |
        v
Refresh calendar information
        |
        v
Wait for HTTP response
        |
        v
Update scheduling states
        |
        v
Update RGB matrices
        |
        v
Process audio and notifications
        |
        v
Repeat
```

*Figure 10: Sequential execution structure with blocking network requests.*

If the departure timestamp occurs while the controller is waiting for an HTTP response, the departure alert may not be processed until the request finishes.

The alert timing error can be calculated using:

$$
e_{\mathrm{alert}} = |T_{\mathrm{actualAlert}} - T_{\mathrm{expectedAlert}}|
$$

*Equation (34): Departure alert timing error*

Our design requires the local visual and audio alerts to begin within 100ms of the departure state transition.

$$
e_{\mathrm{alert}} \leq 0.1\ \mathrm{s}
$$

*Equation (35): Maximum allowable local alert timing error*

For example, if a blocking network request delays processing by 2 seconds, the potential delay is:

$$
\frac{2}{0.1} = 20
$$

*Equation (36): Example delay relative to the allowable alert timing error*

This hypothetical delay is 20 times greater than the allowable timing error.

The actual network delay needs to be measured during system verification.

### Proposed Firmware Architecture

To address this issue, I want to separate the time-sensitive scheduling operations from the network communication.

The proposed architecture includes:

- A scheduling task that continuously evaluates
  departure timestamps.
- A display task that updates the RGB matrices.
- A network task that retrieves calendar information.
- A notification queue for outgoing HTTP requests.
- Audio and key detection processing that does not
  depend on calendar requests finishing.

```text
             ESP32-S3
                 |
    +------------+------------+
    |            |            |
 Scheduling    Display      Network
    Task        Task          Task
    |            |            |
 Key States    HUB75       Calendar API
 Audio Alerts  Matrices    ntfy Requests
    |                         ^
    +--- Notification Queue --+
```

*Figure 11: Proposed separation of time-sensitive operations and network communication.*

This architecture should allow the display and scheduling logic to continue operating while network requests are being processed.

I need to investigate how FreeRTOS tasks and queues can be used to implement this functionality on the ESP32-S3.

### Additional Scheduling Requirements

I also identified several improvements that need to be incorporated before final system integration.

- Display transportation methods in the order
  Walk, Bus, and Drive.
- Display unavailable transportation methods as --.
- Support configurable user initials and colors.
- Validate user initials before saving them.
- Suppress the transportation notification associated
  with the latest departure time.
- Update departure countdowns when events are
  rescheduled.
- Restart the shared song when another user reaches
  their departure time.
- Continue playing the alert until all active users
  have removed their keys.

These changes should improve the usability of the scheduler when multiple household members have overlapping departure times.

---

## December 3, 2026 - ESP32 Troubleshooting and Concurrent Firmware Development

### ESP32 Programming Issue

While uploading the updated firmware to the ESP32-S3, I encountered issues with the USB serial connection.

The Arduino IDE configuration was:

| Parameter | Configuration |
|---|---|
| Board | ESP32-S3 Dev Module |
| Serial port | /dev/cu.usbmodem2101 |
| Upload tool | esptool |
| esptool version | 5.3.1 |

One of the errors encountered during development was:

```text
Could not configure port: Device not configured
```

I also encountered a Missing FQBN error despite having selected the ESP32-S3 board.

These errors indicated potential issues with the development environment or serial connection rather than necessarily indicating an issue with the firmware.

### Audio Integration Issue

The speaker was able to play music using a standalone audio test program.

However, the speaker was not consistently playing music when a user reached their departure time.

This suggested that the issue was related to the integration of the audio subsystem with the scheduling and key detection logic.

The Serial Monitor showed:

```text
hook=away, audio=ready
```

The audio subsystem was ready, but the firmware interpreted the key hook as being empty.

This prevented the departure alert from activating under the intended conditions.

### Key Detection Logic

I investigated the logic used to interpret the microswitch input.

The original comparison interpreted the input using:

```cpp
input == 0
```

The revised comparison used:

```cpp
input != 0
```

The change was intended to correct the interpretation of whether a user's keys were present or absent.

The intended relationship between the key status and departure alert is:

| Departure State | Key Status | Expected Audio Behavior |
|---|---|---|
| NORMAL | Present | No alert |
| APPROACHING | Present | No departure music |
| LEAVE_NOW | Present | Start music |
| LEAVE_NOW | Absent | No new alert |
| Active alert | All active users remove keys | Stop music |

The key detection logic must correctly identify the physical state of the microswitch before the audio subsystem can respond appropriately.

### LittleFS Audio File Issue

Another issue encountered during audio integration was related to opening the WAV file stored in LittleFS.

The following error appeared:

```text
Unable to allocate FD
```

This error indicates that the filesystem was unable to allocate another file descriptor.

Repeated attempts to open the audio file could prevent playback from starting if previously opened file resources were not properly released.

I reviewed the audio playback logic to determine whether file handles were being opened and closed appropriately.

Later serial output indicated that playback was able to start.

This confirmed that the stored audio file and speaker hardware were capable of producing audio, although the complete departure-triggered behavior still required verification.

### Calendar Refresh Timing Conflict

I continued investigating the timing conflict between calendar refreshes and local departure alerts.

The firmware performs several operations that have different timing requirements.

| Operation | Configured Interval |
|---|---:|
| Calendar refresh | 60,000ms |
| Countdown evaluation | 1,000ms |
| Phone notification condition evaluation | 1,000ms |
| Local board processing | 10ms |

The calendar refresh requires an external HTTP request, which can take considerably longer than the local processing interval.

When these operations execute sequentially, the calendar request can delay the scheduling state machine.

### Proposed Concurrent Architecture

```text
              ESP32-S3
                  |
    +-------------+-------------+
    |             |             |
 Main Control   Calendar     Notification
    Loop         Worker         Worker
    |             |             |
    |         HTTP Request   HTTP POST
    |             |             |
    |        Result Queue    Result Queue
    |             |             |
    +-------------+-------------+
    |
    +-- RGB Matrix Updates
    +-- Scheduling States
    +-- Key Detection
    +-- Speaker Task
```

*Figure 12: Proposed concurrent firmware architecture using FreeRTOS tasks and queues.*

### Shared Data Protection

Introducing multiple tasks creates another issue: multiple tasks may attempt to access or modify the same scheduling information.

Examples of shared information include:

- User settings.
- Calendar URLs.
- Departure timestamps.
- Notification history.
- Scheduling states.

If one task updates a departure timestamp while another task is reading it, the firmware could temporarily use inconsistent information.

I investigated using mutexes to protect shared settings and queues to transfer completed network results between tasks.

The mutex should only be held while accessing or updating the shared information.

It should not remain locked throughout an entire HTTP request because this would introduce another blocking dependency.

### Current Progress

| Subsystem | Status |
|---|---|
| Standalone speaker playback | Functional |
| Integrated speaker playback | Debugging and integration |
| Key detection polarity | Revised |
| Calendar and Maps integration | Implemented |
| Phone notification integration | Implemented |
| Blocking network request issue | Identified |
| FreeRTOS architecture | Under development |
| Final timing verification | Pending |

---

## December 4, 2026 - FreeRTOS Implementation and Final System Integration

### Final Firmware Architecture

The final firmware architecture separates local hardware operations from network communication.

```text
              ESP32-S3
                  |
     +------------+-------------+
     |            |             |
 Local Control  Calendar    Notification
     |           Task          Queue
     |            |             |
     |        Google APIs    HTTP POST
     |            |             |
     |       Updated Event     ntfy
     |            |
     +------------+
     |
     +-- RGB Matrix Updates
     +-- Scheduling State Machine
     +-- Key Hook Detection
     +-- Indicator LEDs
     +-- Audio Playback
```

*Figure 13: Final conceptual firmware architecture.*

The main control logic processes the local hardware and scheduling operations independently of the external network requests.

### Key Detection Integration

The final system uses an MCP23017 GPIO expander to process the microswitch inputs associated with the individual key hooks.

Each hook detects whether a user's keys are present or absent.

The corresponding indicator LED provides visual feedback regarding the hook status.

Mechanical switches can produce several rapid electrical transitions when pressed or released.

To prevent these transitions from being interpreted as multiple key events, the firmware uses a debounce interval of 40ms.

$$
T_{\mathrm{debounce}} = 40\ \mathrm{ms} = 0.04\ \mathrm{s}
$$

*Equation (37): Configured microswitch debounce interval*

The input must remain stable for the configured debounce interval before the firmware accepts the updated key status.

### Audio and Key Hook Integration

The speaker is now functioning with the departure alert logic.

When a user reaches their departure time and their keys are still present, the system can activate the music alert.

The intended behavior for overlapping departure alerts is summarized below.

| Scenario | Expected Behavior |
|---|---|
| User reaches departure time with keys present | Start music |
| Another user reaches departure time | Restart music |
| One active user removes their keys | Continue music if another active user remains |
| All active users remove their keys | Stop music |
| User reaches departure time with keys absent | Do not initiate unnecessary music |

The audio subsystem uses the MAX98357A I2S amplifier and Adafruit speaker.

Integrating the key detection logic with the speaker allows the alert to respond to the physical actions of the household members.

### Final RGB Display Integration

Both RGB matrices are now functioning.

The combined display has a resolution of 128x64 pixels and supports six configurable user positions.

The firmware displays:

- User initials.
- Walking departure countdown.
- Bus departure countdown.
- Driving departure countdown.
- Color-coded scheduling states.
- Indicators for unavailable transportation methods.

The six user positions provide 18 countdown positions, twice the original minimum.

This represents the configured software capacity rather than a measured six-user stress test.

### User Configuration Interface

The final firmware also includes a local configuration website.

This allows user settings to be modified without recompiling and uploading the complete firmware.

The configurable information includes user identifiers, display settings, and scheduling information.

This makes the system more practical for household use because users can update their settings without directly modifying the embedded source code.

### Final System Integration

All major hardware and software subsystems are now functioning together.

| Subsystem | Final Functional Status |
|---|---|
| Custom PCB | Functional |
| ESP32-S3 | Functional |
| External power supply | Functional |
| RGB Matrix 1 | Functional |
| RGB Matrix 2 | Functional |
| Combined RGB display | Functional |
| Key hook microswitches | Functional |
| Key hook indicator LEDs | Functional |
| I2S amplifier | Functional |
| Speaker music playback | Functional |
| Google Calendar integration | Functional |
| Google Maps integration | Functional |
| Departure countdown calculations | Functional |
| Phone notifications | Functional |
| FreeRTOS task separation | Functional |

The system can retrieve upcoming events, calculate departure times, display countdowns, detect key presence, and provide visual, audio, and phone notifications.

### End-to-End System Operation

The final system follows the sequence below.

```text
Retrieve upcoming calendar event
                |
                v
Retrieve transportation estimates
                |
                v
Calculate departure timestamps
                |
                v
Display individual countdowns
                |
                v
Evaluate scheduling states
                |
                v
Approaching departure notification
                |
                v
        Reach departure time
                |
                v
Activate visual and audio alerts
                |
                v
Monitor key hook status
                |
                v
Stop music when active keys are removed
```

*Figure 14: Final end-to-end system operation.*

![Final Household Smart Scheduler](visuals/figure15_final_system.png)

*Figure 15: Completed Household Smart Scheduler with two integrated RGB matrices, six user sections, transportation countdowns, key hooks, and LED status indicators.*

---

## December 4, 2026 - Final Verification and Project Conclusion

### Quantitative Requirements

| Requirement | Design Target | Final Result |
|---|---|---|
| Power supply capacity | At least 50W | 100W rated |
| Supply current capacity | At least 10A | 20A rated |
| 5V rail | 4.75-5.25V | Earlier reading approximately 5.3V; final reading unavailable |
| 3.3V rail | 3.201-3.399V | Initial verification confirmed |
| Display resolution | 128x64 | 128x64 |
| Supported users | At least 3 | 6 displayed positions |
| Countdown positions | At least 9 | 18 |
| Countdown update interval | <=60s | Approximately 1s configured |
| Departure calculation error | <=60s | Reported within requirement; raw data unavailable |
| LEAVE_NOW transition error | <=100ms | Functional |
| Key detection accuracy | >=90% | Reported within requirement; raw data unavailable |
| Notification request delay | <=1s | Tested; exact delay unavailable |
| Visual alert latency | <=100ms | Functional |
| Audio alert latency | <=100ms | Functional |
| Audio/visual synchronization | <=100ms | Functional |
| Speaker sound level at 1m | 65-85 dBA | Tested and reported within range; raw readings unavailable |

The completed system operated successfully during final testing. Original individual measurement records are unavailable, so exact measured latencies, sound levels, and key detection accuracy cannot be reported.

### Phone Notification Verification

![Phone notification verification](visuals/figure16_phone_notifications.png)

*Figure 16: Successful delivery of driving departure and LEAVE NOW notifications through ntfy.*

The screenshot demonstrates successful notification delivery to User A.

### Individual Contributions

My main contributions throughout the semester included:

- PCB component selection, layout, and assembly.
- Component footprint and pin assignment verification.
- PCB power testing using a digital multimeter.
- ESP32-S3 configuration and programming.
- RGB matrix initialization and display development.
- Multi-user countdown rendering and color transitions.
- Matrix flickering and power troubleshooting.
- Scheduling state machine development.
- Calendar and notification integration.
- FreeRTOS implementation.
- Assistance with audio and key hook integration.
- Final system testing and verification.

### Engineering Reflection

This project taught me how to integrate hardware and software into a complete embedded system.

One of my biggest challenges was getting both RGB matrices to function correctly. Testing individual panels, colors, power connections, and display functions helped me isolate problems.

Another major challenge was preventing blocking network requests from delaying departure alerts. Implementing FreeRTOS helped resolve this issue and improved the responsiveness of the system.

I also gained experience with PCB assembly, component selection, datasheets, and debugging physical hardware.

### Conclusion

Our team successfully developed a functional Household Smart Scheduler that combines live calendar information, transportation estimates, departure countdowns, key detection, music alerts, and phone notifications.

The final device supports six user positions and integrates all major hardware and software subsystems.

This project strengthened my understanding of PCB development, embedded programming, hardware troubleshooting, concurrent firmware, and system integration.


---

