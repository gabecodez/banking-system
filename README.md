# Banking System

A Python command-line banking simulator for account operations, transaction history, and balance plots.

## Run locally

Use Python 3.10 or newer. Install Matplotlib with `python -m pip install matplotlib`, then run `python main.py` from the repository root.

## Development

`classes/` holds the account and transaction models. `functions/interface.py` handles prompts and `functions/account_display_functions.py` renders history. Smoke-test creating an account, making a deposit and withdrawal, and displaying its history. Accounts are held in memory for the session.
