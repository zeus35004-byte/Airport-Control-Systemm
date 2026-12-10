# Airport Control System — Airport Traffic Simulator

A beginner-friendly Java console application that simulates a small airport control desk. It manages incoming and outgoing flights, runway assignments, basic weather restrictions, flight statuses, and simple airport statistics.

> **Educational project only.** This application is a simplified classroom simulator. It is not connected to real aircraft, airports, weather services, or aviation systems, and must never be used for real flight operations.

## Team Members

| No. | Full name | Student ID |
|---:|---|---|
| 1 | Gafurov Umidjon | B0610058 |
| 2 | Abdumannopov Ravshan | B0610043 |
| 3 | Muxitdinov Amirxo’ja | B0610071 |
| 4 | Klementev Rodion | B0610070 |
| 5 | Xudaybergenov Oybek | B0610062 |
| 6 | Asadbek Raxmonberdiev | B0610044 |
| 7 | Normukhammadov Kamronbek | B0610069 |

## Problem Description

Airport staff need to keep track of flights and avoid assigning the same runway to two aircraft at the same time. This project models a small part of that workflow in a text-based application.

The program lets a user add passenger and cargo flights, view the flight list, assign runways, complete landings and departures, change simulated weather, and view airport statistics. It checks for occupied runways and prevents invalid menu input from terminating the application.

## Main Features

- Add incoming and outgoing passenger flights.
- Add incoming and outgoing cargo flights.
- View all saved flights and their current statuses.
- Assign one of the airport's three runways to an eligible flight.
- Prevent two flights from using the same runway at the same time.
- Complete an incoming flight's landing and release its runway.
- Start and complete an outgoing flight's departure.
- Change simulated weather (`CLEAR`, `FOG`, or `HEAVY RAIN`).
- Apply the project's simplified weather/priority rules.
- Display runway availability and airport statistics.
- Save flight records to `data/flights.txt` and load them on the next run.
- Validate console input and skip invalid records in the data file.

### Simplified Weather Rules

These rules are invented for this educational simulator and are **not real aviation safety rules**:

| Weather | Flights allowed to receive a runway |
|---|---|
| `CLEAR` | HIGH, NORMAL, and LOW priority |
| `FOG` | HIGH and NORMAL priority |
| `HEAVY RAIN` | HIGH priority only |

## Screenshots

The screenshots below show output captured from an actual run of the Java console application using the included demonstration data.

### Console dashboard and menu

![Airport Control System console dashboard](screenshots/console_dashboard.png)

### Flight list

![Airport Control System flight list](screenshots/flight_list.png)

### Runway status

![Airport Control System runway status](screenshots/runway_status.png)

## Project Structure

```text
Airport-Control-System/
├── .vscode/             # Optional VS Code Java launch/build tasks
├── data/
│   └── flights.txt      # Demonstration and saved flight records
├── presentation/
│   ├── Airport_Control_System_Presentation.pdf
│   ├── Airport_Control_System_Presentation.pptx
│   └── Airport_Control_System_Speakers.pdf
├── screenshots/        # Console screenshots for this README
├── src/                # Java application source files
│   ├── Main.java
│   ├── Flight.java
│   ├── PassengerFlight.java
│   ├── CargoFlight.java
│   ├── Runway.java
│   ├── FlightOperations.java
│   ├── AirportController.java
│   ├── FlightFileManager.java
│   └── InputHelper.java
├── tests/
│   └── AirportSystemTest.java
├── .gitignore
└── README.md
```

## Requirements

- JDK 17 or later.
- A terminal, or Visual Studio Code with the **Extension Pack for Java**.
- No third-party Java libraries are required.

## Build and Run

Open the repository folder in Visual Studio Code, then open its integrated terminal at the project root.

### 1. Compile the application

macOS / Linux:

```bash
mkdir -p out
javac --release 17 -encoding UTF-8 -d out src/*.java
```

Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force out | Out-Null
javac --release 17 -encoding UTF-8 -d out src\*.java
```

### 2. Run the application

macOS / Linux:

```bash
java -cp out Main
```

Windows PowerShell:

```powershell
java -cp out Main
```

### 3. Compile and run the tests

macOS / Linux:

```bash
javac --release 17 -Xlint:all -Werror -encoding UTF-8 -d out src/*.java tests/*.java
java -cp out AirportSystemTest
```

Windows PowerShell:

```powershell
javac --release 17 -Xlint:all -Werror -encoding UTF-8 -d out src\*.java tests\*.java
java -cp out AirportSystemTest
```

The current source was compiled with Java 17 compatibility and `-Xlint:all -Werror`. The included test program currently reports **33 passed, 0 failed** in the checked environment.

## Data Storage

Flight records are stored in `data/flights.txt` as plain text. The application loads the file at startup and saves changes when menu actions finish and when the program exits. The included file contains three fictional demonstration flights. Weather is reset to `CLEAR` when the program starts; weather is not stored in the flight data file.

If you want to restore the original demonstration flights after testing, restore `data/flights.txt` from the repository or reset it to the committed version.

## Java Concepts Demonstrated

- Classes, objects, constructors, private fields, getters, and methods.
- Abstract class `Flight`.
- Inheritance through `PassengerFlight` and `CargoFlight`.
- Method overriding in the child flight classes.
- `FlightOperations` interface.
- Conditions, loops, arrays, `ArrayList`, and `HashMap`.
- Console input with `Scanner` and output with `System.out.println`.
- Exception handling and input validation.
- Reading and writing text files.

## Presentation

The presentation is available as [PDF](presentation/Airport_Control_System_Presentation.pdf) and [PowerPoint](presentation/Airport_Control_System_Presentation.pptx). A separate [speaker PDF](presentation/Airport_Control_System_Speakers.pdf) includes the slides followed by the seven speakers' guide. The audience PDF can be viewed in a browser or on a phone without PowerPoint.

## Limitations

- This is a learning simulator, not a real air traffic control tool.
- It uses a fixed number of runways and simplified flight states.
- Weather conditions are selected manually and are not retrieved from a live service.
- The simulator checks whether a runway is occupied; it does not calculate real flight schedules, separation distances, or aircraft movement.
