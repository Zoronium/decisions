# Architectural Decisions

This document records the key architectural and technical decisions made in this project,
including context, alternatives considered, and trade-offs.

The goal is to make reasoning explicit, not to claim perfection.


<!-- ## ADR-001: <Short decision title>

**Status:** Accepted | Reconsidering | Deprecated  
**Date:** YYYY-MM-DD  

### Context
What problem were you solving?
What constraints mattered?

### Decision
What did you choose?

### Alternatives Considered
What else could you have done?

### Trade-offs
What do you gain?
What do you lose?

### Consequences
What does this enable or constrain in the future? -->

----------

## ADR-001.1: Start with HTTP Services Before gRPC

**Status:** Accepted
**Date:** 2026-01-03 

### Context
This project is intended as a learning exercise and a build-in-public artifact.
The primary goals are fast feedback, clarity of architecture, and demonstrable reasoning.
The author ( "I" ) has prior backend experience but is new to Go and grpc

### Decision
All initial services (auth, user, gateway) will use HTTP.
gRPC will be introduced later for selected internal service-to-service communication.

### Alternatives Considered
- Use gRPC everywhere from the beginning
- Build a hybrid HTTP + gRPC system from day one

----------
---
## ADR-001.1: Started with a auth service as SOT(source of truth) for the coming systems

**Status:** Accepted
**Date:** 2026-01-03  

### Context
<!-- What problem were you solving? -->
- the authorization and authentication for the user 
<!-- What constraints mattered? -->
- secureity and unique token to the user for better security 

### Decision
<!-- What did you choose? -->
- the author/I have thought of this service as i have to make the other services even if the they lack logic mmust be secured inherently 

### Alternatives Considered
<!-- What else could you have done? -->

- thought ofusing a pre build system but needed to make from scratch for knowlage

### Trade-offs
What do you gain?
- not much but golang fund. for the logic of code with fiber framwork 

What do you lose?
- i guess some time over not using a pre made project over github with some tested methods 


### Consequences
What does this enable or constrain in the future? 
- now i have to make the rest service have a midddleware for auth or just have a helper servce in gatway to halp the auth. and authrz. 
- The gateway can later be extended to call auth

-----
-----




