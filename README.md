# 🔔 Bell Hospital

A console app for managing a small hospital's patients, doctors, appointments and medicines, written in Java.

Hospital staff pick a record from a numbered menu, then add, list, search, update or delete entries. Everything is saved to files next to the program, so the data is still there the next time it runs.

Made by Les Paul Ranalan for the Software Engineering module **SWE4201** (completed 6 December 2022, version 1.0).

<img width="1259" alt="Bell Hospital main menu" src="https://github.com/shadowisf/BellHospital/assets/97739695/7a11519b-3ed1-4338-8295-d92995697c30">

<br>

## Records

| Record           | Each entry holds                                                                                                                     | Search by                                                    |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------ |
| **Patients**     | Registration ID, insurance ID, name, gender, age, symptoms or findings, home address, contact number                                 | Registration ID                                              |
| **Doctors**      | Staff ID, name, specialization, contact number                                                                                       | Staff ID                                                     |
| **Appointments** | Patient registration ID, doctor staff ID, room number, date, time                                                                    | Doctor ID, month, year or full date                          |
| **Medicines**    | ID, name, weight in mg, definition, what it treats, side effects, instructions, important notes, manufacturing date, expiry date     | ID, or manufacturing or expiry month, year or full date      |

Each record has the same operations: **add**, **refresh** (list everything again), **search**, **update** and **delete**. Update and delete find the entry by its ID (appointments by room number).

Appointments also have **access**: enter a patient's registration ID and a doctor's staff ID to see the appointment together with the full patient and doctor details.

While entering a number, type `000` to cancel. Typing text where a number is expected restarts the current record after a few seconds. **About program** (option 5) describes every record and operation.

<br>

## Tech stack

| Part    | What                                                     |
| ------- | -------------------------------------------------------- |
| App     | Java (Java SE 18), console only, no libraries            |
| Storage | Java object serialization to `.txt` files                |
| IDE     | Eclipse project files included; also runs in VS Code     |

```
BellHospital/
├─ src/
│  ├─ module-info.java      # module SWE4201_LesPaulRanalan
│  └─ code/
│     ├─ main.java          # menus and every operation (class bell_hospital_main)
│     └─ classes.java       # Patient, Doctor, Appointment and Medicine
├─ bin/                     # compiled classes (Eclipse output)
├─ patient.txt              # saved data, with sample entries
├─ doctor.txt
├─ appointment.txt
└─ medicine.txt
```

### How data is stored

Each record is an `ArrayList` of objects, written with `ObjectOutputStream` to its own `.txt` file after every change and read back when the record opens. The files are binary, not readable text, and are found relative to the folder the program runs from, so run it from the repository root. The repository's files come with sample patients, doctors, appointments and medicines.

<br>

## Running it locally

Requires a **JDK 18** or newer.

**VS Code:** open the repository folder with the Java extensions installed, open `src/code/main.java` and click **Run**.

**Eclipse:** import the folder as an existing project and run `bell_hospital_main`.

**Command line**, from the repository root:

```bash
javac -d bin src/module-info.java src/code/*.java
java -cp bin code.bell_hospital_main
```

The tables are wide. If the output looks jumbled, widen the terminal (in VS Code, right-click the terminal and choose **Toggle Size to Content Width**).
