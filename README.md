# Server Inventory Reporter

## Overview
This is a practical Python project designed for system administrators and infrastructure learners.

The tool reads server inventory data from a JSON file and generates a structured summary report showing:
- Total number of servers
- OS-wise breakdown
- Role-wise breakdown
- Status-wise breakdown
- Environment-wise breakdown
- Detailed server listing

It also exports the server inventory to CSV format.

---

## Why I Built This
I built this project to improve my Python skills while working on a real-world infrastructure use case.

In many IT environments, maintaining and summarizing server inventory is a common operational task. This project reflects how infrastructure data can be structured, analyzed, and reported.

---

## Features
- Reads server inventory from JSON
- Counts operating systems
- Counts server roles
- Counts active/inactive status
- Counts environments (prod/dev/test)
- Displays detailed server list
- Saves text report
- Exports CSV report

---

## Project Structure
server-inventory-reporter/
│
├── inventory_reporter.py
├── inventory.json
├── sample_report.txt
├── inventory_report.csv
└── README.md

---

## Sample Input
```json
{
  "servers": [
    {
      "name": "web01",
      "os": "Ubuntu",
      "role": "web",
      "status": "active",
      "environment": "prod",
      "ip": "192.168.1.10"
    }
  ]
}