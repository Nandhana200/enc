# Secure Financial Data Encryption Using Financial Parameter-Based Key Derivation

## Overview
A Flask-based web app for secure storage and encryption of financial transactions using PBKDF2 and AES, with SQLite as the backend.

## Features
- Login & authentication
- DashCREATE DATABASE secure_finance;
\c secure_finance
CREATE TABLE transactions (
    id SERIAL PRIMARY KEY,
    details BYTEA NOT NULL,
    salt BYTEA NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);board with encrypted transactions
- Add new transaction (encryption)
- Decrypt transaction (with correct parameters)
- Simple, modern UI

## Setup
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. No database setup required. The app will create an `finance.db` SQLite file automatically on first run.
3. Run the app:
   ```bash
   python run.py
   ```

## Usage
- Login with any username/password (demo)
- Add transactions, view dashboard, decrypt with correct parameters

## Security Notes
- For demo, user authentication is basic. Use Flask-Login for production.
- Encryption uses PBKDF2 (SHA-256) and AES (CFB).
- Salt and IV are random per transaction.
