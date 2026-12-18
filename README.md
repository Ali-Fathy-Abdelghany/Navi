# NAVI – Smart Last-Mile Delivery Optimization System

**NAVI** is an intelligent last-mile delivery management and route optimization system designed to improve delivery operations through automated route planning, real-time tracking, and AI-powered risk prediction.

## Project Overview

Last-mile delivery is one of the most challenging stages of the logistics process. Delivery companies often face difficulties such as inefficient routes, increasing transportation costs, delivery delays, vehicle capacity limitations, and changing customer requirements.

NAVI aims to address these challenges by providing a centralized platform that helps delivery dispatchers plan, optimize, monitor, and manage delivery operations efficiently.

The system focuses on the **Capacitated Vehicle Routing Problem with Time Windows (CVRPTW)**, considering important operational constraints such as:

- Vehicle capacity limitations.
- Customer delivery time windows.
- Vehicle working shifts.
- Delivery service times.
- Road-based travel distances and estimated travel times.

## Key Features

### 1. Intelligent Route Optimization
NAVI generates optimized delivery routes based on active orders, available vehicles, and operational constraints. It uses road-network distance and travel-time data to create practical delivery plans.

### 2. AI-Based Delivery Risk Prediction
The system aims to predict potential delivery delays and failures using machine learning. Risk predictions can help evaluate delivery plans and support better operational decisions.

### 3. Dispatcher-Controlled Planning
The Dispatcher reviews alternative route plans, compares their performance, and selects and approves the final plan. Drivers receive only the approved assignments and do not choose between alternative routes.

### 4. Live Delivery Tracking
NAVI provides live GPS tracking and delivery-status monitoring, allowing dispatchers to follow delivery progress and monitor driver activities.

### 5. Dynamic Re-Optimization
When an order is cancelled, the system records the cancellation, creates a new planning revision, and re-optimizes the remaining active orders based on the available fleet. Updated assignments are published only after Dispatcher approval and final validation.

### 6. Driver Application
Drivers can access their assigned deliveries, view the approved stop sequence, update delivery statuses, report delivery failures, and share their current GPS location. Previously synchronized assignments can also be viewed offline.

## Main System Users

- **Dispatcher:** Manages delivery planning, reviews route alternatives, approves plans, monitors drivers, and handles order cancellations.
- **Driver:** Receives approved delivery assignments, executes routes, updates delivery statuses, and shares GPS location.

## Technologies & Tools

The project design and implementation direction include:

- **Backend:** Python, FastAPI.
- **Route Optimization:** PyVRP.
- **Road Network & Routing Data:** OpenStreetMap and OSRM.
- **Database:** Relational database design (final technology selection is subject to the project architecture).
- **Frontend:** Web-based Dispatcher Dashboard and Driver Application.
- **Machine Learning:** Delivery delay and failure risk prediction.

## Project Documentation

The complete project documentation, including requirements analysis, system design, diagrams, and technical details, is available through Overleaf:

[**View NAVI Project Documentation**](https://www.overleaf.com/project/6b16e4b2ff9194e6fcc60d5e/share#67367101d4ff1d25b411852dcf5c3be97a55c15884ebcadb)

## Project Goal

NAVI aims to make last-mile delivery operations more efficient, reliable, and manageable by combining mathematical route optimization, machine learning-based risk prediction, and real-time delivery monitoring in one integrated system.

---

**NAVI – Smarter Routes. Better Deliveries.**
