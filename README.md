# 🏨 Hotel Management System (C++ Project)

This is a simple **Hotel Management System** written in **C++**.
The project demonstrates the use of **Object-Oriented Programming (OOP)** concepts such as **classes, file handling, and encapsulation**.

It allows hotel staff to:

* Book rooms
* View customer details
* Display all booked rooms
* Modify or delete customer records

---

## 📌 Features

* **Room Booking** → Add customer details and assign rooms.
* **Customer Records** → Search and display stored records by room number.
* **Room Information** → List all rooms with customer details.
* **Edit Records** → Modify or delete existing bookings.
* **File Handling** → Stores all customer details in `Record.dat`.

---

## 🛠️ Technologies Used

* **Language**: C++
* **Header Files**:

  * `<iostream>` – Input/Output operations
  * `<fstream>` – File handling (read/write records)
  * `<conio.h>` – For `getch()` and input handling
  * `<windows.h>` / `<dos.h>` – For system commands and screen control

---

## 🚀 How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/your-username/hotel-management-system.git
   ```
2. Open the project in an IDE (like **Dev C++**, **Code::Blocks**, or **Visual Studio**).
3. Compile and run:

   ```bash
   g++ hotel.cpp -o hotel
   ./hotel
   ```
4. Use the main menu to interact with the system.

---

## 📂 File Structure

```
Hotel-Management-System/
│
├── hotel.cpp        # Main source code
├── Record.dat       # File storing customer records (created automatically)
├── README.md        # Project documentation
```

## ⚠️ Note

* This project is built for **educational purposes** only.
* Not intended for production use in real hotels.
* Works only on **Windows** due to `<windows.h>` and `<conio.h>` dependencies.

---

## 📷 Preview

(Main menu on running the program:)
 
```
*************
* MAIN MENU *
*************

1. Book A Room
2. Customer Record
3. Rooms Information
4. Edit Record
5. Exit
```
