# ParkWise AI – Smart Parking Management System

## Overview

ParkWise AI is a Python-based Smart Parking Management System designed to automate vehicle parking operations using a graphical user interface, QR code technology, digital receipts, and parking history management.

The application allows users to park and remove vehicles, automatically assigns available parking spaces, generates QR codes for vehicle identification, scans QR codes using a webcam, calculates parking fees based on parking duration, and generates PDF receipts upon vehicle exit.

The system also maintains parking history in a JSON database and provides a real-time visual representation of parking space occupancy. ParkWise AI serves as a prototype for intelligent parking solutions used in smart cities, commercial parking facilities, campuses, and autonomous parking systems.

---

# Features

* Graphical user interface using Tkinter
* Automatic parking space allocation
* Real-time parking occupancy visualization
* QR code generation for vehicles
* QR code scanning using webcam
* Parking check-in and check-out management
* Automatic parking fee calculation
* PDF receipt generation
* Parking history management
* JSON-based data storage
* Interactive parking slot information
* Tooltip-based parking details
* Dynamic parking availability updates

---

# Technologies Used

* Python 3
* Tkinter
* OpenCV
* PyZbar
* Pillow
* QRCode
* ReportLab
* JSON

---

# Project Structure

```text
ParkWise-AI/
│
├── parkwise_ai.py
├── parking_history.json
├── README.md
├── requirements.txt
├── CarNumber_qr.png
└── CarNumber_receipt.pdf
```

---

# Installation

## Clone the repository

```bash
git clone https://github.com/Kaushal1525/ParkWise-AI.git
```

## Navigate to the project directory

```bash
cd ParkWise-AI
```

## Install the required dependencies

```bash
pip install -r requirements.txt
```

or

```bash
pip install opencv-python pillow pyzbar qrcode reportlab
```

---

# Running the Project

Execute the application:

```bash
python parkwise_ai.py
```

The application opens the Smart Parking Management dashboard where users can:

* Park a vehicle
* Remove a vehicle
* Scan a QR code
* View parking history
* Monitor parking availability

---

# Working Principle

The system performs the following operations:

1. Initialize the parking management system.
2. Display all available parking spaces.
3. Accept a vehicle registration number.
4. Allocate the nearest available parking space.
5. Generate a unique QR code.
6. Store parking information.
7. Monitor vehicle occupancy.
8. Scan QR codes for vehicle verification.
9. Calculate parking duration and fee.
10. Generate a PDF parking receipt.
11. Update parking history.

---

# System Architecture

```text
Vehicle Entry
      │
      ▼
Vehicle Registration
      │
      ▼
Parking Space Allocation
      │
      ▼
QR Code Generation
      │
      ▼
Parking Database
      │
      ▼
Vehicle Monitoring
      │
      ▼
QR Code Verification
      │
      ▼
Parking Fee Calculation
      │
      ▼
PDF Receipt Generation
      │
      ▼
Vehicle Exit
```

---

# Modules

## Smart Parking Allocation

The system automatically searches for the first available parking space and assigns it to the incoming vehicle.

---

## Parking Dashboard

The dashboard displays:

* Parking slot number
* Occupancy status
* Available parking spaces
* Vehicle information
* Parking history

---

## QR Code Generation

When a vehicle is parked, a unique QR code is generated containing:

* Vehicle registration number
* Assigned parking slot

Generated file:

```text
CARNUMBER_qr.png
```

---

## QR Code Scanner

The built-in webcam scanner:

* Reads QR codes
* Retrieves parking information
* Verifies parked vehicles
* Displays parking status

---

## Parking Fee Calculation

Parking charges are automatically calculated using the total parking duration.

Current pricing:

```text
Parking Fee = Parking Duration × $10 per hour
```

---

## Digital Receipt

Upon vehicle exit, the system generates a PDF receipt containing:

* Vehicle number
* Parking slot
* Entry date
* Entry time
* Exit time
* Parking fee

Generated file:

```text
CARNUMBER_receipt.pdf
```

---

## Parking History

All parking activities are stored in:

```text
parking_history.json
```

Each record contains:

* Vehicle number
* Parking action
* Date
* Time

---

# Output

The application generates:

* Smart parking dashboard
* Vehicle QR code
* Parking history database
* Parking receipt PDF
* Live parking status
* Parking availability information

---

# Applications

* Smart Parking Systems
* Smart Cities
* Shopping Mall Parking
* University Parking Management
* Airport Parking
* Office Parking Automation
* Residential Parking
* Industrial Parking Facilities
* Autonomous Parking Systems
* Intelligent Transportation Systems

---

# Future Enhancements

* Automatic Number Plate Recognition (ANPR)
* AI-based parking slot detection
* IoT parking sensors
* Mobile application integration
* Online reservation system
* Cloud database integration
* Real-time parking analytics
* Digital payment gateway
* Face recognition access control
* RFID vehicle authentication
* Multi-level parking support
* EV charging station management
* Smart navigation to available parking slots
* Autonomous vehicle parking integration

---

# Requirements

* Python 3.8 or later

---

# Dependencies

* opencv-python
* pillow
* pyzbar
* qrcode
* reportlab

---

# Author

Kaushal Jammula

Graduate | Former Vice President @Aprameya | Entrepreneur | Focused - Automotive Systems Specialist | Space Tech Enthusiast | Researcher | Emerging Tech Innovator| Engineering Beyond Limits

GitHub: https://github.com/Kaushal1525
