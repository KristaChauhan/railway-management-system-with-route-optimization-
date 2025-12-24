# Smart Railway Management System 🚉

A comprehensive railway management solution built using **Graph Data Structures** and **Dijkstra’s Algorithm**. This system optimizes route finding, estimates fares based on distance and class, and manages user-specific booking workflows.

## Features

### Core Logic & Pathfinding
* **Graph-Based Navigation:** Stations are represented as nodes and tracks as weighted edges.
* **Dijkstra's Algorithm:** Calculates the absolute shortest path between any two stations.
* **Fare Estimation:** Dynamic pricing based on distance and four different ticket classes.
* **Time Estimation:** Provides travel time predictions based on route distance.

### User Management
* **Secure Authentication:** User registration and login functionality.
* **Personal Dashboard:** View booking history and manage active tickets.

### Booking System
* **Ticket Booking:** Seamless booking process with passenger details.
* **Cancellation:** Ability to cancel existing bookings via unique ticket numbers.

---

##  Technical Stack
* **Language:** [e.g., C++ / Java / Python]
* **Data Structures:** Weighted Graphs, Adjacency Lists/Matrices, Priority Queues (for Dijkstra).
* **Algorithms:** Dijkstra's Shortest Path Algorithm.

---

## How to Use

### 1. General Access (No Login Required)
* **View All Stations:** Select **Option 3** from the main menu to see all available stations and their corresponding indices.
* **Quick Fare Check:** Select **Option 4** to check distance, route, and fare without logging in.

### 2. User Functions (Login Required)
To access the full suite of features, **Register (Option 1)** and **Login (Option 2)**. Once authenticated, you can:

| Option | Action | Description |
| :--- | :--- | :--- |
| **2** | Find Shortest Paths | View all possible destinations from a specific station. |
| **3** | Route & Fare | Detailed pathfinding between two specific stations. |
| **4** | Book a Ticket | Register passenger details and secure a seat. |
| **5** | View Bookings | See a history of all active and cancelled tickets. |
| **6** | Cancel Booking | Nullify a ticket using its unique ID. |

---

##  Running the Project

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/yourusername/smart-railway-management.git](https://github.com/yourusername/smart-railway-management.git)
