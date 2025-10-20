# Key-Value Store

This is a simple Python-based key-value store that uses an in-memory list of tuples to store data and persists it to a file named `data.db`. It supports basic commands to set and retrieve values.

## Features
- Store key-value pairs in memory
- Persist data to `data.db`
- Retrieve values by key
- Command-line interface for interaction

## Requirements
- Python 3.x

## Setup
1. Download the files:
   - `kvstore.py`: The main Python script
   - `data.db`: The database file (optional, will be created automatically if not present)

2. Open Command Prompt and navigate to the folder containing the files:
   ```bash
   cd path	o\yourolder
   ```

3. Run the script:
   ```bash
   python kvstore.py
   ```

## Usage
Once the script is running, you can enter the following commands:

- `SET key value` — Stores the key-value pair
- `GET key` — Retrieves the value for the given key
- `EXIT` — Exits the program

### Example
```bash
SET name Alice
SET age 30
GET name
GET age
GET missing
EXIT
```

## Notes
- The data is saved in `data.db` using the format `SET key value`.
- If `data.db` exists, it will be loaded automatically when the script starts.

