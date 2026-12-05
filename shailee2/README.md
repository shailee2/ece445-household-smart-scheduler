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

### Objective

Brainstorm project ideas with my group and develop an initial
proposal for our senior design project.

### Work Completed

Our group decided to work on a Household Smart Scheduler.
The goal of this project is to help people living in the
same household manage their schedules and leave on time
for their upcoming events.

We wanted to create a centralized display that would show
each user's upcoming event, travel time, and how much time
they have left before they need to leave.

Some of the features we discussed include:

- Supporting at least three users.
- Connecting to each user's calendar.
- Calculating travel times for different transportation methods.
- Displaying individual departure countdowns.
- Including a 2-5 minute buffer for getting ready.
- Using buttons and LEDs to indicate whether a user is home.
- Using weather and transportation information to determine
  when each user should leave.

### Initial System Design

We initially considered using a Raspberry Pi as our main
processor because it could handle multiple API requests
while controlling the display.

The main components of our initial design include:

- Raspberry Pi
- LED display
- Physical buttons
- Status LEDs
- Power supply
- Calendar and transportation APIs

### Proposal Feedback

Amanda submitted our initial proposal at 4:17 PM.

Later that evening, Professor Fliflet responded with two
main concerns about our project:

- We need to use a microcontroller, such as an ESP32 or
  STM32, instead of a Raspberry Pi.
- Our project needs to incorporate more hardware since
  the initial proposal is too similar to a software application.

Based on this feedback, we need to make changes to our
design and incorporate more physical components and sensors.

### Next Steps

- Research different microcontrollers.
- Brainstorm additional hardware features.
- Research sensors for detecting whether a user is home.
- Revise the proposal based on the professor's feedback.
- Determine what components we need on our custom PCB.


---

## September 3, 2026 - Proposal Revisions

### Objective

Revise our initial project proposal based on the feedback
from Professor Fliflet and incorporate more hardware into
our design.

### Work Completed

I worked on modifying our proposal to make the project
more hardware focused. Instead of using a Raspberry Pi,
I proposed using a microcontroller with Wi-Fi capabilities
and designing our own PCB.

I also proposed replacing the home/away buttons with
individual key hooks. Each hook would have a sensor that
detects whether a user's keys are present.

If it is time for a user to leave and their keys are still
on the hook, the system will trigger an alert. Removing
the keys from the hook will clear the alert.

The hardware we are considering includes:

- Wi-Fi enabled microcontroller
- Custom PCB
- RGB LED display
- Mechanical switches or pressure sensors
- Individual status LEDs
- Piezo buzzer
- Voltage regulation circuitry

### Scheduling Logic

The system will calculate the departure time for each user
based on their event time, travel time, and preparation buffer.

$$
t_{\mathrm{departure}} = t_{\mathrm{event}} - t_{\mathrm{travel}} - t_{\mathrm{buffer}}
$$

*Equation (1)*

The remaining time before departure can be calculated using:

$$
t_{\mathrm{remaining}} = t_{\mathrm{departure}} - t_{\mathrm{current}}
$$

*Equation (2)*

For example, if a user has an event at 2:00 PM, a travel
time of 20 minutes, and a preparation buffer of 5 minutes,
their departure time would be 1:35 PM.

### Proposal Updates

I submitted three revisions to our proposal today:

- 1:23 PM: Added a custom PCB, microcontroller, key hook
  sensors, LEDs, and audible alerts.
- 1:26 PM: Simplified the travel time calculations to reduce
  the software complexity of the project.
- 1:28 PM: Submitted another version of the proposal with
  more emphasis on the hardware components.

For now, we are considering using preset travel times
instead of live travel estimates so that we can focus
more on the hardware implementation.

### Design Changes

| Component | Initial Design | Updated Design |
|---|---|---|
| Processor | Raspberry Pi | Wi-Fi microcontroller |
| PCB | Not specified | Custom PCB |
| User detection | Manual buttons | Key hook sensors |
| Alerts | Visual | Visual and audible |
| Travel times | Live estimates | Preset travel times |

### Initial Requirements

- Support at least three users.
- Display individual departure countdowns.
- Support multiple transportation methods.
- Detect key presence with at least 90% accuracy.
- Provide visual and audible departure alerts.

### Next Steps

- Research ESP32 microcontroller options.
- Research RGB LED matrices and their interfaces.
- Determine how to implement the key hook sensors.
- Research power supplies and voltage regulators.
- Begin developing the system block diagram.


---

## September 10, 2026 - System Architecture and Requirements

### Objective

Refine our project design, determine the main subsystems,
and establish requirements for the final product.

### Display Design

We decided to use two 64x64 RGB LED matrices placed next
to each other. This will give us more space to display
multiple users and their upcoming events.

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

Each user will have their own section on the display.
We want to display their name, upcoming event, departure
countdowns, and any alerts.

### Travel Time Calculations

We want to incorporate live travel time estimates into
our design so that users can determine when they need
to leave based on different transportation methods.

The three transportation methods we plan to support are:

- Walking
- Driving
- Bus

Each transportation method will have its own departure
countdown since the travel times will be different.

With a minimum of three users, the system will need
to maintain at least nine individual countdowns.

$$
N_{\mathrm{countdowns}} = 3 \times 3 = 9
$$

*Equation (5)*

### System Architecture

We divided our project into several subsystems to make
the design and implementation more manageable.

| Subsystem | Function |
|---|---|
| Power | Supply power to the PCB and RGB matrices |
| Central Control | Process data and manage the system |
| Display | Display events, countdowns, and alerts |
| Key Detection | Detect whether users' keys are present |
| Audio | Provide audible departure alerts |
| Communication | Retrieve calendar and travel data and send notifications |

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

These are the initial design targets that we will use
when developing our verification procedures.

The accuracy of the key detection subsystem can be
calculated using:

$$
Accuracy = \frac{N_{\mathrm{correct}}}{N_{\mathrm{total}}} \times 100\%
$$

*Equation (6)*

### Hardware Considerations

One of the main things we need to account for is the
difference in operating voltages between the RGB matrices
and the microcontroller.

The matrices require a 5V power supply, while the
microcontroller operates at 3.3V. We will need to research
voltage regulators and logic level buffers to make sure
the components can communicate properly.

We also need to make sure the power supply can provide
enough current to both RGB matrices without affecting
the operation of the microcontroller.

### Next Steps

- Select a specific ESP32 microcontroller.
- Research the HUB75 interface for the RGB matrices.
- Determine the current and voltage requirements.
- Research voltage regulators and logic level buffers.
- Begin developing the PCB schematic in KiCad.
- Develop more detailed subsystem requirements.


---

## September 14, 2026 - PCB Assembly

### Objective

Begin assembling the PCB and determine how to test the
board before connecting the external components.

### Work Completed

I received the PCB and started soldering components onto
the board.

The PCB will serve as the main connection between the
microcontroller and the other subsystems in our project.

While assembling the PCB, I need to account for:

- Component orientation and pin numbering.
- Alignment between components and their footprints.
- Solder bridges between adjacent pins.
- Power and ground connections.
- Connections between the PCB and external peripherals.

### Power Distribution

Our system requires two different operating voltages:

- 5V for the RGB LED matrices.
- 3.3V for the ESP32 and associated circuitry.

The voltage regulator will convert the 5V input to 3.3V
for the microcontroller.

The acceptable voltage range can be calculated using:

$$
V_{\mathrm{min}} = V_{\mathrm{nominal}}(1 - tolerance)
$$

*Equation (7)*

$$
V_{\mathrm{max}} = V_{\mathrm{nominal}}(1 + tolerance)
$$

*Equation (8)*

For the 5V rail with a tolerance of 5%:

$$
V_{\mathrm{min}} = 5(0.95) = 4.75V
$$

$$
V_{\mathrm{max}} = 5(1.05) = 5.25V
$$

For the 3.3V rail with a tolerance of 3%:

$$
V_{\mathrm{min}} = 3.3(0.97) = 3.201V
$$

$$
V_{\mathrm{max}} = 3.3(1.03) = 3.399V
$$

| Power Rail | Nominal | Minimum | Maximum |
|---|---|---|---|
| 5V | 5.0V | 4.75V | 5.25V |
| 3.3V | 3.3V | 3.201V | 3.399V |

### PCB Verification Plan

Before connecting the RGB matrices, I want to verify
that the PCB is receiving and distributing power correctly.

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

Testing the PCB independently will make it easier to
identify hardware issues before integrating the other
subsystems.

### Next Steps

- Continue inspecting the PCB.
- Verify the power supply and voltage regulator.
- Test communication with the ESP32.
- Review the PCB layout and connections.
- Begin testing individual peripherals.


---

## September 26, 2026 - PCB Layout and Component Placement

### Objective

Develop the PCB layout in KiCad and determine how to
organize the components before routing the connections.

### PCB Development

Our PCB needs to connect the microcontroller to the
display, key detection, audio, and power subsystems.

Some of the main considerations for the PCB layout are:

- Keeping power connections separate from sensitive signals.
- Placing decoupling capacitors close to the corresponding ICs.
- Making external connectors easily accessible.
- Minimizing the length of important signal connections.
- Providing a common ground between the different subsystems.
- Leaving enough space between components for soldering.

### Component Placement

The PCB design includes components for the following functions:

| Circuit | Purpose |
|---|---|
| Microcontroller | Process data and control peripherals |
| Voltage regulator | Convert 5V to 3.3V |
| Logic level buffers | Interface with the RGB matrices |
| Display connectors | Connect the HUB75 signals |
| USB interface | Program the microcontroller |
| Sensor connections | Receive input from the key hooks |
| Capacitors | Stabilize the power supply |
| Resistors | Provide pull-up, pull-down, and current limiting functions |

### KiCad Design Progress

The following PCB backups were saved during the layout
process.

| Backup Time | Footprints | Routed Segments | Vias |
|---|---:|---:|---:|
| 11:26 AM | 57 | 0 | 0 |
| 11:36 AM | 57 | 0 | 0 |
| 11:47 AM | 57 | 0 | 0 |

At this stage, the board contains 57 footprints.
Routing has not been completed in these PCB versions.

The next step is to connect the components according
to the schematic while accounting for trace width,
clearance, and power distribution.

### Routing Considerations

The power traces need to be able to handle the expected
current without causing excessive voltage drops.

The resistance of a copper trace can be calculated using:

$$
R = \rho \frac{L}{wt}
$$

*Equation (9)*

Where:

- rho = resistivity of copper
- L = trace length
- w = trace width
- t = copper thickness

The voltage drop across the trace is:

$$
V_{\mathrm{drop}} = IR
$$

*Equation (10)*

Increasing the trace width reduces resistance and voltage
drop. This is especially important for the power connections.

### Next Steps

- Begin routing the PCB connections.
- Determine appropriate trace widths for power and signals.
- Review the component footprints against their datasheets.
- Check for clearance issues.
- Run the KiCad design rule checker after routing.


---

## September 28, 2026 - PCB Routing

### Objective

Continue developing the PCB layout and route the connections
between the microcontroller and the other components.

### Work Completed

We continued working on the PCB layout in KiCad. Now that
the components have been placed, we need to route the
connections based on the schematic.

Some of the main connections on the PCB include:

- 5V input and power distribution.
- 3.3V regulator output to the microcontroller.
- GPIO connections to the logic level buffers.
- Connections between the buffers and HUB75 connectors.
- USB data connections for programming the ESP32.
- Key detection inputs.
- Audio control signals.
- Ground connections.

### PCB Routing Progress

Five PCB backups were saved throughout the routing process.
The first and last backups show the following progress:

| Parameter | First Backup | Last Backup |
|---|---:|---:|
| Footprints | 57 | 57 |
| Routed segments | 267 | 758 |
| Vias | 64 | 171 |

The number of routed segments increased by:

$$
\Delta N_{\mathrm{segments}} = 758 - 267 = 491
$$

*Equation (11): Change in routed segments*

The number of vias increased by:

$$
\Delta N_{\mathrm{vias}} = 171 - 64 = 107
$$

*Equation (12): Change in vias*

The number of components remained the same throughout
these revisions.

These counts show the progress of the PCB routing but
do not necessarily indicate that every connection has
been completed correctly.

### Routing Considerations

