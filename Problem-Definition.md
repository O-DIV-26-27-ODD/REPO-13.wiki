# NEED STATEMENT - AUTOMATIC PERFUME DISPENSER

Manual sprays need a person, and timer-based fresheners spray whether or not anyone is there. A low-cost device is needed that sprays perfume only when a person **enters** a room and ignores people who **leave**.

---

## 3.1 QUESTION AND ANSWER

| No. | Questions | Answers | Objective | Function | Constraint |
|---|---|---|:---:|:---:|:---:|
| 1 | What should be the budget? | Under ₹5000 | | | ✅ |
| 2 | What is an automatic perfume dispenser? | Sprays perfume automatically when a person enters a room | | ✅ | |
| 3 | How many sprays per entry? | Two pump presses | | | ✅ |
| 4 | Which mode do you prefer? | Automatic, with a manual test button | ✅ | | |
| 5 | Any safety measures needed? | Flyback diode, short solenoid pulses, liquid kept away from electronics | | ✅ | |
| 6 | How is the bottle pressed? | Solenoid and linkage arm on a pump-type bottle | | ✅ | |
| 7 | Which power source is used? | External 12V, stepped down to 5V | | | ✅ |
| 8 | Can it tell entry from exit? | Yes, using two IR sensors and their trigger order | | ✅ | |
| 9 | What should be the sensing range? | 2 to 30 cm across the doorway | | | ✅ |
| 10 | How much accuracy is expected? | 9 of 10 entries sprayed; 9 of 10 exits ignored | | | ✅ |
| 11 | Which controller and trigger? | ESP32, then MOSFET, then solenoid | | ✅ | |
| 12 | How often can it spray? | 15-second cooldown | | | ✅ |
| 13 | Which casing material? | 3D-printed PETG/PLA or acrylic | ✅ | | |
| 14 | What maintenance is needed? | Modular design, labelled wiring, easy refill | ✅ | | |
| 15 | Legal and ethical considerations? | Skin-safe fragrance, away from flames, never aimed at people | ✅ | | |
| 16 | What should be the weight? | Under 500 g | | | ✅ |
| 17 | Which portability method? | Compact casing with battery option | ✅ | | |

---

## 3.2 Basic survey and requirements

Manual sprays, timer-based fresheners and single-sensor dispensers all waste perfume or spray on exit too, because none can tell which way a person is moving.

**Requirement:** detect direction, spray only on entry, reuse an ordinary pump bottle, and keep liquid away from the electronics.

---

## 3.3 Identifying client's objectives

| Sl. No. | Objectives |
|---|---|
| 1 | Automatic mode with manual test button |
| 2 | Lightweight, durable casing |
| 3 | Easy maintenance and refill |
| 4 | Safe, skin-friendly use |
| 5 | Compact and portable |

**Problem definition version 1.1**
Design a compact, easy-to-maintain automatic perfume dispenser with a lightweight casing, labelled wiring, easy refill, safe fragrance use and a battery option.

---

## 3.4 Identifying Constraints

| Sl. No. | Constraints |
|---|---|
| 1 | Budget under ₹5000 |
| 2 | Two presses per entry |
| 3 | 12V supply stepped down to 5V |
| 4 | Sensing range 2 to 30 cm |
| 5 | 9 of 10 entries sprayed; 9 of 10 exits ignored |
| 6 | 15-second cooldown |
| 7 | Weight under 500 g |

**Problem Definition version 1.2**
The dispenser must be compact, low-cost and safe, spraying twice only on entry with a cooldown, powered from 12V, and weighing under 500 g.

---

## 3.5 Establishing the Functions

| Sl. No. | Functions |
|---|---|
| 1 | Detect a person with two IR sensors |
| 2 | Decide entry or exit from the trigger order |
| 3 | Drive the solenoid through the ESP32 and MOSFET |
| 4 | Press the pump twice through a linkage arm |
| 5 | Enforce cooldown and protect the circuit |
| 6 | Allow easy mounting and servicing |

**Problem definition version 1.3**
Detects a person with two IR sensors, decides entry or exit, and on entry drives a solenoid through an ESP32 and MOSFET to press a pump bottle twice.

---

## Problem definition 1.4

Design and build an automatic perfume dispenser that sprays twice only when a person enters. Two IR sensors tell entry from exit, and an ESP32 drives a solenoid through a MOSFET to press an ordinary pump bottle. It must have a flyback diode, short pulses, a cooldown, and liquid kept away from the electronics. It must be modular and easy to refill, with labelled wiring, a lightweight casing and a battery option, within ₹5000 and under 500 g.
