<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg">
  <img src="docs/assets/banner-light.svg" width="100%" alt="CareConsole: A hospital front desk that lives in the terminal.">
</picture>

<br><br>

<img src="https://img.shields.io/badge/C%2B%2B17-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++17">
<img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite">
<img src="https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white" alt="CMake">
<img src="https://img.shields.io/badge/GoogleTest-4285F4?style=flat-square&logo=google&logoColor=white" alt="GoogleTest">
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">

</div>

## Watch it in under a minute

https://github.com/user-attachments/assets/a81deb18-3ac3-4c95-9fde-861a2788947a

## What it does

CareConsole handles a hospital's everyday front-desk work: registering patients, finding doctors and booking 15-minute appointments. It runs in a terminal, stores everything locally and refuses to double-book.

<table>
  <tr>
    <td width="33%" valign="top"><h3>Admin</h3>Adds doctors, sets weekly availability, creates accounts and exports reports.</td>
    <td width="33%" valign="top"><h3>Receptionist</h3>Registers patients, then books, moves or cancels appointments.</td>
    <td width="33%" valign="top"><h3>Doctor</h3>Sees their own daily schedule and marks visits as complete.</td>
  </tr>
</table>

## See it work

```text
Choice: 7                                   (Reschedule appointment)
Appointment ID: 1
New time (HH:MM): 09:15
Error: Doctor unavailable or slot already booked

New time (HH:MM): 09:30
Appointment rescheduled
```

<sub>Shortened from the [recorded demo](deliverables/videos/Sprint-2-Transcript.txt).</sub>

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/flow-dark.svg">
  <img src="docs/assets/flow-light.svg" width="100%" alt="Console to services to SQLite">
</picture>

- **Permissions live in the core code**, so hiding a menu item is never the only protection.
- **Bookings are all-or-nothing.** If a change fails, the original stays as it was.
- **Tested properly:** 32 unit tests, plus console tests, static analysis and memory checks in [CI](.github/workflows/ci.yml).

## Run it locally

On Ubuntu:

```bash
sudo apt-get install -y build-essential cmake libsqlite3-dev libssl-dev libgtest-dev
git clone https://github.com/Sumukh-2006/CareConsole.git
cd CareConsole
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
./build/hms_app
```

The first run asks you to create an admin account. To run the tests, use `ctest --test-dir build --output-on-failure`.

> **Scope:** this is a university project, not software for real patients. Passwords use salted SHA-256 as the project brief required; a real system should use a slower, dedicated password hash.

## Dig deeper

[Technical guide](docs/GUIDE.md) · [Architecture](docs/Part2/Architecture.md) · [Setup](docs/Part2/Setup.md) · [Requirements traceability](deliverables/planning/Traceability.md)

## Who built it

Team H-12: [**Sumukh Shandilya**](https://github.com/Sumukh-2006), **Shashank D**, **Supreeth K** and [**Shashank Keshava Murthy**](https://github.com/youngcaptainkeos).