One of the challenges with routing the PCB is fitting
all of the connections between the microcontroller and
the external components without overlapping traces.

Using vias allows traces to transition between copper
layers when connections cannot be routed on the same layer.

Some things to consider while routing:

- Avoid unnecessary vias when possible.
- Keep power traces sufficiently wide.
- Keep decoupling capacitors close to the IC power pins.
- Maintain appropriate clearance between traces.
- Keep USB data traces close together.
- Maintain a common ground between the subsystems.
- Keep signal connections as short as reasonably possible.

The RGB matrices will receive power directly from the
external power supply rather than drawing their full
operating current through the microcontroller PCB.

### Verification Plan

Once routing is complete, we need to use the KiCad
Design Rules Checker (DRC) to check for:

- Unconnected nets.
- Copper clearance violations.
- Shorted connections.
- Incorrect trace widths.
- Footprint and pad connection issues.

We also need to compare the final PCB layout against
the schematic before submitting it for manufacturing.

### Next Steps

- Review the remaining PCB connections.
- Continue refining the routing.
- Verify power and ground connections.
- Review component footprints.
- Check manufacturing constraints.
- Run DRC on the completed layout.


---

## September 29, 2026 - PCB Refinement and Interface Research

### Objective

Review the progress of the PCB layout and research the
software interfaces needed for calendar integration and
RGB matrix control.

### PCB Refinement

The PCB layout continued to be refined following the
previous routing work.

Four PCB backups from this date contain the following
routing statistics:

| Parameter | September 28 | September 29 |
|---|---:|---:|
| Footprints | 57 | 57 |
| Routed segments | 758 | 773 |
| Vias | 171 | 173 |

The increase in routed segments was:

$$
\Delta N_{\mathrm{segments}} = 773 - 758 = 15
$$

*Equation (13): Additional routed segments*

The increase in vias was:

$$
\Delta N_{\mathrm{vias}} = 173 - 171 = 2
$$

*Equation (14): Additional vias*

The routing statistics show smaller changes compared
to the previous PCB revisions.

### Google Calendar API Research

I researched the Google Calendar Events API to determine
how we can retrieve upcoming events for each user.

The information we need from each calendar event includes:

- Event name
- Event start time
- Event location

The event start time and location will be used to
calculate when the user needs to leave.

We also need to account for events that do not have a
location or have missing information.

The ESP32 will need an internet connection to retrieve
calendar information and update the displayed events.

### RGB Matrix Library Research

I researched the ESP32-HUB75-MatrixPanel-DMA library
to determine how we can control the RGB LED matrices
using the ESP32.

The HUB75 interface uses several types of signals:

| Signal | Function |
|---|---|
| R1, G1, B1 | RGB data for the upper portion of the panel |
| R2, G2, B2 | RGB data for the lower portion of the panel |
| A, B, C, D, E | Row addressing |
| CLK | Clock signal |
| LAT | Latch signal |
| OE | Output enable |
| GND | Common ground |

The RGB matrices require continuous refreshing to
maintain the displayed image.

The library uses Direct Memory Access (DMA), which
allows the display data to be transferred without
requiring the processor to manually control every
individual signal transition.

This is useful for our project because the ESP32 also
needs to retrieve calendar data, calculate countdowns,
monitor key sensors, and control alerts.

### Potential Challenges

- Assigning GPIO pins for all required peripherals.
- Interfacing 3.3V microcontroller signals with the
  5V RGB matrices.
- Maintaining display refresh while retrieving data.
- Handling missing calendar event information.
- Preventing network requests from delaying alerts.
- Configuring two RGB matrices as one continuous display.

### References

