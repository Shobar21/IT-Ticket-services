# IT Ticket Services

A command-line **Network Support Desk System** written in Python. Users can submit an IT support ticket, check a ticket by its ID, and see all open tickets. Every ticket is saved in a JSON file, so nothing is lost when the program closes.

## Features

- **Submit a new ticket** with an issue type and a short description
- **Automatic priority and status**, set from the issue type (see the table below)
- **Unique ticket ID** (1 to 99) given to every ticket
- **Check a ticket** by its ID to see all its details
- **View open tickets** in one list
- **Saved permanently** in `tickets.json`, with the date and time of each ticket
- **Input checks:** a wrong issue type, an invalid ID, or an empty or damaged JSON file shows a clear message instead of crashing

## Issue types

| Issue type | Priority | Status |
|---|---|---|
| Network Downtime | High | Closed |
| Slow Performance | Medium | In Progress |
| Configuration Change | Low | Open |

## Built with

- Python 3
- Standard library only: `json`, `random` and `datetime` (nothing to install)

## How to run

1. Install [Python 3](https://www.python.org/downloads/).
2. Download or clone this repository.
3. Open a terminal in the project folder and run:

```bash
python main.py
```

## Example

```
--- Network Support Desk System ---
1. Submit a New Ticket
2. Check Ticket Status
3. View Open Tickets
4. Exit
Choose (1 to 4): 1

--- Submit a Ticket ---
Available Issues: Network Downtime, Slow Performance, Configuration Change
Enter issue type: slow performance
Write a short description of the problem: slow networking

Ticket submitted successfully!
Your Ticket ID is: 78
```

Checking the ticket:

```
Choose (1 to 4): 2

--- Check Ticket ---
Enter your Ticket ID: 78

--- Ticket Information ---
Ticket ID: 78
Issue: slow performance
Description: slow networking
Priority: Medium
Status: In Progress
Time: 2026-11-15 18:03:58
```

## How a ticket is stored

Tickets are saved as a list in `tickets.json`:

```json
{
    "id": 78,
    "Issue": "slow performance",
    "Description": "slow networking",
    "Priority": "Medium",
    "Status": "In Progress",
    "Time": "2026-11-15 18:03:58"
}
```

## Project files

```
IT-Ticket-services/
├── main.py        # the whole program (menu, tickets, saving)
├── tickets.json   # saved tickets
└── README.md
```

## Author

Shoba Rohra. [GitHub](https://github.com/Shobar21)
