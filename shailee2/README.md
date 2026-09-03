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