- [Google Calendar API - Events](https://developers.google.com/workspace/calendar/api/v3/reference/events)
- [ESP32 HUB75 MatrixPanel DMA Library](https://github.com/mrcodetastic/ESP32-HUB75-MatrixPanel-DMA)

### Next Steps

- Determine the GPIO assignments for the RGB matrices.
- Research logic level buffers for the HUB75 signals.
- Determine how to retrieve and process calendar events.
- Establish departure calculation and alert timing requirements.
- Develop the firmware structure for the ESP32.


---

## September 30, 2026 - Physical Design and Audio Subsystem

### Objective

Develop the physical appearance of the Household Smart
Scheduler and refine the key detection and audio subsystems.

### Physical Design

We want the final product to be a wall-mounted board
that household members can place near their front door.

The physical design will consist of:

- Two adjacent 64x64 RGB LED matrices.
- Six individual key hooks.
- Status LEDs associated with the key hooks.
- A speaker for departure alerts.
- A custom PCB to control the system.
- An enclosure to hold the electronics and wiring.

Each user will have their own section on the display
and a corresponding key hook below the display.

Although our minimum requirement is to support three
users, we want the physical design to accommodate up
to six users.

![Physical Appearance Concept](visuals/figure01_physical_design.png)

*Figure 1: Physical appearance concept for the Household Smart Scheduler.*

### Display Layout

With six possible user sections, the available horizontal
space for each user is approximately:

$$
W_{\mathrm{user}} = \frac{128}{6} \approx 21.33
$$

*Equation (15): Available display width per user in pixels*

We will allocate approximately 20 pixels to each user
when all six user positions are active. The remaining
pixels can be used for spacing and separating the
individual sections.

Each section will contain the user's initial and
countdowns for bus, car, and walking.

### Display Color States

Each user will have an assigned color during normal
operation. Yellow and red will be reserved for
departure warnings.

| State | Display Color | Description |
|---|---|---|
| Normal | Assigned user color | Departure time is not approaching |
| Warning | Yellow | Departure time is approaching |
| Leave Now | Red | User has reached their departure time |

### Key Hook Mechanism

We are planning to use spring-loaded key hooks with
mechanical switches to detect whether keys are present.

When keys are placed on a hook, their weight will cause
the hook mechanism to move and change the state of
the corresponding switch.

When the keys are removed, the spring will return the
hook to its original position.

The MCP23017 I/O expander will allow the ESP32 to
monitor multiple key switches without requiring a
separate microcontroller GPIO pin for every input.

Some considerations for the mechanical design include:

- The hook should support different weights of keys.
- The spring should return the hook to its original
  position when the keys are removed.
- The switch should reliably distinguish between
  key-present and key-removed states.
- Repeated use should not damage the switch or hook.
- The hook should be easy for the user to access.

### Audio Subsystem

We decided to replace the original piezo buzzer with
a speaker-based audio subsystem.

Instead of producing a single-frequency tone, the
speaker will play a stored music clip when a user
reaches their departure time.

The audio subsystem will require:

- Stored digital audio data.
- An I2S interface from the ESP32.
- A digital audio amplifier.
- A speaker.
- Firmware to control audio playback.

The ESP32 will send digital audio data to the amplifier
through the I2S interface. The amplifier will then drive
the speaker.

### Integration Considerations

One concern with adding music playback is that the
microcontroller needs to continue performing its other
tasks while the audio is playing.

The system must still be able to:

- Update the RGB matrices.
- Maintain departure countdowns.
- Monitor the key switches.
- Retrieve calendar and travel information.
- Send phone notifications.

We need to account for these simultaneous operations
when developing the firmware.

### Next Steps

- Research compatible I2S audio amplifiers and speakers.
- Determine the audio subsystem power requirements.
- Refine the spring-loaded key hook mechanism.
- Determine the placement of the PCB and speaker.
- Develop the system block diagram.
- Continue working on the design document.


---

## October 2, 2026 - System Block Diagram and Design Document

### Objective

Continue developing the design document and establish
the connections between the different subsystems of
the Household Smart Scheduler.

### System Block Diagram

We organized our design into five main subsystems:

- Power Subsystem
- Central Control Subsystem
- Display Subsystem
- Hook Detection Subsystem
- Audio Alert Subsystem

The ESP32-S3 will act as the central controller and
coordinate communication between the subsystems.

![System Block Diagram](visuals/figure02_block_diagram.png)

*Figure 2: Communication paths between the subsystems and external devices.*

### Subsystem Communication

Each subsystem requires a different method of
communication with the central controller.

| Subsystem or Device | Interface |
|---|---|
| RGB LED matrices | HUB75 |
| Key detection | I2C |
| Audio amplifier | I2S |
| Google Calendar | Wi-Fi |
| Travel time API | Wi-Fi |
| Phone notifications | Wi-Fi |
| Firmware programming | USB |

One advantage of using these different interfaces is
that we can separate the functionality of the
subsystems while controlling everything through
the ESP32.

### Power Subsystem

The power subsystem will provide a regulated 5V
supply to the system.

The RGB matrices and audio amplifier will operate
using the 5V rail. A voltage regulator will provide
3.3V to the ESP32 and low-voltage logic components.

All subsystems must share a common ground.

The electrical power consumed by a component can
be calculated using:

$$
P = VI
$$

*Equation (16): Electrical power*

The total current drawn from the power supply will
depend on the current requirements of each subsystem.

$$
I_{\mathrm{total}} = I_{\mathrm{display}} + I_{\mathrm{PCB}} + I_{\mathrm{audio}}
$$

*Equation (17): Estimated total supply current*

The RGB matrices are expected to consume the most
power, especially when displaying bright colors
across both panels.

### Central Control Subsystem

The ESP32-S3 will be responsible for:

- Establishing a Wi-Fi connection.
- Retrieving upcoming calendar events.
- Retrieving transportation travel times.
- Calculating departure times.
- Maintaining individual user states.
- Updating the RGB matrices.
- Reading key detection inputs.
- Triggering music playback.
- Sending phone notifications.

The controller needs to maintain accurate departure
countdowns even when it is communicating with
external APIs.

### Display Subsystem

The display subsystem will consist of two cascaded
64x64 RGB LED matrices.

The ESP32 will send display data through the HUB75
interface. Logic level buffers will be used between
the microcontroller and the display connections.

The display will continuously show each user's
departure countdowns and update the colors based
on their current departure state.

### Hook Detection Subsystem

The key detection subsystem will use mechanical
switches associated with the individual key hooks.

The MCP23017 I/O expander communicates with the
ESP32 through I2C and provides additional inputs
and outputs.

This will reduce the number of GPIO pins required
on the ESP32 for the key detection subsystem.

### Audio Alert Subsystem

The audio subsystem will use an I2S amplifier
connected to a speaker.

When a user reaches their departure time, the
ESP32 will initiate playback of a stored music clip.

The audio alert should occur at approximately the
same time as the visual departure alert.

### Subsystem Verification Planning

We need to develop individual verification procedures
for each subsystem before integrating the entire system.

| Subsystem | Planned Verification |
|---|---|
| Power | Measure voltage rails using a multimeter |
| Central Control | Compare calculated departure times against reference values |
| Display | Verify countdowns, colors, and display updates |
| Hook Detection | Test repeated key placement and removal |
| Audio | Measure sound level and alert timing |
| Communication | Verify API responses and phone notifications |

Testing each subsystem independently should make it
easier to determine the source of any issues that
occur during system integration.

### Next Steps

- Finalize component selection.
- Develop detailed requirements for each subsystem.
- Determine power supply capacity.
- Review GPIO assignments and communication interfaces.
- Develop quantitative verification procedures.
- Continue refining the design document.


---

## October 6, 2026 - Component Selection and Subsystem Requirements

### Objective

Refine the component selection, determine the power
requirements of the system, and develop more detailed
requirements and verification procedures.

### Component Selection

My main hardware responsibilities include selecting
PCB components, reviewing their footprints, and
making sure the components are compatible with the
ESP32 and the other subsystems.

The following components are being considered for
our system:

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

### Power Budget

The two RGB matrices will consume significantly more
current than the ESP32 and the other PCB components.

Our design target is a 5V power supply capable of
providing at least 10A.

The minimum rated power capacity is:

$$
P_{\mathrm{min}} = 5 \times 10 = 50\ \mathrm{W}
$$

*Equation (18): Minimum power supply capacity*

The RGB matrices will receive power directly from
the 5V supply. The voltage regulator will only need
to supply the components operating at 3.3V.

### Voltage Regulator Considerations

A linear voltage regulator dissipates power when
converting a higher input voltage to a lower
output voltage.

The power dissipated by the regulator is:

$$
P_{\mathrm{loss}} = (V_{\mathrm{in}} - V_{\mathrm{out}})I_{\mathrm{out}}
$$

*Equation (19): Voltage regulator power dissipation*

For example, if the regulator supplies 300mA:

$$
P_{\mathrm{loss}} = (5 - 3.3)(0.3) = 0.51\ \mathrm{W}
$$

This example shows why the current rating and thermal
characteristics of the regulator are important.

The ideal efficiency of a linear regulator, ignoring
its quiescent current, is approximately:

$$
\eta = \frac{3.3}{5} \times 100\% = 66\%
$$

*Equation (20): Approximate linear regulator efficiency*

We need to make sure the selected regulator can
handle the ESP32 current requirements, especially
during Wi-Fi communication.

### Power Subsystem Requirements

| Requirement | Acceptance Criteria |
|---|---|
| 5V supply voltage | 4.75V to 5.25V |
| 3.3V regulator output | 3.201V to 3.399V |
| Supply current | Below rated continuous current |
| Ground connections | Electrical continuity |
| Transient operation | Both rails remain within tolerance |
| Component temperature | Below manufacturer-rated limits |

### Updated High-Level Requirements

We are developing more specific timing requirements
for the system so that we can quantitatively verify
its performance.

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

The controller will calculate and store departure
timestamps locally.

This is important because Wi-Fi communication and
external API requests may introduce delays that
could affect when an alert is triggered.

The departure transition timing error can be
calculated using:

$$
e_t = |t_{\mathrm{actual}} - t_{\mathrm{departure}}|
$$

*Equation (21): Departure transition timing error*

The difference between the visual and audio alert
start times can be calculated using:

$$
e_{\mathrm{sync}} = |t_{\mathrm{visual}} - t_{\mathrm{audio}}|
$$

*Equation (22): Visual and audio synchronization error*

Both timing errors should be no greater than 100ms.

### Quantitative Verification Plan

| Test | Equipment or Method | Acceptance Criteria |
|---|---|---|
| 5V rail | Digital multimeter | 4.75-5.25V |
| 3.3V rail | Digital multimeter | 3.201-3.399V |
| Ground continuity | Digital multimeter | Continuous ground connections |
| Maximum current | Current meter | Below supply rating |
| Voltage transients | Oscilloscope | Rails remain within tolerance |
| Thermal performance | Thermometer | Below component temperature ratings |
| Key detection | 100 controlled trials | At least 90 correct |
| Countdown accuracy | Known event and travel times | Error within 60 seconds |
| Alert timing | Timestamp or oscilloscope comparison | Error within 100ms |
| Speaker volume | Sound level meter at 1m | 65-85 dBA |

For the power subsystem, we plan to measure the
voltage rails under several operating conditions:

- Idle operation.
- Normal display operation.
- Active Wi-Fi communication.
- Maximum intended display brightness.
- Audio playback.
- Simultaneous subsystem operation.

We also plan to monitor maximum system current for
at least five minutes, perform at least 20 transient
load transitions, and monitor component temperatures
at five-minute intervals over 30 minutes.

### Next Steps

- Review component datasheets.
- Confirm PCB footprint compatibility.
- Verify voltage regulator current and thermal ratings.
- Finalize the PCB component list.
- Continue reviewing the schematic and PCB layout.
- Prepare for hardware and firmware integration.


---

## October 8, 2026 - PCB Component Compatibility and BOM Review

### Objective

Review the PCB footprints and bill of materials to
make sure the components we purchase are compatible
with our PCB.

### Work Completed

I spent time reviewing the PCB schematic, component
footprints, datasheets, and available parts.

One issue I encountered was that some of the components
we originally considered had the correct functionality
but did not have the correct physical package.

Even if two components perform the same function,
they cannot necessarily be used interchangeably on
the PCB.

I reviewed the following information for each component:

- Manufacturer part number.
- Operating voltage.
- Package dimensions.
- Number of pins.
- Pin spacing.
- Pin assignments.
- PCB footprint.
- Availability from suppliers.

### Logic Level Buffer Compatibility

The PCB uses two 74AHCT244 logic level buffers,
designated U4 and U5.

These buffers are responsible for interfacing the
3.3V ESP32 signals with the 5V RGB matrix signals.

The PCB footprint for these components is:

`SOIC-20W_7.5x12.8mm_P1.27mm`

One of the components I initially considered was
the SN74HCT244QPWRG4Q1. However, this component uses
a TSSOP-20 package, which does not match our PCB.

| Parameter | Required Footprint | Incorrect Component |
|---|---|---|
| Package | SOIC-20W | TSSOP-20 |
| Pin count | 20 | 20 |
| Pin pitch | 1.27mm | 0.65mm |
| Compatibility | Compatible | Incompatible |

The difference in pin pitch is:

$$
\Delta p = 1.27 - 0.65 = 0.62\ \mathrm{mm}
$$

*Equation (23): Difference in component pin pitch*

Although both components have 20 pins, the difference
in spacing prevents the TSSOP component from being
properly soldered onto the SOIC footprint.

I identified the Nexperia 74AHCT244D,118 as a
replacement candidate with the appropriate package.

### Voltage Regulator Compatibility

Another issue I encountered was determining which
voltage regulator would fit our PCB.

The design document originally referenced an AP2112K
3.3V regulator. However, the PCB layout specifies
an LM3940-3.3 regulator with a TO-220 footprint.

I also considered the LD1117S33CTR, but this component
uses a SOT-223 package and is not a direct replacement
for the TO-220 footprint.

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

The schematic symbol references an L7805, while the
component value specifies LM3940-3.3.

This is something we need to account for when reviewing
the schematic and purchasing the regulator.

I identified the LM3940IT-3.3/NOPB as a candidate
that matches the required package and output voltage.

### Regulator Capacitor Requirements

The PCB includes a 33uF output capacitor at C13.

The output capacitor is important for maintaining
the stability of the voltage regulator.

In addition to capacitance, I need to verify the
equivalent series resistance (ESR) requirements
specified in the regulator datasheet.

A capacitor with the correct capacitance may still
be unsuitable if its ESR is outside the regulator's
required operating range.

### USB Protection

The PCB includes a TVS protection component at U2.

The selected component is the Wurth Elektronik
82400102, which uses a SOT-23-6 package.

This component provides electrostatic discharge
protection for the USB interface.

The USB interface includes the following signals:

- USB D+
- USB D-
- USB VBUS
- Ground

This protection is important because the USB port
will be repeatedly connected and disconnected
during firmware development.

### Updated Component List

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

The MCP23017 I/O expander also needs to match the
SOIC-28W footprint specified on the PCB.

### Component Verification

| Component | Compatibility Review |
|---|---|
| TSSOP-20 logic buffer | Incorrect footprint |
| SOIC-20W logic buffer | Matches required footprint |
| AP2112K regulator | Incorrect footprint |
| LD1117S33CTR regulator | Incorrect footprint |
| LM3940IT-3.3 regulator | Matches required footprint |
| MAX98357AETE+T | Matches TQFN-16 footprint |
| USB protection component | Matches SOT-23-6 footprint |

Matching the footprint is only one part of verifying
component compatibility. We also need to make sure
the electrical characteristics and pin assignments
match the circuit.

### Lessons Learned

This process helped me understand the importance of
checking the exact manufacturer part number rather
than only searching for the component name.

Components with similar names and electrical
functions can have different packages, pin
assignments, and supporting circuit requirements.

Checking these details before purchasing components
will help prevent assembly issues and reduce the
need to reorder parts.

### Next Steps

- Finalize the component purchase list.
- Verify the regulator capacitor and ESR requirements.
- Review the MAX98357A amplifier circuit.
- Confirm all component pin assignments.
- Review USB-C programming connections.
- Continue preparing for PCB testing.


---

## October 29, 2026 - ESP32 Firmware and RGB Display Development

### Objective

Develop the initial firmware for controlling the RGB
LED matrices and displaying scheduling information
for multiple users.

### ESP32 Development Environment

I am using the Arduino IDE to develop firmware for
the ESP32-S3.

The development environment requires:

- ESP32 board support package.
- ESP32-S3 Dev Module board configuration.
- ESP32-HUB75-MatrixPanel-I2S-DMA library.
- USB connection for programming.
- Serial Monitor for debugging.

The Serial Monitor will be useful for checking
initialization messages, scheduling information,
state transitions, and potential errors.

### RGB Matrix Configuration

I worked on configuring the display library to support
two cascaded 64x64 RGB LED matrices.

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

The goal is to treat both panels as one continuous
display instead of controlling each panel separately.

The display library handles the continuous refreshing
of the panels using DMA.

### GPIO Configuration

The firmware needs to assign GPIO pins to the
following HUB75 signals:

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

*Equation (24): Number of HUB75 control signals*

The GPIO assignments in the firmware must match the
physical connections on the PCB.

Incorrect GPIO assignments could result in incorrect
colors, distorted images, flickering, or no display
output.

### Display Layout Development

I started developing the display layout to organize
each user's scheduling information into a separate
region.

Each user region needs to contain:

- User initial or identifier.
- Bus departure countdown.
- Driving departure countdown.
- Walking departure countdown.
- Visual departure warnings.

Since the combined display resolution is only
128x64 pixels, I need to carefully consider the
font size and positioning of the text.

The display code should calculate the starting
horizontal position of each user region based on
the user's index.

$$
x_i = iW_{\mathrm{user}}
$$

*Equation (25): Horizontal starting position of user region i*

For example, using 21-pixel-wide user regions:

| User Index | Starting X Coordinate |
|---:|---:|
| 0 | 0 |
| 1 | 21 |
| 2 | 42 |
| 3 | 63 |
| 4 | 84 |
| 5 | 105 |

These coordinates are an initial layout calculation.
The final positions may need to be adjusted after
testing the physical display.

### Firmware Organization

I want to separate the display functionality into
individual functions so that the code is easier to
debug and modify.

The main display functions will handle:

| Functionality | Description |
|---|---|
| Initialization | Configure and initialize the matrices |
| User rendering | Draw information for an individual user |
| Countdown rendering | Display remaining departure times |
| Color selection | Determine colors based on scheduling state |
| Display update | Refresh the information for all active users |

Separating these functions will also make it easier
to test individual parts of the display code without
requiring the entire scheduling system to be working.

### Scheduling State Machine

The display needs to respond to the scheduling state
of each user independently.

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

*Equation (26): Normal state condition*

The APPROACHING state occurs when:

$$
0 < t_{\mathrm{remaining}} \leq t_{\mathrm{warning}}
$$

*Equation (27): Approaching state condition*

The departure alert becomes eligible when:

$$
t_{\mathrm{remaining}} \leq 0
$$

*Equation (28): Departure alert condition*

The firmware will need to distinguish the initial
LEAVE_NOW transition from the subsequent LATE state
to prevent repeatedly triggering the same alert.

### RGB Color Representation

The display library supports RGB565 color values.

RGB565 represents each color using 16 bits:

- 5 bits for red.
- 6 bits for green.
- 5 bits for blue.

The total number of possible color values is:

$$
N_{\mathrm{colors}} = 2^{16} = 65536
$$

*Equation (29): Number of RGB565 color values*

I plan to use the library's color565() function to
convert RGB values into the appropriate display format.

| Color | Red | Green | Blue |
|---|---:|---:|---:|
| Red | 255 | 0 | 0 |
| Yellow | 255 | 255 | 0 |
| Green | 0 | 255 | 0 |
| Blue | 0 | 0 | 255 |
| White | 255 | 255 | 255 |
| Black | 0 | 0 | 0 |

### Initial Display Verification Plan

Before testing the complete scheduling interface,
I want to verify the basic display functionality.

| Test | Expected Result |
|---|---|
| Matrix initialization | Both panels initialize successfully |
| Solid red pattern | All selected pixels appear red |
| Solid green pattern | All selected pixels appear green |
| Solid blue pattern | All selected pixels appear blue |
| Text rendering | Characters appear correctly |
| Two-panel rendering | Information appears across both panels |
| Multiple users | Each user has an independent region |
| State transitions | Correct warning colors appear |
| Continuous operation | No noticeable flickering or resets |

These tests will help distinguish hardware connection
issues from problems in the scheduling and display code.

### Current Progress

The initial display firmware is being developed, but
the physical RGB matrices still need to be tested.

I need to verify the power connections and GPIO
assignments before determining whether the display
code works correctly on the hardware.

### Next Steps

- Complete the initial display functions.
- Confirm the ESP32 GPIO assignments against the PCB.
- Test firmware uploads through USB.
- Verify power delivery to both RGB matrices.
- Run basic solid-color and text display programs.
- Debug the display layout on the physical panels.
- Integrate the scheduling state machine with the display.


---

## November 1, 2026 - PCB Power-On Testing and ESP32 Verification

### Objective

Verify that the assembled PCB receives power correctly
and confirm that the ESP32-S3 can be programmed and
operated on our custom board.

### PCB Inspection

After soldering the components onto the PCB, I inspected
the board for potential assembly issues.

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

### Initial Power-On Testing

We connected power to the PCB and confirmed that the
ESP32 was functioning.

This was an important step because it demonstrated
that the assembled PCB could support the operation
of the microcontroller.

We used a digital multimeter to verify the voltage
at the relevant power connections.

The acceptable voltage ranges were calculated in
Equations (7) and (8).

### Power Verification Results

| Test | Acceptance Criteria | Status |
|---|---|---|
| 5V supply | 4.75V to 5.25V | Confirmed |
| 3.3V supply | 3.201V to 3.399V | Confirmed |
| PCB power-on | Board receives power | Passed |
| ESP32 operation | Microcontroller functions | Passed |
| RGB matrix power | Panels receive appropriate power | In progress |
| Audio subsystem power | Amplifier receives appropriate power | Pending |

The initial voltage checks confirmed that the PCB
could be powered and the ESP32 could operate.

The individual multimeter readings are unavailable,
but the initial rail verification status is documented
in my individual progress report.

Additional power testing is still required when
both RGB matrices and the speaker are operating
simultaneously.

### Voltage Error Calculations

The percentage deviation from the nominal voltage
can be calculated using:

$$
e_V = \frac{|V_{\mathrm{measured}} - V_{\mathrm{nominal}}|}{V_{\mathrm{nominal}}} \times 100\%
$$

*Equation (30): Percentage voltage deviation*

The maximum allowable deviation for the 5V rail is 5%.

The maximum allowable deviation for the 3.3V rail is 3%.

These limits will also be used during the remaining
power subsystem verification tests.

### ESP32 Programming

I configured the Arduino IDE to communicate with
the ESP32-S3 on our PCB.

The board configuration is:

| Setting | Configuration |
|---|---|
| Development environment | Arduino IDE |
| Board | ESP32-S3 Dev Module |
| Programming interface | USB |
| Debugging interface | Serial Monitor |

I successfully uploaded firmware to the ESP32 and
confirmed that the microcontroller was functioning.

This verifies that the PCB can support firmware
development and debugging.

### ESP32 Verification Results

| Test | Expected Result | Status |
|---|---|---|
| USB communication | ESP32 recognized by computer | Passed |
| Firmware upload | Program uploads successfully | Passed |
| Firmware execution | ESP32 executes uploaded program | Passed |
| Serial communication | Debugging information accessible | Confirmed |
| Display initialization | RGB matrices produce output | Pending |
| Audio playback | Speaker produces music | Pending |

### RGB Matrix Integration

Although the ESP32 is functioning, the RGB matrices
are not displaying the intended output yet.

I need to determine whether the issue is related to:

- Power delivery to the matrices.
- HUB75 ribbon cable connections.
- GPIO assignments.
- Logic level buffers.
- Display library configuration.
- Panel initialization.

I want to start with a simple display program rather
than immediately running the complete scheduling code.

Testing a solid color or basic text will help isolate
the problem and determine whether the issue is related
to hardware or software.

### Audio Subsystem Progress

The speaker is also not producing the intended audio
output yet.

Our audio subsystem uses a MAX98357A I2S amplifier
and an Adafruit 3968 speaker.

Amanda is responsible for integrating the audio and
notification functionality into the firmware, while
I am helping with troubleshooting and integration.

We need to get basic audio playback working before
testing the synchronization between the display and
speaker.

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

### Lessons Learned

Testing the PCB and microcontroller independently
before connecting all of the external components
makes it easier to isolate problems.

Since the ESP32 can be programmed successfully,
I can focus more specifically on the connections,
power requirements, and configuration of the
external peripherals.

### Next Steps

- Verify power delivery directly at the RGB matrices.
- Check the HUB75 ribbon cable orientation.
- Confirm GPIO assignments against the PCB schematic.
- Test the matrices using a basic solid-color program.
- Assist with troubleshooting the I2S audio subsystem.
- Continue developing and testing the scheduling firmware.


---

## November 2, 2026 - Individual Progress Report and Verification Planning

### Objective

Document my individual contributions to the project,
evaluate the current progress of each subsystem, and
identify the remaining implementation and verification
tasks.

### Individual Contributions

My main responsibilities throughout the project have
included:

- PCB component selection and purchasing.
- Reviewing component footprints and pin assignments.
- PCB soldering and assembly.
- Initial PCB power verification.
- ESP32-S3 configuration and programming.
- RGB matrix library configuration.
- Multi-user display layout development.
- Countdown rendering.
- Scheduling state machine implementation.
- Supporting audio troubleshooting and system integration.

The PCB and ESP32 are functioning, but the RGB matrices
and speaker still require troubleshooting.

### Team Responsibilities

| Team Member | Main Responsibilities |
|---|---|
| Shailee | PCB assembly, component selection, ESP32 configuration, RGB display firmware |
| Amanda | Audio alerts, text notifications, scheduling firmware integration |
| Maddy | Physical audio circuitry, 3D-printed hooks, frame brackets |

All three of us will work together on final assembly
and system-level verification.

### RGB Display Verification

Once the RGB matrices are functioning, I need to
verify that the display code produces the expected
output.

The first step will be testing basic colors and text.
After confirming basic functionality, I will test
the complete multi-user scheduling interface.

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

### Countdown Update Verification

One of our requirements is that the displayed
countdowns update at least once every 60 seconds.

The time between consecutive display updates can
be calculated using:

$$
\Delta t = t_{i+1} - t_i
$$

*Equation (31): Time between consecutive display updates*

The requirement is satisfied when:

$$
\Delta t \leq 60\ \mathrm{s}
$$

*Equation (32): Maximum allowable countdown update interval*

I plan to observe several consecutive countdown
changes and compare the update intervals against
this requirement.

### Departure Calculation Verification

To test the scheduling logic, I can use known event
times, travel times, and preparation buffers.

The calculated departure times can then be compared
against manually calculated reference values.

The departure calculation error is:

$$
e_T = |T_{\mathrm{calculated}} - T_{\mathrm{reference}}|
$$

*Equation (33): Departure calculation error*

The acceptable calculation error is:

$$
e_T \leq 60\ \mathrm{s}
$$

*Equation (34): Maximum allowable departure calculation error*

The following values can be used as controlled
test inputs.

| User | Event Time | Travel Time | Buffer | Expected Departure |
|---|---|---|---|---|
| A | 2:00 PM | 20 min | 5 min | 1:35 PM |
| B | 3:30 PM | 15 min | 5 min | 3:10 PM |
| C | 5:00 PM | 30 min | 10 min | 4:20 PM |

These reference values will allow us to test whether
the firmware correctly maintains separate scheduling
information for multiple users.

### Audio Verification Planning

The audio subsystem needs to produce a noticeable
music alert when the controller enters LEAVE_NOW.

The speaker output must be between 65 dBA and
85 dBA when measured at a distance of 1 meter.

The acceptable sound level range is:

$$
65 \leq L_A \leq 85\ \mathrm{dBA}
$$

*Equation (35): Acceptable speaker sound level*

We also need to verify that the visual and audio
alerts begin within 100ms of the state transition
and within 100ms of each other.

These tests will be performed after basic speaker
playback is functioning.

### Remaining Integration Tasks

| Task | Current Status |
|---|---|
| PCB assembly | Completed |
| Initial power verification | Completed |
| ESP32 programming | Functional |
| RGB display firmware | Initial implementation completed |
| RGB matrix hardware | Troubleshooting required |
| Audio playback | Troubleshooting required |
| Key detection integration | Verification pending |
| Phone notification integration | Verification pending |
| Physical enclosure | In progress |
| Complete system verification | Pending |

### Ethical and Safety Considerations

While developing the scheduler, we need to consider
electrical safety, reliability, privacy, and
accessibility.

Electrical safety is especially relevant to my
responsibilities because incorrect voltage levels
or wiring could damage the PCB and connected
components.

We need to verify that the 5V and 3.3V power rails
remain within their specified ranges during
operation.

Reliability is also important because users may
depend on the displayed countdowns to determine
when they need to leave for an event.

Incorrect or outdated scheduling information could
cause users to miss appointments or arrive late.

Since our system accesses personal calendar
information, we should only retrieve the information
necessary for calculating departure times.

API keys, Wi-Fi credentials, and personal calendar
URLs should not be exposed in publicly accessible
source code.

The speaker should also operate within the specified
sound level range to avoid unnecessarily loud or
disruptive alerts.

### Next Steps

- Troubleshoot the RGB matrix power connections.
- Verify the HUB75 cable orientation and GPIO mapping.
- Test basic display output.
- Verify the multi-user display layout.
- Assist Amanda with audio troubleshooting.
- Integrate the key detection and notification systems.
- Perform quantitative system-level verification.


---

## November 8, 2026 - Google Calendar Integration and Firmware Debugging

### Objective

Test the scheduling firmware with multiple users,
integrate Google Calendar information, and troubleshoot
issues with retrieving departure timestamps.

### Scheduling Firmware Development

I worked on testing the scheduling logic independently
of the physical RGB matrices.

The firmware needs to maintain three separate departure
countdowns for each user:

- Walking
- Driving
- Bus

Each transportation method needs its own departure
timestamp and scheduling state.

With three users, the firmware maintains nine independent
countdowns.

### Simulated Scheduling Test

I used an ESP32-C6 to test the scheduling logic before
integrating it with the ESP32-S3 on our custom PCB.

The purpose of this test was to verify the software
independently of the display hardware.

The scheduling states were represented using the
following numerical values:

| State | Value |
|---|---:|
| NORMAL | 1 |
| APPROACHING | 2 |
| LEAVE_NOW | 3 |
| LATE | 4 |

I monitored the countdown values and state transitions
using the Serial Monitor.

The simulated test showed that all nine countdowns
could operate independently.

I also observed a countdown reaching -60 seconds
and confirmed that the corresponding transition
was detected once.

This is important because we do not want the same
departure alert to repeatedly trigger every time
the main loop executes.

### Simulated Test Results

| Test | Expected Result | Observed Result |
|---|---|---|
| Three-user scheduling | Three independent users | Passed |
| Transportation countdowns | Nine independent countdowns | Passed |
| Scheduling states | Correct state progression | Passed |
| Negative countdown | Continue tracking late departure | Observed |
| Repeated state transition | Detect transition once | Passed |

These tests verify the simulated scheduling logic.
They do not verify the timing or visual output of
the physical RGB matrices.

### Google Calendar Integration

The next step was connecting the scheduling firmware
to actual calendar information.

The system uses an HTTP request to retrieve scheduling
information from a Google Apps Script endpoint.

The response needs to contain information about the
user's upcoming event and calculated departure times.

The ESP32 needs to parse this response and store
the departure timestamps locally.

Storing these timestamps locally allows the countdowns
to continue without requiring a new HTTP request
every second.

### Initial HTTP Request Results

During integration, I observed different HTTP responses
for the three users.

| User | HTTP Status | Event Found |
|---|---:|---|
| A | 200 | False |
| B | 403 | Not available |
| C | 200 | False |

An HTTP 200 response indicates that the request was
successfully processed, but it does not necessarily
mean that valid calendar information was returned.

An HTTP 403 response indicates that access to the
requested resource was forbidden.

For User B, I need to review the calendar permissions
and Apps Script deployment settings.

For Users A and C, I need to determine whether there
are upcoming events that meet the script's search
criteria.

### JSON Parsing Issue

Another issue I encountered was that the ESP32
continued displaying the NO_EVENT state even when
scheduling information was returned.

The Google Apps Script response for User A contained
a field named:

`leaveEpoch`

However, the ESP32 firmware expected three separate
departure timestamp fields:

- walkingLeaveEpoch
- drivingLeaveEpoch
- busLeaveEpoch

Because the expected fields were missing, the firmware
could not retrieve the individual departure timestamps.

This prevented the countdowns from being initialized
correctly.

### Debugging the JSON Interface

The Apps Script response and ESP32 firmware need
to use consistent field names.

The intended response structure should contain
separate departure timestamps for each transportation
method.

Example response structure:

```json
{
  "eventFound": true,
  "walkingLeaveEpoch": 1794166500,
  "drivingLeaveEpoch": 1794167400,
  "busLeaveEpoch": 1794166800
}
```

These timestamps are example values used to illustrate
the required JSON structure.

The firmware should check whether each field exists
before attempting to calculate a countdown.

If a field is missing or invalid, the firmware should
handle that transportation method appropriately
instead of using an incorrect departure timestamp.

### Epoch Timestamp Calculations

Using epoch timestamps makes it easier to calculate
the remaining time until departure.

The remaining time in seconds is:

$$
t_{\mathrm{remaining}} = t_{\mathrm{leaveEpoch}} - t_{\mathrm{currentEpoch}}
$$

*Equation (36): Remaining time using epoch timestamps*

The remaining time can be converted to minutes using:

$$
t_{\mathrm{minutes}} = \frac{t_{\mathrm{remaining}}}{60}
$$

*Equation (37): Conversion from seconds to minutes*

For example, if the departure timestamp is 900 seconds
ahead of the current timestamp:

$$
t_{\mathrm{minutes}} = \frac{900}{60} = 15
$$

The display should indicate that the user has
approximately 15 minutes remaining before departure.

A negative remaining time indicates that the
departure timestamp has already passed.

### Error Handling

The firmware needs to distinguish between several
different situations.

| Condition | Intended Behavior |
|---|---|
| Valid event and timestamps | Initialize countdowns |
| No upcoming event | Display NO_EVENT |
| Missing departure timestamp | Mark affected countdown unavailable |
| HTTP 403 | Report access or permission error |
| Failed network request | Report connection error |
| Negative remaining time | Process departure or late state |

Adding error handling will make it easier to identify
whether a problem originates from the calendar,
network connection, JSON response, or scheduling code.

### Lessons Learned

A successful HTTP request does not guarantee that
the returned data is usable.

The Apps Script and ESP32 firmware need to agree on
the structure and naming of the returned information.

Testing the scheduling logic separately from the
API integration helped narrow down the problem.

Since the simulated countdowns were functioning,
I could focus on debugging the calendar response
and JSON parsing instead of rewriting the entire
scheduling state machine.

### Next Steps

- Review Google Calendar access permissions.
- Check the Apps Script deployment settings.
- Standardize the JSON response field names.
- Verify all three departure timestamps.
- Test scheduling with actual calendar events.
- Integrate the countdown values with the RGB display.
- Continue troubleshooting the physical RGB matrices.


---

## November 9, 2026 - RGB Matrix Hardware Troubleshooting

### Objective

Determine why the RGB LED matrices are not displaying
the intended output and verify the power connections,
HUB75 interface, and firmware configuration.

### Hardware Setup

The display subsystem consists of:

- Two Waveshare 64x64 RGB LED matrices.
- ESP32-S3 on our custom PCB.
- Logic level buffers.
- HUB75 ribbon cables.
- External 5V power supply.

Both matrices receive power directly from the external
power supply and receive control signals from the PCB
through the HUB75 interface.

### Initial Observations

When testing the RGB matrices, I noticed that the
panels would briefly flash when resetting the ESP32.

However, the matrices were not consistently displaying
the intended colors or patterns.

I also noticed that the matrices would briefly flash
even when their dedicated power connections were
disconnected and only the HUB75 ribbon cables were
connected.

This suggests that some current may be reaching the
matrices through the HUB75 signal connections.

This behavior is not intended, since the matrices
should receive their operating power through their
dedicated 5V and ground connections.

### Power Supply Verification

I used a digital multimeter to measure the voltage
directly at the power terminals of both RGB matrices.

| Measurement Location | Measured Voltage | Expected Range |
|---|---:|---|
| Matrix 1 power terminals | Approximately 5.3V | 4.75-5.25V |
| Matrix 2 power terminals | Approximately 5.3V | 4.75-5.25V |

Both matrices are receiving power from the shared
external power supply.

The measured voltage deviation from the nominal
5V supply is:

$$
e_V = \frac{|5.3 - 5.0|}{5.0} \times 100\% = 6\%
$$

*Equation (38): Measured matrix supply voltage deviation*

Our design specifies a maximum voltage deviation
of 5%.

The measured voltage exceeds the upper limit by:

$$
V_{\mathrm{excess}} = 5.3 - 5.25 = 0.05\ \mathrm{V}
$$

*Equation (39): Voltage above the specified upper limit*

Although both matrices are receiving power, the
measured voltage is slightly outside our specified
range.

The voltage should be checked again under normal
display operation.

### HUB75 Connector Verification

I reviewed the HUB75 connections on our PCB to make
sure the firmware configuration corresponds to the
physical connector pin assignments.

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

There are 14 control signals and two ground
connections on each HUB75 connector.

I need to make sure the ESP32 GPIO assignments
match the corresponding signals on the PCB.

The HUB75 connector pin numbers should not be
confused with the ESP32 GPIO numbers.

### Ribbon Cable Connections

Another potential source of the problem is the
orientation of the HUB75 ribbon cables.

The RGB matrices have separate input and output
connectors that allow multiple panels to be cascaded.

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

Both matrices also require their own connections
to the external 5V power supply and common ground.

Connecting the ribbon cable to the wrong connector
or reversing its orientation could prevent the
matrices from receiving the intended signals.

### Solid-Color Display Testing

To isolate the problem, I tested basic solid-color
patterns instead of running the complete scheduling
interface.

The results showed that the red and green channels
were functioning, but the blue channel was not
displaying correctly.

| Requested Color | Expected Output | Observed Output | Status |
|---|---|---|---|
| Red | Red | Red | Passed |
| Green | Green | Green | Passed |
| Blue | Blue | No sustained blue output | Failed |
| Magenta | Red + Blue | Red | Failed |
| Cyan | Green + Blue | Green | Failed |

Both matrices exhibited the missing blue channel.

However, blue was visible briefly when resetting
the ESP32.

This suggests that the blue LEDs themselves are
capable of producing light, but the blue data
signals may not be reaching the matrices correctly
during normal operation.

### Color Channel Analysis

The RGB values for magenta are:

$$
RGB_{\mathrm{magenta}} = (255,0,255)
$$

*Equation (40): Expected magenta color*

Without the blue channel, the resulting color is:

$$
RGB_{\mathrm{observed}} = (255,0,0)
$$

*Equation (41): Magenta output with missing blue channel*

This corresponds to red, which matches the
observed display behavior.

Similarly, the expected RGB values for cyan are:

$$
RGB_{\mathrm{cyan}} = (0,255,255)
$$

*Equation (42): Expected cyan color*

Without the blue channel, the resulting color is:

$$
RGB_{\mathrm{observed}} = (0,255,0)
$$

*Equation (43): Cyan output with missing blue channel*

This corresponds to green, which also matches
the observed behavior.

The results indicate that the blue channel needs
further investigation.

### Potential Causes

| Potential Cause | Reason for Investigation |
|---|---|
| Incorrect B1 or B2 GPIO assignment | Blue data may be sent to the wrong pins |
| Logic level buffer issue | Blue signals may not reach the matrices |
| Solder connection issue | Blue signal connections may be interrupted |
| Ribbon cable issue | Individual data signals may not be connected |
| Incorrect library configuration | Firmware may not generate the correct signals |
| Back-powering | Current may be entering through signal connections |
| Power instability | Supply behavior may change during display operation |

These are possible causes rather than confirmed
root causes.

Since both matrices exhibit similar color issues,
I want to investigate the shared signal path before
assuming that both matrices are defective.

### Troubleshooting Procedure

My next troubleshooting steps are:

1. Disconnect power before changing connections.
2. Verify the HUB75 ribbon cable orientation.
3. Confirm the common ground connections.
4. Compare the GPIO configuration against the schematic.
5. Check continuity along the B1 and B2 signal paths.
6. Inspect the logic level buffer solder connections.
7. Test each matrix individually.
8. Repeat the solid-color tests.
9. Measure the supply voltage during display operation.

The matrices should not be intentionally operated
through power received from the HUB75 signal pins.

### Lessons Learned

Testing individual colors helped identify a more
specific problem than simply observing that the
display was not functioning correctly.

The red and green channels were functioning, while
the blue channel was missing during normal operation.

This allows me to focus on the blue data signals,
GPIO configuration, and logic level buffers instead
of troubleshooting every part of the display code
at the same time.

I also learned that measuring the correct voltage
at the power terminals does not necessarily mean
that all signal connections are functioning.

### Next Steps

- Investigate the B1 and B2 signal connections.
- Test the matrices separately.
- Review the ESP32 GPIO configuration.
- Check the logic level buffer connections.
- Investigate the unexpected reset flashes.
- Repeat the power measurements under load.
- Continue debugging the display before integrating
  the complete scheduling interface.


---

## November 10, 2026 - Matrix Flickering and Brownout Troubleshooting

### Objective

Continue troubleshooting the RGB matrices by testing
each panel independently and investigating power
instability and ESP32 brownout errors.

### Initial Observations

I continued experiencing issues with the RGB matrices
when connecting them to the PCB.

The main issues include:

- Flickering on the RGB matrices.
- Inconsistent display output.
- Matrix 2 remaining dark during some tests.
- Unexpected flashes when resetting the ESP32.
- Brownout errors on the ESP32.
- Unexpected illumination without dedicated matrix power.

Since multiple issues were occurring simultaneously,
I wanted to isolate the individual components instead
of continuing to test the complete system.

### Individual Matrix Testing

I tested the matrices separately to determine whether
both panels exhibited the same behavior.

| Test Configuration | Observed Behavior |
|---|---|
| Matrix 1 connected individually | Matrix operates |
| Matrix 2 connected individually | Flickers or remains dark |
| Both matrices disconnected | ESP32 operates without brownout |
| Matrix 2 with HUB75 connected but dedicated power disconnected | Unexpected illumination observed |

Matrix 1 was able to operate independently, while
Matrix 2 continued exhibiting inconsistent behavior.

This helped narrow down the issue to the second
matrix, its connections, or the additional load
placed on the power subsystem.

However, these observations do not confirm that
Matrix 2 is permanently damaged.

### ESP32 Brownout Errors

I encountered brownout errors while troubleshooting
the display subsystem.

A brownout occurs when the supply voltage drops
below the minimum voltage required for reliable
microcontroller operation.

The ESP32 detects this condition and resets to
prevent unstable operation.

Potential causes of the brownout include:

- Sudden increases in matrix current consumption.
- Voltage drops across power supply wires.
- Insufficient voltage regulator capacity.
- Loose power or ground connections.
- Short circuits or unintended current paths.
- Voltage fluctuations during panel initialization.

When I disconnected the matrices, the ESP32 stopped
experiencing brownout errors.

This suggests that connecting the display subsystem
is contributing to the power instability.

### Voltage Drop Analysis

Although the power supply measured approximately
5.3V during previous testing, this measurement does
not necessarily represent the voltage during sudden
changes in current consumption.

The voltage reaching a component can be calculated
using:

$$
V_{\mathrm{load}} = V_{\mathrm{supply}} - IR
$$

*Equation (44): Voltage at the load after wiring losses*

For example, assuming a current of 4A and a total
wiring resistance of 0.1 ohms:

$$
V_{\mathrm{drop}} = 4(0.1) = 0.4\ \mathrm{V}
$$

*Equation (45): Example voltage drop across power wiring*

With a nominal 5V supply, the resulting load voltage
would be:

$$
V_{\mathrm{load}} = 5.0 - 0.4 = 4.6\ \mathrm{V}
$$

*Equation (46): Example voltage at the matrix under load*

This example demonstrates how a relatively small
wiring resistance can cause a significant voltage
drop when the matrices draw several amps of current.

A voltage of 4.6V would be outside our specified
5V supply tolerance.

### Power Supply Capacity

Our external power supply is the Mean Well LPV-100-5.

| Parameter | Rated Value |
|---|---|
| Output voltage | 5V |
| Maximum rated output current | 20A |
| Rated output power | 100W |
| Minimum project power requirement | 50W |

The rated power capacity is:

$$
P_{\mathrm{rated}} = 5 \times 20 = 100\ \mathrm{W}
$$

*Equation (47): Rated power supply capacity*

Compared to our minimum design requirement of 50W,
the additional rated capacity is:

$$
P_{\mathrm{margin}} = 100 - 50 = 50\ \mathrm{W}
$$

*Equation (48): Rated power capacity above the design minimum*

The percentage of additional rated capacity is:

$$
M = \frac{100 - 50}{50} \times 100\% = 100\%
$$

*Equation (49): Rated power capacity margin*

The power supply has sufficient rated capacity
relative to our initial design requirement.

However, this does not rule out voltage drops,
wiring issues, regulator limitations, or transient
power instability.

### Back-Powering Investigation

One of the more concerning observations was that
Matrix 2 briefly illuminated even when its dedicated
5V and ground connections were disconnected.

The HUB75 ribbon cable was still connected to
the PCB during this observation.

This suggests that current may be entering the
matrix through its signal connections.

This behavior is commonly referred to as
back-powering.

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

The HUB75 interface should only provide control
signals and a ground reference. It should not
provide the operating power required by the
RGB matrices.

Continuing to operate the matrices in this
configuration could potentially damage the
components.

I need to make sure that the matrices have their
dedicated power connections before applying
control signals.

### Display Flickering

Matrix 2 continued flickering or remaining dark
during individual testing.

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

Since Matrix 1 operates independently, I want to
compare the connections and configuration used
for each matrix.


![RGB matrix troubleshooting](visuals/figure14_matrix_debugging.png)

*Figure 14: Unexpected vertical lines and incomplete RGB matrix output observed during display troubleshooting before final system integration.*


### Firmware Configuration Review

I reviewed the display configuration to determine
whether the problem could be related to the number
of panels configured in the firmware.

For individual matrix testing, the configuration
should use:

| Parameter | Individual Test | Combined Display |
|---|---:|---:|
| Panel width | 64 | 64 |
| Panel height | 64 | 64 |
| Chain length | 1 | 2 |
| Total width | 64 | 128 |
| Total height | 64 | 64 |

Testing one matrix at a time reduces the number
of variables involved in debugging.

I also want to use simple solid-color patterns
instead of the complete scheduling interface.

This removes calendar requests, countdown logic,
and notification functionality from the display
test.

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

### Lessons Learned

The rated capacity of the power supply alone is
not enough to determine whether the system has
stable power delivery.

The wiring, voltage regulator, connections, and
current changes during operation also need to
be considered.

Testing each matrix independently helped identify
differences in their behavior.

Disconnecting the display subsystem also helped
determine that the ESP32 brownout errors were
associated with the display connections.

I need to continue isolating individual variables
before determining the exact cause of the problem.

### Next Steps

- Verify Matrix 2 power and ground connections.
- Compare the ribbon cables used for each matrix.
- Test both matrices using the same individual
  panel configuration.
- Inspect the HUB75 input and output connections.
- Measure the 5V and 3.3V rails during operation.
- Investigate the suspected back-powering issue.
- Review the voltage regulator and power wiring.
- Achieve stable individual panel operation before
  attempting two-panel integration again.


---

## November 23, 2026 - Dual-Matrix Rendering and Multi-User Display Debugging

### Objective

Continue developing the RGB display firmware, debug
the positioning of individual user sections, and
prepare the display for integration with the scheduling
logic.

### Dual-Matrix Configuration

The final display consists of two 64x64 RGB matrices
connected together through the HUB75 interface.

The firmware needs to treat both panels as a single
128x64 display.

| Configuration | Single Panel | Two Panels |
|---|---:|---:|
| PANEL_WIDTH | 64 | 64 |
| PANEL_HEIGHT | 64 | 64 |
| PANEL_CHAIN | 1 | 2 |
| Total width | 64 | 128 |
| Total height | 64 | 64 |
| Total pixels | 4096 | 8192 |

During troubleshooting, I used a single panel to
simplify testing before returning to the two-panel
configuration.

### Multi-User Display Layout

I continued working on the display layout to separate
the scheduling information for each user.

The six-position display layout uses vertical dividers
at the following horizontal coordinates:

- x = 21
- x = 42
- x = 64
- x = 85
- x = 107

The dividers extend from y = 0 to y = 63.

Each user section contains an identifier and three
transportation countdowns.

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

*Figure 6: Conceptual six-position RGB display layout.*

### Display Update Function

I developed the updateMatrix() function to update
the information displayed for all users.

The intended sequence is:

1. Check whether the matrix has initialized.
2. Clear the previous display contents.
3. Loop through the configured users.
4. Call drawUser() for each user.
5. Draw the vertical dividers between user sections.

The following code represents the general structure
of the display update function.

```cpp
void updateMatrix(user users[]) {
    if (matrix == nullptr) {
        return;
    }

    matrix->clearScreen();

    for (int i = 0; i < NUM_USERS; i++) {
        drawUser(users[i], i);
    }

    uint16_t gray = matrix->color565(50, 50, 50);

    matrix->drawLine(21, 0, 21, 63, gray);
    matrix->drawLine(42, 0, 42, 63, gray);
    matrix->drawLine(64, 0, 64, 63, gray);
    matrix->drawLine(85, 0, 85, 63, gray);
    matrix->drawLine(107, 0, 107, 63, gray);
}
```

The drawUser() function handles the positioning,
countdowns, and colors for each individual user.

Separating these functions allows me to change the
layout of one user section without modifying the
entire display update function.

### Solid-Color Rectangle Test

To isolate the display rendering functionality, I
temporarily commented out the normal user rendering
code and introduced a solid-color rectangle test.

I wanted to fill User P's entire section with red
to determine whether the display library could
correctly render a specific user region.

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

The total number of pixels covered by the test
rectangle is:

$$
N_{\mathrm{rectangle}} = 21 \times 64 = 1344
$$

*Equation (50): Number of pixels in the test rectangle*

The final horizontal coordinate of the rectangle is:

$$
x_{\mathrm{end}} = 86 + 21 - 1 = 106
$$

*Equation (51): Final horizontal coordinate of the test rectangle*

This rectangle is within the boundaries of the
combined 128x64 display.

However, when testing with only one 64x64 matrix,
the rectangle is outside the visible display area.

The valid horizontal coordinates for a single
matrix are:

$$
0 \leq x \leq 63
$$

*Equation (52): Valid single-panel horizontal coordinates*

The valid horizontal coordinates for two cascaded
matrices are:

$$
0 \leq x \leq 127
$$

*Equation (53): Valid dual-panel horizontal coordinates*

This means that the rectangle test requires the
second panel to be visible.

For single-panel testing, I can use a full-screen
color pattern or a rectangle within the first
64 columns.

### Display Clearing Issue

While reviewing the display update code, I noticed
that clearing the screen after drawing the user
information would immediately erase the output.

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

*Figure 7: Intended display rendering sequence.*

The screen should be cleared before drawing the
updated information, not after the frame has
been completed.

### Scheduling Integration

I also monitored the scheduling information through
the Serial Monitor to determine whether the controller
was maintaining independent countdowns.

The following countdown values appeared during
firmware debugging.

| User | Mode 1 | Mode 2 | Mode 3 |
|---|---:|---:|---:|
| A | -757 | -63 | -745 |
| S | -214 | 139 | -600 |

The countdown values are represented in seconds.

Negative values indicate that the corresponding
departure time has already passed.

For User S, the positive countdown of 139 seconds
corresponds to:

$$
t_{\mathrm{minutes}} = \frac{139}{60} \approx 2.32
$$

*Equation (54): Conversion of an observed countdown to minutes*

This is approximately 2 minutes and 19 seconds
remaining before departure.

The serial output showed that different transportation
methods could be in different scheduling states
for the same user.

### Invalid Countdown Handling

I also observed the following value for users
without valid scheduling information:

`-2147483648`

This value corresponds to the minimum value of
a signed 32-bit integer.

$$
INT32_{\mathrm{min}} = -2^{31} = -2147483648
$$

*Equation (55): Minimum signed 32-bit integer value*

This value should not be displayed as a normal
departure countdown.

The display code needs to check for invalid or
unavailable scheduling information before converting
the countdown into minutes.

Otherwise, an unavailable event could appear as
an extremely overdue departure.

### Display Color Integration

The display color is determined using the remaining
departure time and scheduling state.

The intended color behavior is:

| Condition | Display Color |
|---|---|
| Normal countdown | Assigned user color |
| Approaching departure | Yellow |
| Departure time reached | Red |
| Departure time passed | Red |

The display must determine the appropriate color
independently for each transportation countdown.

For example, a user's driving countdown may be
approaching while their walking countdown is
already overdue.

### Verification Status

| Test | Status |
|---|---|
| Multi-user rendering code | Implemented |
| Vertical divider positioning | Implemented |
| Solid-color rectangle test | Test code implemented |
| Independent countdown values | Observed through Serial Monitor |
| Negative countdown handling | Observed through Serial Monitor |
| Invalid countdown handling | Requires review |
| Physical user section alignment | Further testing required |
| Complete two-panel rendering | Further testing required |

### Lessons Learned

One issue I encountered was that the display
coordinates depend on the number of panels configured
in the firmware.

A rectangle that is valid for the combined display
may be outside the visible area when testing with
only one panel.

I also learned that the order of display operations
is important. Clearing the screen after drawing
information can prevent the intended output from
being visible.

Testing the display functions separately from the
scheduling logic makes it easier to identify
rendering and positioning issues.

### Next Steps

- Verify the two-panel chain configuration.
- Test solid colors across both matrices.
- Verify individual user section positioning.
- Check text alignment and readability.
- Handle unavailable countdown values.
- Verify independent countdown color transitions.
- Integrate display updates with phone notifications
  and audio alerts.


---

## November 27, 2026 - Phone Notifications and Scheduling Integration

### Objective

Improve the phone notification functionality,
prevent duplicate notifications, and investigate
timing conflicts between calendar refreshes and
departure alerts.

### Phone Notification Integration

Our system uses ntfy to send phone notifications
to individual users.

Each user subscribes to a separate notification
topic so that they only receive alerts related
to their own schedule.

| User | Notification Topic |
|---|---|
| A | group14-user-a |
| B | group14-user-b |
| C | group14-user-c |

The ESP32 sends an HTTP POST request to the
appropriate ntfy topic when a notification
condition is met.

Using separate topics allows multiple household
members to receive independent notifications
from the same controller.

### Notification Timing

The firmware uses the following notification
thresholds relative to the departure timestamp.

| Threshold | Meaning |
|---:|---|
| 120 seconds | 2 minutes before departure |
| 0 seconds | Departure time reached |
| -300 seconds | 5 minutes after departure |

The notification timing is determined using
the remaining departure time.

$$
t_{\mathrm{remaining}} = T_{\mathrm{departure}} - T_{\mathrm{current}}
$$

*Equation (56): Remaining time used for notification scheduling*

For a departure time of 2:00 PM, the expected
notification schedule would be:

| Notification | Expected Time |
|---|---|
| Approaching departure | 1:58 PM |
| Departure reminder | 2:00 PM |
| Late reminder | 2:05 PM |

These are calculated reference times that can
be used during notification testing.

### Lateness Window

The firmware uses a lateness window of 1200 seconds.

Converting this value into minutes:

$$
t_{\mathrm{lateWindow}} = \frac{1200}{60} = 20\ \mathrm{min}
$$

*Equation (57): Maximum lateness tracking window*

This prevents the system from continuing to
process an overdue departure indefinitely.

### Duplicate Notification Issue

One issue I encountered was related to updating
travel estimates throughout the day.

The Google Maps travel estimates can change due
to traffic conditions and other factors.

When the calendar information is refreshed,
the departure timestamps may also change.

However, updating a departure timestamp should
not automatically reset the notification history
for the same event.

Otherwise, a user could receive the same
notification multiple times.

For example, consider the following scenario.

| Time | Action |
|---|---|
| 1:58 PM | Approaching departure notification sent |
| 1:58:30 PM | Calendar and travel information refreshed |
| 1:59 PM | Updated departure countdown displayed |
| 2:00 PM | Departure notification becomes eligible |

The calendar refresh should update the displayed
countdown without sending another approaching
departure notification that was already sent.

### Notification State Tracking

To prevent duplicate notifications, the firmware
needs to maintain notification history independently
of the current departure timestamp.

Each transportation method can maintain separate
notification flags.

| Flag | Purpose |
|---|---|
| approachingSent | Track approaching notification |
| departureSent | Track departure notification |
| lateSent | Track late notification |

These names represent the intended notification
tracking logic.

When a notification is sent successfully, its
corresponding flag should be updated.

Refreshing the travel estimate should preserve
these flags for the same event.

When a new event is retrieved, the notification
flags can be reset for that event.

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

*Figure 8: Intended notification state tracking during calendar refreshes.*

### Updated Travel Time Calculations

The departure timestamp depends on the event
time, estimated travel time, and preparation
buffer.

If the event time and buffer remain unchanged,
the change in departure time is:

$$
\Delta T_{\mathrm{departure}} = -\Delta T_{\mathrm{travel}}
$$

*Equation (58): Effect of changing travel time on departure time*

For example, if the driving estimate increases
from 15 minutes to 20 minutes:

$$
\Delta T_{\mathrm{travel}} = 20 - 15 = 5\ \mathrm{min}
$$

*Equation (59): Example increase in travel time*

The departure timestamp must move earlier by:

$$
\Delta T_{\mathrm{departure}} = -5\ \mathrm{min}
$$

*Equation (60): Example departure time adjustment*

The display should reflect this updated departure
time while preserving the notification history
for the same event.

### Calendar Refresh Timing Conflict

Another issue I identified was that the calendar
refresh could occur at the same time that a user
entered the LEAVE_NOW state.

The calendar refresh requires network communication
with an external server.

If the HTTP request blocks the main firmware loop,
the ESP32 cannot immediately process the remaining
scheduling and display operations in that loop.

This can delay:

- RGB display updates.
- LEAVE_NOW state transitions.
- Speaker alerts.
- Key detection processing.
- Phone notification requests.

The issue is particularly important because our
departure alerts have timing requirements that
are much shorter than a typical network request.

### Blocking Execution Analysis

The current sequential execution structure can
be represented as follows:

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

*Figure 9: Sequential execution structure with blocking network requests.*

If the departure timestamp occurs while the
controller is waiting for an HTTP response,
the departure alert may not be processed until
the request finishes.

The alert timing error can be calculated using:

$$
e_{\mathrm{alert}} = |T_{\mathrm{actualAlert}} - T_{\mathrm{expectedAlert}}|
$$

*Equation (61): Departure alert timing error*

Our design requires the local visual and audio
alerts to begin within 100ms of the departure
state transition.

$$
e_{\mathrm{alert}} \leq 0.1\ \mathrm{s}
$$

*Equation (62): Maximum allowable local alert timing error*

For example, if a blocking network request delays
processing by 2 seconds, the potential delay is:

$$
\frac{2}{0.1} = 20
$$

*Equation (63): Example delay relative to the allowable alert timing error*

This hypothetical delay is 20 times greater than
the allowable timing error.

The actual network delay needs to be measured
during system verification.

### Proposed Firmware Architecture

To address this issue, I want to separate the
time-sensitive scheduling operations from the
network communication.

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

*Figure 10: Proposed separation of time-sensitive operations and network communication.*

This architecture should allow the display and
scheduling logic to continue operating while
network requests are being processed.

I need to investigate how FreeRTOS tasks and queues
can be used to implement this functionality on
the ESP32-S3.

### Additional Scheduling Requirements

I also identified several improvements that need
to be incorporated before final system integration.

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

These changes should improve the usability of
the scheduler when multiple household members
have overlapping departure times.

### Verification Planning

| Test | Acceptance Criteria |
|---|---|
| Independent notifications | Correct user receives notification |
| Duplicate prevention | Previously sent notification is not repeated |
| Calendar refresh | Display reflects updated departure timestamp |
| Notification history | Preserved when the same event is refreshed |
| New event | Notification history resets appropriately |
| Local alert timing | Within 100ms of state transition |
| Notification request timing | Within 1 second of configured trigger |
| Concurrent operation | Calendar refresh does not block local alerts |
| Key removal | Alert stops when all active users remove keys |

These tests will be used during final integration
to verify the updated firmware architecture.

### Lessons Learned

The scheduling logic and notification logic need
to maintain separate information.

Updating a travel estimate should not cause the
system to forget that a notification was already
sent.

I also learned that blocking HTTP requests can
interfere with time-sensitive embedded operations.

Even if each subsystem works independently,
integrating them into a single sequential loop
can introduce timing problems.

Separating network communication from local
scheduling operations should improve the overall
responsiveness of the system.

### Next Steps

- Preserve notification history during calendar
  and travel estimate refreshes.
- Implement notification request queuing.
- Investigate FreeRTOS tasks on the ESP32-S3.
- Separate network requests from local alert processing.
- Implement the remaining multi-user scheduling changes.
- Integrate key detection with audio playback.
- Verify alert timing during calendar refreshes.
- Perform complete system-level testing.


---

## December 3, 2026 - ESP32 Troubleshooting and Concurrent Firmware Development

### Objective

Resolve ESP32 programming issues, troubleshoot
departure-triggered audio playback, and investigate
how to prevent network requests from interfering
with time-sensitive scheduling operations.

### ESP32 Programming Issue

While uploading the updated firmware to the ESP32-S3,
I encountered issues with the USB serial connection.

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

I also encountered a Missing FQBN error despite
having selected the ESP32-S3 board.

These errors indicated potential issues with the
development environment or serial connection rather
than necessarily indicating an issue with the firmware.

### Programming Troubleshooting

The troubleshooting procedure included reviewing:

- Arduino IDE board selection.
- Selected serial port.
- USB connection to the PCB.
- ESP32 board package configuration.
- Bootloader and reset behavior.
- Serial Monitor connection.

Since the ESP32 had previously been programmed
successfully, I wanted to investigate the programming
configuration before assuming that the PCB was damaged.

### Audio Integration Issue

The speaker was able to play music using a standalone
audio test program.

However, the speaker was not consistently playing
music when a user reached their departure time.

This suggested that the issue was related to the
integration of the audio subsystem with the scheduling
and key detection logic.

The Serial Monitor showed:

```text
hook=away, audio=ready
```

The audio subsystem was ready, but the firmware
interpreted the key hook as being empty.

This prevented the departure alert from activating
under the intended conditions.

### Key Detection Logic

I investigated the logic used to interpret the
microswitch input.

The original comparison interpreted the input using:

```cpp
input == 0
```

The revised comparison used:

```cpp
input != 0
```

The change was intended to correct the interpretation
of whether a user's keys were present or absent.

The intended relationship between the key status
and departure alert is:

| Departure State | Key Status | Expected Audio Behavior |
|---|---|---|
| NORMAL | Present | No alert |
| APPROACHING | Present | No departure music |
| LEAVE_NOW | Present | Start music |
| LEAVE_NOW | Absent | No new alert |
| Active alert | All active users remove keys | Stop music |

The key detection logic must correctly identify
the physical state of the microswitch before
the audio subsystem can respond appropriately.

### LittleFS Audio File Issue

Another issue encountered during audio integration
was related to opening the WAV file stored in LittleFS.

The following error appeared:

```text
Unable to allocate FD
```

This error indicates that the filesystem was unable
to allocate another file descriptor.

Repeated attempts to open the audio file could
prevent playback from starting if previously opened
file resources were not properly released.

I reviewed the audio playback logic to determine
whether file handles were being opened and closed
appropriately.

Later serial output indicated that playback was
able to start.

This confirmed that the stored audio file and
speaker hardware were capable of producing audio,
although the complete departure-triggered behavior
still required verification.

### Calendar Refresh Timing Conflict

I continued investigating the timing conflict
between calendar refreshes and local departure
alerts.

The firmware performs several operations that
have different timing requirements.

| Operation | Configured Interval |
|---|---:|
| Calendar refresh | 60,000ms |
| Countdown evaluation | 1,000ms |
| Phone notification condition evaluation | 1,000ms |
| Local board processing | 10ms |

The calendar refresh requires an external HTTP
request, which can take considerably longer than
the local processing interval.

When these operations execute sequentially,
the calendar request can delay the scheduling
state machine.

### Processing Frequency Calculations

The calendar refresh interval is:

$$
T_{\mathrm{calendar}} = \frac{60000}{1000} = 60\ \mathrm{s}
$$

*Equation (64): Calendar refresh interval in seconds*

The countdown evaluation frequency is:

$$
f_{\mathrm{countdown}} = \frac{1000}{1000} = 1\ \mathrm{Hz}
$$

*Equation (65): Configured countdown evaluation frequency*

The nominal local board processing frequency is:

$$
f_{\mathrm{local}} = \frac{1000}{10} = 100\ \mathrm{Hz}
$$

*Equation (66): Nominal local board processing frequency*

These frequencies describe the configured intervals,
not measured execution rates.

Blocking operations can cause the actual execution
frequency to be lower than the intended frequency.

### LEAVE_NOW State

The departure state machine uses the remaining
departure time to determine when a user needs
to leave.

The LEAVE_NOW condition is defined as:

$$
-60 < t_{\mathrm{remaining}} \leq 0
$$

*Equation (67): LEAVE_NOW scheduling state condition*

This allows the LEAVE_NOW state to remain active
for up to approximately one minute after the
departure timestamp.

However, the alert should begin when the departure
timestamp is first reached rather than waiting
until the end of this interval.

### FreeRTOS Investigation

To address the blocking execution problem, I
investigated using FreeRTOS on the ESP32-S3.

FreeRTOS allows different operations to execute
as separate tasks instead of requiring every
operation to finish sequentially in the main loop.

This is particularly useful for our project
because network requests and local hardware
operations have different timing requirements.

The proposed task organization is:

| Task | Responsibility |
|---|---|
| Main control loop | Scheduling, key detection, display updates |
| Calendar worker | Google Calendar and Maps requests |
| Notification worker | Outgoing ntfy HTTP requests |
| Speaker task | Audio playback |
| Result processing | Apply completed network request results |

The main control loop should continue processing
local operations even while the network workers
are waiting for external responses.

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

*Figure 11: Proposed concurrent firmware architecture using FreeRTOS tasks and queues.*

### Calendar Worker

The calendar worker should perform the external
calendar and travel information requests.

Once the request is complete, the worker can
return the updated scheduling information through
a result queue.

The main control loop can then process the
completed result without waiting for the HTTP
request itself.

The intended sequence is:

1. Request a calendar refresh.
2. Calendar worker performs the HTTP request.
3. Main loop continues processing local operations.
4. Calendar worker places the completed result
   into a queue.
5. Main loop retrieves the result.
6. Departure timestamps are updated.
7. Existing notification history is preserved
   when appropriate.

### Phone Notification Queue

Outgoing phone notifications can also be placed
into a queue.

Instead of directly performing an HTTP POST
request when a notification condition is met,
the scheduling logic creates a notification job.

The notification worker retrieves the job and
performs the network request independently.

This separates the time at which the notification
condition is detected from the time required
to complete the HTTP request.

The notification request delay can be calculated
using:

$$
e_{\mathrm{notification}} = T_{\mathrm{request}} - T_{\mathrm{trigger}}
$$

*Equation (68): Notification request delay*

The design requirement is:

$$
e_{\mathrm{notification}} \leq 1\ \mathrm{s}
$$

*Equation (69): Maximum allowable notification request delay*

This requirement applies to initiating the
notification request rather than guaranteeing
when the notification appears on the user's phone.

### Shared Data Protection

Introducing multiple tasks creates another issue:
multiple tasks may attempt to access or modify
the same scheduling information.

Examples of shared information include:

- User settings.
- Calendar URLs.
- Departure timestamps.
- Notification history.
- Scheduling states.

If one task updates a departure timestamp while
another task is reading it, the firmware could
temporarily use inconsistent information.

I investigated using mutexes to protect shared
settings and queues to transfer completed
network results between tasks.

The mutex should only be held while accessing
or updating the shared information.

It should not remain locked throughout an entire
HTTP request because this would introduce another
blocking dependency.

### Timing Verification Planning

The following tests are needed to verify the
concurrent firmware architecture.

| Test | Expected Result |
|---|---|
| Calendar refresh during countdown | Countdown continues updating |
| Calendar refresh during LEAVE_NOW | Local alert activates without waiting for HTTP |
| Multiple notification requests | Requests are processed through the queue |
| Speaker playback during calendar refresh | Audio continues operating |
| Key removal during network request | Key state is processed normally |
| Updated travel estimate | Departure countdown updates correctly |
| Repeated event refresh | Previously sent notifications are preserved |
| Concurrent user departures | Each user is processed independently |

The actual timing measurements need to be compared
against the requirements during final verification.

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

### Lessons Learned

The standalone functionality of a subsystem does
not guarantee that it will operate correctly
after integration.

The speaker was capable of playing music, but
incorrect key detection logic prevented the
departure alert from activating as intended.

I also learned that resource management is
important when repeatedly opening audio files.

Separating network communication from local
hardware operations should help the system
meet its timing requirements.

However, introducing concurrent tasks also
requires careful management of shared data
and communication between tasks.

### Next Steps

- Complete the FreeRTOS task implementation.
- Implement calendar result queues.
- Implement phone notification job and result queues.
- Protect shared settings using mutexes.
- Verify audio file resource management.
- Test key detection during active alerts.
- Test overlapping user departure times.
- Verify local alert timing during calendar refreshes.
- Complete final subsystem and system-level testing.


---

## December 4, 2026 - FreeRTOS Implementation and Final System Integration

### Objective

Complete the concurrent firmware architecture,
resolve the timing conflict between calendar
refreshes and departure alerts, and integrate
all hardware and software subsystems.

### FreeRTOS Implementation

I implemented FreeRTOS to separate network
communication from time-sensitive scheduling
operations.

Previously, the calendar refresh could block
the main loop while waiting for an HTTP response.

This caused delays when a user reached their
departure time during a calendar refresh.

By moving calendar requests into a separate task,
the ESP32 can continue processing scheduling
states, key detection, and display updates while
waiting for updated calendar information.

Outgoing phone notifications are also queued
so that the scheduling logic does not need to
wait for each HTTP POST request to finish.

### Final Firmware Architecture

The final firmware architecture separates local
hardware operations from network communication.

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

*Figure 12: Final conceptual firmware architecture.*

The main control logic processes the local
hardware and scheduling operations independently
of the external network requests.

### Calendar Refresh Integration

The calendar task retrieves updated event
information and travel estimates.

The updated information is then applied to
the scheduling logic.

The firmware needs to preserve notification
history when updating travel estimates for
the same event.

This allows the displayed departure countdowns
to remain accurate without repeatedly sending
notifications that have already been sent.

The calendar and Google Maps integrations are
functioning as intended.

### Timing Improvements

Separating the calendar requests from the local
control logic resolved the observed issue where
calendar refreshes interfered with departure
alerts.

In the original sequential architecture,
the processing time included both local
operations and network communication.

$$
T_{\mathrm{sequential}} = T_{\mathrm{local}} + T_{\mathrm{network}}
$$

*Equation (70): Sequential processing time*

In the concurrent architecture, the local
processing loop no longer needs to wait for
the complete network request.

The intended local processing time becomes:

$$
T_{\mathrm{control}} \approx T_{\mathrm{local}} + T_{\mathrm{overhead}}
$$

*Equation (71): Local processing time with concurrent network operations*

The additional overhead includes task scheduling
and communication between tasks.

The improvement is that local alert processing
is no longer directly dependent on the duration
of an external HTTP request.

### Key Detection Integration

The final system uses an MCP23017 GPIO expander
to process the microswitch inputs associated
with the individual key hooks.

Each hook detects whether a user's keys are
present or absent.

The corresponding indicator LED provides
visual feedback regarding the hook status.

Mechanical switches can produce several rapid
electrical transitions when pressed or released.

To prevent these transitions from being
interpreted as multiple key events, the firmware
uses a debounce interval of 40ms.

$$
T_{\mathrm{debounce}} = 40\ \mathrm{ms} = 0.04\ \mathrm{s}
$$

*Equation (72): Configured microswitch debounce interval*

The input must remain stable for the configured
debounce interval before the firmware accepts
the updated key status.

### Audio and Key Hook Integration

The speaker is now functioning with the
departure alert logic.

When a user reaches their departure time
and their keys are still present, the system
can activate the music alert.

The intended behavior for overlapping departure
alerts is summarized below.

| Scenario | Expected Behavior |
|---|---|
| User reaches departure time with keys present | Start music |
| Another user reaches departure time | Restart music |
| One active user removes their keys | Continue music if another active user remains |
| All active users remove their keys | Stop music |
| User reaches departure time with keys absent | Do not initiate unnecessary music |

The audio subsystem uses the MAX98357A I2S
amplifier and Adafruit speaker.

Integrating the key detection logic with the
speaker allows the alert to respond to the
physical actions of the household members.

### Final RGB Display Integration

Both RGB matrices are now functioning.

The combined display has a resolution of
128x64 pixels and supports six configurable
user positions.

The firmware displays:

- User initials.
- Walking departure countdown.
- Bus departure countdown.
- Driving departure countdown.
- Color-coded scheduling states.
- Indicators for unavailable transportation methods.

The maximum number of transportation countdowns
supported by the six-position layout is:

$$
N_{\mathrm{countdowns}} = 6 \times 3 = 18
$$

*Equation (73): Maximum supported transportation countdowns*

Our original design requires support for at
least three users.

The final configurable layout supports up
to twice the minimum required number of users.

$$
R_{\mathrm{capacity}} = \frac{6}{3} = 2
$$

*Equation (74): User capacity relative to the minimum design requirement*

This represents the configured software
capacity rather than a measured six-user
stress test.

### Display Update Frequency

The firmware targets a display update interval
of approximately one second.

Our original requirement specifies that the
countdowns must update at least once every
60 seconds.

The ratio between the maximum allowable
interval and the configured update interval is:

$$
R_{\mathrm{update}} = \frac{60}{1} = 60
$$

*Equation (75): Configured display update rate relative to the minimum requirement*

The configured update frequency is 60 times
the minimum required update frequency.

Actual update intervals depend on firmware
execution and task scheduling.

### User Configuration Interface

The final firmware also includes a local
configuration website.

This allows user settings to be modified
without recompiling and uploading the complete
firmware.

The configurable information includes user
identifiers, display settings, and scheduling
information.

This makes the system more practical for
household use because users can update their
settings without directly modifying the
embedded source code.

### Final System Integration

All major hardware and software subsystems
are now functioning together.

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

The system can retrieve upcoming events,
calculate departure times, display countdowns,
detect key presence, and provide visual,
audio, and phone notifications.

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

*Figure 13: Final end-to-end system operation.*


![Final Household Smart Scheduler](visuals/figure15_final_system.png)

*Figure 15: Completed Household Smart Scheduler with two integrated RGB matrices, six user sections, transportation countdowns, key hooks, and LED status indicators.*


### Functional Verification Summary

| Test | Functional Result |
|---|---|
| Retrieve Google Calendar events | Successful |
| Retrieve Google Maps travel estimates | Successful |
| Display departure countdowns | Successful |
| Operate both RGB matrices | Successful |
| Detect key presence and removal | Successful |
| Operate key hook indicator LEDs | Successful |
| Play music through the speaker | Successful |
| Send phone notifications | Successful |
| Continue local processing during calendar refresh | Successful |

The observed calendar refresh timing conflict
was resolved after separating network
communication from the local control logic.

These results establish functional operation
of the integrated system.

The numerical acceptance criteria and available
verification results will be summarized
separately.

### Lessons Learned

The most significant firmware integration
issue was the interaction between blocking
network requests and time-sensitive hardware
operations.

Although the individual subsystems were
functional, the original sequential firmware
architecture introduced delays during
integration.

Using FreeRTOS allowed us to separate
operations with different timing requirements.

I also learned the importance of testing
hardware independently before integrating
it with more complicated firmware.

The individual matrix tests, power measurements,
audio tests, and serial debugging helped
identify problems that would have been much
more difficult to isolate in the complete
system.

### Next Steps

- Summarize the final verification results.
- Compare subsystem performance against the
  original design requirements.
- Document the final system limitations.
- Complete the project reflection.
- Finalize the engineering notebook.


---

## December 4, 2026 - Final Verification and Project Conclusion

### Objective

Verify the functionality of the completed Household
Smart Scheduler, evaluate our original design
requirements, and summarize my individual contributions.

### Final System Verification

All major hardware and software subsystems are
functioning following final integration.

| Subsystem | Verification | Result |
|---|---|---|
| Power | Multimeter voltage checks | Functional |
| Custom PCB | Power and firmware execution | Passed |
| RGB matrices | Color, text, and countdown rendering | Passed |
| Key hooks | Key placement and removal | Passed |
| Indicator LEDs | Response to hook status | Passed |
| Speaker | Departure-triggered music playback | Passed |
| Google Calendar | Event retrieval | Passed |
| Google Maps | Transportation estimates | Passed |
| Phone notifications | Successful notification delivery | Passed |
| FreeRTOS | Concurrent network and local processing | Passed |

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
| Departure calculation error | <=60s | Reported within requirement |
| LEAVE_NOW transition error | <=100ms | Functional |
| Key detection accuracy | >=90% | Reported within requirement |
| Notification request delay | <=1s | Tested; functional |
| Visual alert latency | <=100ms | Functional |
| Audio alert latency | <=100ms | Functional |
| Audio/visual synchronization | <=100ms | Functional |
| Speaker sound level at 1m | 65-85 dBA | Tested and reported within range |

The completed system operated successfully during
final testing. Original individual measurement
records are unavailable, so exact measured
latencies, sound levels, and key detection
accuracy cannot be reported.

### Phone Notification Verification

![Phone notification verification](visuals/figure16_phone_notifications.png)

*Figure 16: Successful delivery of driving departure and LEAVE NOW notifications through ntfy.*

The screenshot demonstrates successful notification
delivery to User A.

### Final Design Improvements

The completed system supports six user positions
instead of the original requirement of three.

$$
I_{\mathrm{users}} = \frac{6-3}{3} \times 100\% = 100\%
$$

*Equation (76): Increase in supported user positions*

The final firmware also uses FreeRTOS to separate
network requests from local scheduling operations.

This resolved the observed timing conflict between
calendar refreshes and departure alerts.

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

This project taught me how to integrate hardware
and software into a complete embedded system.

One of my biggest challenges was getting both RGB
matrices to function correctly. Testing individual
panels, colors, power connections, and display
functions helped me isolate problems.

Another major challenge was preventing blocking
network requests from delaying departure alerts.
Implementing FreeRTOS helped resolve this issue
and improved the responsiveness of the system.

I also gained experience with PCB assembly,
component selection, datasheets, and debugging
physical hardware.

### Future Improvements

- Improve internal wiring and cable management.
- Add more accessible PCB test points.
- Improve network error recovery.
- Add automatic timing and verification logging.
- Perform extended reliability testing.
- Improve display accessibility and customization.

### Conclusion

Our team successfully developed a functional
Household Smart Scheduler that combines live
calendar information, transportation estimates,
departure countdowns, key detection, music alerts,
and phone notifications.

The final device supports six user positions
and integrates all major hardware and software
subsystems.

This project strengthened my understanding of
PCB development, embedded programming, hardware
troubleshooting, concurrent firmware, and
system integration.

---

**End of Engineering Laboratory Notebook**

**Project:** Household Smart Scheduler

**Project Number:** 14

**Course:** ECE 445 - Senior Design

**Semester:** Fall 2026

**Student:** Shailee Patel (shailee2)

**Team Members:** Amanda Schmitt, Maddy Sullivan,
Shailee Patel

**Teaching Assistant:** Tianda Huang

**University:** University of Illinois Urbana-Champaign

---


