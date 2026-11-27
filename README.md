# Health Management System

Health Management System is a command-line Python application for recording and retrieving exercise and diet entries for multiple users.

## Features

- Support for three predefined clients
- Add timestamped exercise entries
- Add timestamped diet entries
- Retrieve previously saved entries
- Store records in separate text files

## Tech Stack

- Python
- Standard library file handling
- `datetime` module

## Getting Started

1. Clone the repository:

```bash
git clone https://github.com/sahusaurabh123/Health-management-system.git
cd Health-management-system
```

2. Run the program:

```bash
python health.py
```

## Usage

1. Choose a client:
   - `1` — Saurabh
   - `2` — Tamanna
   - `3` — Babeena
2. Choose whether to log or retrieve records.
3. Choose either exercise or diet.
4. Enter the entry you want to save, or view the existing records.

## Stored Files

The application creates client-specific files such as:

- `Saurabh_exer.txt`
- `Saurabh_diet.txt`
- `Tamanna_exer.txt`
- `Tamanna_diet.txt`
- `Babeena_exer.txt`
- `Babeena_diet.txt`

## Project File

- `health.py` — command-line application logic

## Author

Saurabh Sahu

## License

No license has been specified for this project.
