# srikumar-appana-srikumar-appana-Synent_task_Basic_level_04-Password_Generator-Srikumar-Appana
I had done the password generator on the online with the help of the vscode 


# Secure Password Generator

A simple web-based password generator built with Python and Flask. Generates strong, random passwords including uppercase letters, lowercase letters, numbers, and special characters.

## Features

- Generates 12-character secure passwords
- Includes all required character types: uppercase, lowercase, numbers, special characters
- Simple web interface
- Uses Python's random module for randomness

## Requirements

- Python 3.14 or higher
- Flask

## Installation

1. Clone or download the project files.
2. Install dependencies:
   ```
   pip install -r requirements.txt
   ```

## Usage

1. Run the application:

   ```
   python main.py
   ```

   (Or use the full Python path if needed: `C:/Users/ASUS/AppData/Local/Python/pythoncore-3.14-64/python.exe main.py`)

2. Open a web browser and navigate to `http://127.0.0.1:5000/`

3. Click the "Generate Password" button to create a new password.

## Project Structure

- `main.py`: Flask application backend
- `templates/index.html`: Web interface
- `requirements.txt`: Python dependencies

## Security Note

This generator uses Python's `random` module, which is suitable for most applications but not cryptographically secure. For production use, consider using `secrets` module instead.
