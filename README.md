# Hotel Management System

A menu-driven Java console application for managing hotel rooms, guest details, food orders and billing. It demonstrates object-oriented programming and file-based persistence without requiring a database server.

## Features
- View room categories, facilities and availability
- Book and release rooms across four room types
- Record guest information and room-specific food orders
- Generate bills during checkout
- Restore saved hotel information when the application restarts
- Handle invalid operations and unavailable rooms with exceptions

## Technologies and concepts
Java, classes and objects, inheritance, ArrayList, serialization, file I/O, multithreading and exception handling.

## Run locally
Install a Java JDK and clone this repository. From the repository root, run:

```bash
cd Hotel-Management-Project-Java-master
javac Main.java
java Main
```

Follow the prompts in the terminal. Run the program from its project folder so saved hotel records can be loaded on subsequent runs. Use fictional guest data when testing.

## Project files
- [`Main.java`](Hotel-Management-Project-Java-master/Main.java) — console application and data model
- [Original project README](Hotel-Management-Project-Java-master/README.md) — additional project overview
- [License](Hotel-Management-Project-Java-master/LICENSE) — license details supplied with the project

## Learning focus
A practical demonstration of core Java concepts applied to a stateful, menu-driven management system.
