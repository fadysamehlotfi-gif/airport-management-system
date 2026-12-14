# Airport Management System

A console application in C++ that manages an airport: planes, flights, passengers, bookings and employees.
Built as the Data Structures course project, using hand-written data structures instead of the STL containers.

## Data structures used

| Structure | Where it is used |
|---|---|
| Linked stack | Undo history (undo the last booking) |
| Linked queue | Waiting list / booking order |
| Circular linked list | Pilots (crew) |
| Binary search tree | Flights, ordered by flight number |
| Structs | `Flight`, `Booking`, `BookingRecord`, `Employee` |

## Features

- Add planes and flights
- Book and cancel a ticket
- Undo the last booking
- Search for a passenger
- Add employees, with a separate menu for staff
- Passenger menu and employee menu

## How to run

```
g++ airport.cpp -o airport
./airport
```

On Windows:

```
g++ airport.cpp -o airport.exe
airport.exe
```

## Project structure

Everything is in one file, `airport.cpp`, so it compiles on its own: the data structures first, then the structs, then the functions, then `main`.

## Author

Fady Sameh Lotfi
