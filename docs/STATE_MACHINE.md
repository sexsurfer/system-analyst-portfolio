# STATE MACHINE Documentation

## Overview

This document outlines the state machine for the CutIt project, detailing the various states and transitions within the booking system. The state machine is crucial for managing the lifecycle of a booking, ensuring that each transition is handled correctly and that the system behaves as expected.

## States

The booking system consists of the following states:

1. **DRAFT**: The initial state when a booking is created but not yet confirmed.
2. **WAITING_CONSULTATION**: The state where a booking is pending a consultation with the master.
3. **IN_CONSULTATION**: The state during which the consultation is actively taking place.
4. **WAITING_PAYMENT**: The state where the booking is confirmed, but payment is still pending.
5. **CONFIRMED**: The final state indicating that the booking has been successfully confirmed and paid for.
6. **CANCELLED**: The state indicating that the booking has been cancelled by either the client or the master.

## State Transitions

The following table outlines the possible transitions between states, including the events that trigger each transition and the roles involved:

| Current State          | Event                     | Next State           | Role         |
|------------------------|---------------------------|-----------------------|--------------|
| DRAFT                  | Submit Booking            | WAITING_CONSULTATION  | Client       |
| WAITING_CONSULTATION   | Start Consultation        | IN_CONSULTATION       | Master       |
| IN_CONSULTATION        | End Consultation          | WAITING_PAYMENT       | Master       |
| WAITING_PAYMENT        | Confirm Payment           | CONFIRMED             | Client       |
| DRAFT                  | Cancel Booking            | CANCELLED             | Client       |
| WAITING_CONSULTATION   | Cancel Booking            | CANCELLED             | Master       |
| IN_CONSULTATION        | Cancel Booking            | CANCELLED             | Master       |
| WAITING_PAYMENT        | Cancel Booking            | CANCELLED             | Client       |

## Validation Rules

- Each transition must be validated to ensure that it adheres to the defined state machine rules.
- Only authorized roles (Client or Master) can trigger specific transitions.
- The system must maintain the integrity of the booking process by preventing invalid state transitions.

## Conclusion

This state machine documentation serves as a guide for understanding the booking process within the CutIt project. It is essential for developers and stakeholders to refer to this document to ensure that the system is implemented correctly and that all state transitions are handled appropriately.