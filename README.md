# Insurance Asset Manager

A simple command-line application written in C that allows users to manage financial assets, record their monetary values, assign risk ratings, and calculate total portfolio value.

This project demonstrates fundamental C programming concepts through a practical financial and insurance-related application.

## Project Overview

The Insurance Asset Manager is designed to simulate a basic asset management system. Users can interact with a terminal-based menu to add assets, view existing records, and calculate the combined value of their asset portfolio.

Each asset contains three key attributes:

- **Asset Name:** The name or description of the asset.
- **Asset Value:** The monetary value of the asset, recorded in GBP (£).
- **Risk Rating:** A numerical risk assessment from 1 to 10, where 10 represents the highest risk.

## Features

- **Add Assets:** Register new assets with a name, monetary value and risk rating.
- **View Assets:** Display all recorded assets and their associated information.
- **Portfolio Valuation:** Calculate the combined monetary value of all registered assets.
- **Risk Classification:** Assign a risk rating to each asset.
- **Command-Line Interface:** Navigate the application through an interactive terminal menu.

## Technologies Used

- **Programming Language:** C
- **Compiler:** GCC
- **Development Environment:** macOS Terminal
- **Libraries:** stdio.h, stdlib.h, string.h

## Project Structure

```text
Insurance-Asset-Manager/
│
├── assetmanager.c
└── README.md
```

## Installation and Execution

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/Insurance-Asset-Manager.git
```

### 2. Navigate to the project directory

```bash
cd Insurance-Asset-Manager
```

### 3. Compile the program

Using GCC:

```bash
gcc assetmanager.c -o assetmanager
```

### 4. Run the application

```bash
./assetmanager
```

## Example Application Menu

```text
--- Insurance Asset Manager ---

1. Add an Asset
2. List Assets
3. Calculate Total Asset Value
4. Exit

Enter your choice:
```

## Technical Concepts Demonstrated

This project explores several fundamental programming concepts:

- **Structures:** Using C structures (`struct`) to represent financial assets.
- **Arrays:** Storing and managing multiple asset records.
- **Pointers:** Passing asset counts by reference to update records.
- **Functions:** Separating application functionality into reusable functions.
- **Loops and Conditional Logic:** Implementing interactive menus and application flow.
- **Input Handling:** Collecting and processing user input through the terminal.

## Future Improvements

Potential extensions to the project include:

- Persistent data storage using CSV files.
- Editing and deleting existing assets.
- Portfolio risk calculations based on individual asset ratings.
- Asset categorisation by financial instrument.
- Portfolio reporting and statistical analysis.
- Integration with Python for financial data analysis.

## Project Status

**Version 1.0 – Initial Development**

This is an introductory C programming project exploring the foundations of financial asset management and risk classification.
