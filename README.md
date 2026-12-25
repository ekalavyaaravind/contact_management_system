# Contact Book (Python CLI)

A simple command-line Contact Management application written in Python. It allows you to store, view, search, update, and delete contacts using an interactive menu.

## Features

- **View all contacts** – Displays all saved names and phone numbers.
- **Add a contact** – Adds a new person and their phone number to the contact list.
- **Search a contact** – Looks up a contact's phone number by name.
- **Update a contact** – Updates the phone number of an existing contact.
- **Delete a contact** – Removes a contact from the list.
- **Interactive CLI menu** – Loops continuously until you choose to exit.

## Prerequisites

- Python 3.x installed on your system.

## Getting Started

1. Clone or download this repository.
2. Open a terminal in the project folder and run the script (replace `main.py` with your filename):

```bash
python main.py
```

## Usage

When you run the program, you will see the main menu:

```text
Which function do you want to use?
1. View all contacts
2. Add a contact
3. Search a contact
4. Delete a contact
5. Update a contact
6. Exit
Enter the number of the function only:
```

Enter a number from `1` to `6` to perform the corresponding action.

## Functions Overview

| Function | Description |
| :--- | :--- |
| `view_contact()` | Prints all contacts stored in the dictionary. |
| `add_contact()` | Prompts for a name and phone number and adds them to `contact`. |
| `search_contact()` | Searches for a contact by name and displays their number. |
| `delete_contact()` | Deletes a specified contact by name if it exists. |
| `update_contact()` | Updates the phone number for an existing contact. |
| `mainmenu()` | Runs the main menu loop and handles user input. |

## Note

Contacts are stored in memory using a Python dictionary, so any changes made during a session will reset once the program exits.

## Future Improvements

- Save contacts to a file (JSON or CSV) for persistent storage.
- Add input validation for menu choices and phone numbers.
- Support case-insensitive contact search.
