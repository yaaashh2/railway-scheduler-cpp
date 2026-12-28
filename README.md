# Railway Transit & Maintenance Scheduler (C++)

An object-oriented C++ console application for scheduling passenger and freight trains, calculating maintenance block delays using runtime polymorphism, and persisting schedules to disk.

## Demo

![Railway Scheduler CLI Demo](docs/demo.png)

## Key OOP & Systems Concepts

- **Abstraction & Inheritance:** `Train` abstract base class defines the common interface (`calculateDelay`, `getType`, `display`, `toFileRecord`).
- **Polymorphism:**
  - `PassengerTrain` receives priority and absorbs half of a maintenance block delay (`(blockDuration + 1) / 2`).
  - `FreightTrain` absorbs the full maintenance block duration (`blockDuration`).
- **Encapsulation & RAII:** `SystemManager` owns `std::vector<std::unique_ptr<Train>>` and handles pipe-delimited persistence in `schedules.txt`.

## Menu Features

1. Add a new train (`Passenger` or `Freight`)
2. View all scheduled trains
3. Apply a maintenance block duration (minutes) across scheduled trains
4. Save and exit

## Build & Run

```bash
g++ -std=c++17 -Wall -Wextra main.cpp -o railway_scheduler
./railway_scheduler
```

On Windows PowerShell:

```powershell
g++ -std=c++17 -Wall -Wextra main.cpp -o railway_scheduler.exe
.\railway_scheduler.exe
```

## License

[MIT](LICENSE)
