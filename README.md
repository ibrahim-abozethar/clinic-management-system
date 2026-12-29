# Clinic Management System

A console-based clinic management system written in C. It runs entirely in the terminal and has two modes: **admin** and **user**.

## Features

### Admin mode

The program asks for a password before entering admin mode. The default password is `1234`, and the admin gets 3 attempts; after 3 wrong passwords the program closes.

Once logged in:

- **Add new patient** - enter name, age, gender and ID. The ID must be unique, so an ID that already exists is rejected.
- **Edit patient** - look the patient up by ID and change the name, age and gender. An unknown ID shows an invalid ID message.
- **Reserve a slot** - the available slots are listed, then the admin enters the patient ID and the slot number. A reserved slot no longer appears in the list.
- **Cancel reservation** - enter the patient ID and the slot number to free the slot again.

### User mode

No password is needed.

- **View patient** - enter a patient ID to see the name, age and gender.
- **View today's reservations** - prints every slot with the patient ID booked in it, or `Available`.

## Slots

Five slots a day, at the times hardcoded in `functions.c`:

| # | Time |
|---|------|
| 1 | 2pm to 2:30pm |
| 2 | 2:30pm to 3pm |
| 3 | 3pm to 3:30pm |
| 4 | 4pm to 4:30pm |
| 5 | 4:30pm to 5pm |

## Data structures

- `Patient` - `id`, `name` (up to 49 characters), `age`, `gender` (`MALE` or `FEMALE`).
- `Slot` - a `reserved` flag and the `patientID` booked in it (`-1` when free).
- `MAX_PATIENTS` is 7 and `MAX_SLOTS` is 5. Patients and slots live in plain arrays in memory, so everything resets when the program exits.

## Build and run

**Code::Blocks:** open `main_project.cbp`, then build and run (Debug or Release, gcc).

**gcc:**

```bash
gcc main.c functions.c -o clinic
./clinic
```

On Windows the output is `clinic.exe`.

## Demo

[docs/demo.mp4](docs/demo.mp4) - a short screen recording of the program running in a terminal: the admin password check, adding a patient, reserving a slot, and user mode showing the patient and today's reservations.

## Files

- `main.c` - mode selection menu and the main loop.
- `functions.c` - patient and slot logic: authentication, admin mode, user mode.
- `functions.h` - structs, constants and function prototypes.
- `main_project.cbp` - Code::Blocks project file.
- `docs/demo.mp4` - short demo of the program running.

Built as part of the C programming training at IMTSchool.
