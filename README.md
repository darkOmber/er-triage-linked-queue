# ER Triage Linked Queue

A priority queue simulation for an Emergency Room (ER) triage system written in C, implemented using a **singly linked list** with dynamic memory allocation.

## Overview
In an Emergency Room, patients are treated according to clinical urgency rather than arrival order:
- **1 — Red:** Critical / Immediate
- **2 — Yellow:** Urgent
- **3 — Green:** Non-urgent

Shifting elements in a static array every time an urgent patient arrives is inefficient. Using a dynamic chain of nodes connected via pointers (`struct PatientNode *next`) allows inserting and managing nodes dynamically without shifting array elements.

## Data Structure
Each `PatientNode` stores:
- Patient ID / Tax Code
- Patient name
- Triage urgency code (`1` = Red, `2` = Yellow, `3` = Green)
- Pointer to the next node (`struct PatientNode *next`)

## Features
- **Priority-based insertion:** Automatically inserts each new patient in the correct queue position based on urgency level.
- **Head extraction:** Calls and removes the next highest-priority patient from the front of the list (`head`).
- **Search & mid-list removal:** Finds and removes a specific patient if they leave the waiting room.
- **Statistics & sorting:** Displays queue breakdown and counts by triage color code.
- **Memory cleanup:** Frees all dynamically allocated nodes before program exit (`free`).

## Roadmap
- [ ] Define `PatientNode` struct and header prototypes
- [ ] Implement priority-ordered insertion (`1` > `2` > `3`)
- [ ] Implement head extraction (call next patient)
- [ ] Implement search and mid-list node deletion
- [ ] Implement triage color statistics / reporting
- [ ] Complete full list deallocation and memory cleanup

## Contributing
1. Create a feature branch
2. Commit your changes
3. Push the branch
4. Open a **Pull Request** for review before merging into `main`
