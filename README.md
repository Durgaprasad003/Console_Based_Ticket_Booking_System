# 🎟️ Ticket Booking System (Java Multithreading Project)

## 📌 Overview

This is a **console-based Ticket Booking System** developed in **Java** to simulate a real-world booking application.

The project demonstrates:

* Java OOP concepts
* Multithreading
* Synchronization
* Booking / Cancellation workflow
* Real-time seat availability
* Clean project structure

It is designed as a beginner-to-intermediate portfolio project for learning **core Java + concurrency concepts**.

---

## 🚀 Features

✅ Book tickets dynamically using customer name and seat count
✅ Cancel tickets using Booking ID
✅ View all current bookings
✅ Check available seats
✅ Thread-safe booking using `synchronized` methods
✅ Auto-generated Booking IDs
✅ Menu-driven console interface

---

## 🛠️ Technologies Used

* Java
* Core Java Collections (`HashMap`)
* Multithreading (`Thread`)
* Synchronization
* OOP Principles

---

## 📂 Project Structure

```text
ticket_booking_system/
│── Main.java
│── TicketSystem.java
│── Booking.java
```

---

## 🧠 Concepts Implemented

### 1. Object-Oriented Programming

* **Booking class** stores booking details
* **TicketSystem class** handles business logic
* Encapsulation using private fields + getters

### 2. Multithreading

Each booking request runs in a separate thread:

```java
Thread t = new Thread(() -> {
    system.bookTicket(name, seats);
});
```

### 3. Synchronization

Used to prevent race conditions when multiple users book simultaneously:

```java
public synchronized void bookTicket(...)
public synchronized void cancelTicket(...)
```

---

## 📋 Menu Options

```text
1. Book Ticket
2. Cancel Ticket
3. View All Bookings
4. View Available Seats
5. Exit
```

---

## 💻 Sample Output

```text
===== Ticket Booking System =====
1. Book Ticket
2. Cancel Ticket
3. View All Bookings
4. View Available Seats
5. Exit

Choose option: 1

Enter Name: Prasad
How many seats: 2

Booking Success
Booking ID: 1001
Remaining Seats: 8
```

---

## 🔁 Booking Flow

1. User enters name
2. User enters required seats
3. System checks availability
4. Booking ID is generated
5. Seats are reduced
6. Booking stored in memory

---

## ❌ Cancellation Flow

1. User enters Booking ID
2. Booking is removed
3. Seats restored automatically

---

## 🔒 Why Synchronization Matters

Without synchronization:

* Duplicate bookings
* Wrong seat count
* Inconsistent data

With synchronization:

* Only one thread updates booking data at a time
* Safe concurrent execution

---

## 📈 Future Improvements

* Seat number selection (`A1`, `A2`, `B3`)
* GUI using JavaFX / Swing
* Database integration (MySQL)
* Login system (Admin / User)
* Booking history export
* REST API using Spring Boot

---

## ▶️ How to Run

```bash
javac *.java
java Main
```

---

## 📚 Learning Outcomes

This project helps practice:

* Java classes and objects
* Constructors
* Collections
* Threads
* Synchronization
* Real-world system design

---

## 👤 Author

Developed by Prasad as part of Java learning 

---

## ⭐ If you like this project

Give it a star on GitHub and improve it further.
