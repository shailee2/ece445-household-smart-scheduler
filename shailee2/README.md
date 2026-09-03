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
t_{departure} = t_{event} - t_{travel} - t_{buffer}
\tag{1}
$$

The remaining time before departure can be calculated using:

$$
t_{remaining} = t_{departure} - t_{current}
\tag{2}
$$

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

