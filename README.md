# Smart Cinema System

A Python-based cinema management and ticket booking system built as a **Computer Science A** final project. It supports movie management, interactive seat mapping, smart pricing, concessions ordering, and invoice generation using file-based persistence.

## Features

- **Customer Booking (`booking.py`)** – Book tickets, track bookings, and generate invoices.
- **Admin Dashboard (`admin.py`)** – Manage movies, showtimes, and cinema operations.
- **Movie Management (`movie.py`)** – Add, update, and remove movies (automatically cleans up associated layout files when a movie is deleted).
- **Interactive Seat Map (`seatmap.py`)** – Displays cinema seating layouts from the `layouts/` directory with cinema branding.
- **Smart Pricing (`smartPricing.py`)** – Dynamic ticket pricing logic.
- **Concessions / Food Ordering (`food.py`)** – Add food and drink items to a booking.
- **File-Based Persistence** – Stores data locally in `movies.txt`, `bookings.txt`, and `last_id.txt`.

## Project Structure

```text
Smart-Cinema-System/
├── main.py                    # Application entry point
├── admin.py                   # Admin-side features and controls
├── booking.py                 # Ticket booking and invoice generation
├── movie.py                   # Movie CRUD and layout file cleanup
├── seatmap.py                 # Seat map display logic
├── smartPricing.py            # Smart/dynamic pricing calculations
├── food.py                    # Food and concession ordering
├── utils.py                   # Shared helper utilities
├── layouts/                   # Theater seat layout files
├── movies.txt                 # Saved movie records
├── bookings.txt               # Saved booking records
├── last_id.txt                # Tracks the last assigned ID
└── CS A - FinalProject .pdf   # Project documentation / specification
```

## Getting Started

### Prerequisites
- Python 3.x

### Running the Project
1. Clone the repository:
   ```bash
   git clone [https://github.com/aurora-llin/Smart-Cinema-System.git](https://github.com/aurora-llin/Smart-Cinema-System.git)
   cd Smart-Cinema-System
   ```
2. Run the main program:
   ```bash
   python main.py
   ```

> **Note:** Make sure `layouts/`, `movies.txt`, `bookings.txt`, and `last_id.txt` remain in the same directory as `main.py` so the program can read and update records properly.

## Project Details
- **Language:** Python (100%)
- **Documentation:** See `CS A - FinalProject .pdf` in the repository for full project details and specifications.
