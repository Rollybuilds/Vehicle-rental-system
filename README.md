# Vehicle Rental Management System

A simple console-based Vehicle Rental Management System written in Python. It is built using Object-Oriented Programming (OOP) concepts and saves vehicle data and rental records in CSV files.

## What the project does

This project helps a rental shop manage its vehicles. A user can add cars and bikes, rent a vehicle to a customer, return a vehicle, calculate the rental charges, and view all the saved rental records. All data is saved in CSV files, so nothing is lost when the program is closed.

## How the project works

1. When the program starts, it loads the saved vehicles from `vehicles.csv`. If the file does not exist, it starts with an empty shop.
2. A menu is shown and the user selects an option (1 to 7).
3. Each vehicle has a unique ID (starting from 101), a model, a type (Car or Bike), and a rent per day.
4. When a vehicle is rented, the customer name and the number of days are saved with the vehicle, and the total charge is shown. A vehicle that is already rented cannot be rented again.
5. When a vehicle is returned, the program calculates the charge, saves a rental record in `rentals.csv`, and marks the vehicle as available again.
6. The charges are calculated using these rules:
   - **Car:** Rent per day x number of days + a fixed insurance fee of 300.
   - **Bike:** Rent per day x number of days. A 10% discount is given for 5 days or more.
7. The user can also calculate the charge for any vehicle and number of days without renting it.
8. After every change, the vehicle data is saved to `vehicles.csv` automatically. A vehicle that is still rented stays rented when the program is opened again.
9. Invalid input (wrong vehicle ID, empty name, invalid days, renting a rented vehicle, file errors) is handled with exception handling, so the program does not crash.

**Examples:**
- A car with rent 1500 per day, rented for 3 days: 1500 x 3 + 300 = **4800**
- A bike with rent 400 per day, rented for 6 days: 400 x 6 = 2400, minus 10% = **2160**

## How to run the project

**Requirements:** Python 3.8 or above. No extra libraries are needed.

**On your computer:**

```
python vehicle_rental_system.py
```

**On Google Colab:**

1. Paste the code into a cell and run it.
2. Use the menu by typing a number and pressing Enter.
3. Choose option 7 to exit and save. The `vehicles.csv` and `rentals.csv` files will be created in the Colab files panel.

## Classes used

| Class | Type | Purpose |
|---|---|---|
| `RentalError` | Custom exception | Raised when an action cannot be completed (vehicle not found, already rented, not rented, etc.) |
| `Vehicle` | Abstract base class (`abc`) | Defines the common structure and actions (rent, return) for all vehicles, with private attributes and abstract methods `vehicle_type()` and `calculate_charge()` |
| `Car` | Derived class | Inherits from `Vehicle`. Charge = rent x days + insurance fee |
| `Bike` | Derived class | Inherits from `Vehicle`. Charge = rent x days, with a discount for 5 days or more |
| `RentalShop` | Manager class | Stores all vehicles and handles adding, renting, returning, and saving vehicles and rental records |

## Main features implemented

- **Add vehicles:** adds a Car or Bike with an automatic ID
- **Rent vehicles:** rents an available vehicle to a customer for a number of days
- **Return vehicles:** returns a rented vehicle and saves the rental record
- **Calculate rental charges:** shows the charge for any vehicle and number of days
- **Display all vehicles:** lists every vehicle with its rate and status
- **Save rental records:** reads and writes data using `vehicles.csv` and `rentals.csv`

## OOP concepts demonstrated

| Concept | Where it is used |
|---|---|
| Classes & Objects | `Vehicle`, `Car`, `Bike`, `RentalShop` |
| Encapsulation | Private attributes (`__model`, `__rate_per_day`, `__customer`, `__days`) with getters and setters using `@property` |
| Inheritance | `Car` and `Bike` inherit from `Vehicle` |
| Abstraction | `Vehicle` is an abstract class using the `abc` module |
| File Handling | Data is read from and written to `vehicles.csv` and `rentals.csv` |
| Exception Handling | `RentalError`, `FileNotFoundError`, `ValueError`, and `OSError` are handled |

## Program output (Screenshots)

### 1. Main menu
The program shows the menu and asks the user to enter a choice.

![Main Menu](https://github.com/Rollybuilds/Vehicle-rental-system/blob/8b223bbaa6e4a1675a8cdfeb1633f6ba0652dc40/Main%20menu.png)

### 2. Add vehicle (Choice 1)
The user enters the model, type, and rent per day. A vehicle ID is generated.

![Add Vehicle](https://github.com/Rollybuilds/Vehicle-rental-system/blob/8b223bbaa6e4a1675a8cdfeb1633f6ba0652dc40/Add%20vehicle.png)

### 3. Rent vehicle (Choice 2)
The user enters the customer name and the number of days. The total charge is shown.

![Rent Vehicle](https://github.com/Rollybuilds/Vehicle-rental-system/blob/8b223bbaa6e4a1675a8cdfeb1633f6ba0652dc40/Rent%20vehicle.png)

### 4. Return vehicle (Choice 3)
The vehicle is returned, the charge is shown, and the rental record is saved.

![Return Vehicle](https://github.com/Rollybuilds/Vehicle-rental-system/blob/8b223bbaa6e4a1675a8cdfeb1633f6ba0652dc40/Return%20vehicle.png)

### 5. Calculate rental charges (Choice 4)
The user enters a vehicle ID and the number of days, and the charge is displayed.

![Calculate Charges](https://github.com/Rollybuilds/Vehicle-rental-system/blob/8b223bbaa6e4a1675a8cdfeb1633f6ba0652dc40/Calculate%20rental%20charges.png)

### 6. Display all vehicles (Choice 5)
All vehicles are listed with their rate and status (available or rented).

![Display Vehicles](https://github.com/Rollybuilds/Vehicle-rental-system/blob/8b223bbaa6e4a1675a8cdfeb1633f6ba0652dc40/Display%20all%20vehicles.png)

### 7. View rental records (Choice 6)
All saved rental records are displayed with the customer, days, charge, and return date.

![Rental Records](https://github.com/Rollybuilds/Vehicle-rental-system/blob/8b223bbaa6e4a1675a8cdfeb1633f6ba0652dc40/View%20rental%20records.png)

### 8. Exit and save data (Choice 7)
The data is saved and the program closes.

![Exit and Save](https://github.com/Rollybuilds/Vehicle-rental-system/blob/8b223bbaa6e4a1675a8cdfeb1633f6ba0652dc40/Exit%20-%20Goodbye.png)

## Project files

vehicle_rental_system/
├── vehicle_rental_system.py   # main program
├── vehicles.csv               # saved vehicle data
├── rentals.csv                # saved rental records
├── screenshots/               # output screenshots
└── README.md                  # project documentation
