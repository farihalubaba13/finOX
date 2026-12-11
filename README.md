# finOX

![finOX wordmark](assets/finox_wordmark.png)

finOX is a Windows desktop application designed to help families manage their finances in Bangladeshi taka (BDT). It brings together income and expenses, family members, savings goals, emergency funds, loans, automatic budgeting, investment checking, and monthly reports in one place.

finOX works completely offline. All application data is stored in a local SQLite database on the computer where the application is running.

## Features

- **Dashboard**: Shows a summary of the current month's finances, including total spending and the remaining available amount.
- **Income & Expenses**: Record income by earner and type. For foreign-currency income, users can enter the exchange rate manually. Users can also record expenses, use the Daily Tracker, and manage Recurring Bills. The expense form can suggest a category based on the words in the description.
- **Family**: Add family members with or without their own login accounts. Users can also connect accounts to a family using a family code.
- **Goals & Savings**: Create savings goals with a target amount, deadline, and priority. Users can also manage an emergency fund and record loans. Each loan's monthly instalment (EMI) is automatically added to Recurring Bills.
- **Investment Advisor**: Check whether an investment is suitable based on actual savings. The result can be *Recommended*, *Proceed with Caution*, or *Not Recommended*. It also shows the reasons behind the result and a safe maximum investment amount.
- **Budget Engine**: Automatically calculates the budget in a fixed order: income, bills, emergency fund, goals, spending categories, and final rounding to make sure every taka is assigned. Each budget receives a score from 0 to 100 and is saved as a new version.
- **Custom Budget**: Create a separate budget for any specific purpose.
- **Event Planner**: Plan group events, add costs and participants, and split expenses among the participants.
- **Reports & Rewards**: View monthly financial history, receive alerts when spending becomes high, earn badges, and export reports as PDF or Excel files.
- **Settings**: Manage budget options, living-cost figures, passwords, and account deletion.
- **Admin Panel** (administrator only): Manage users by resetting passwords, blocking, deleting or restoring accounts, and changing roles. Administrators can also view system statistics, compare families, update cost-of-living data, and check the activity log.
- **Security**: Passwords are stored as bcrypt hashes. An account is locked for 5 minutes after five incorrect password attempts in a row.
- **Bengali Text**: The Noto Sans Bengali font is included with the project to support Bengali text throughout the application.

## Technologies

| Area | Technology |
|---|---|
| Language | Python (the development environment used Python 3.14.10) |
| User Interface | PyQt6 |
| Database | SQLite (built into Python), with automatic, data-safe migrations |
| Password Hashing | bcrypt |
| Charts | matplotlib |
| PDF and Excel Export | reportlab, openpyxl |
| Testing | pytest |
| Windows Packaging | PyInstaller (`.exe`) and Inno Setup 6 (installer) |

## Project Structure

```text
finOX/
├── main.py                 # Entry point: python main.py
├── requirements.txt        # Python packages used by the project
├── pytest.ini              # Test settings
├── finOX.spec              # PyInstaller build recipe
├── build_installer.bat     # Runs the tests and builds the .exe and installer
├── make_demo_data.py       # Creates a demo database for trying every feature
├── restore_my_data.py      # Restores the original database after demo testing
├── assets/                 # Logos, icons (Lucide), fonts (Inter, Noto Sans Bengali)
├── database/               # SQLite schema, connection and migrations, seed data
├── docs/                   # Design notes, data sources, demo account guide
├── engine/                 # Budget and investment calculation logic
├── gui/                    # PyQt6 windows, styles, tables, dialogs
│   └── pages/              # One file for each sidebar page
├── installer/              # Inno Setup script and Windows version information
├── service/                # Business logic: accounts, budget, income, expenses, goals, admin
├── tests/                  # Automated tests
├── test_files/             # Sample files for CSV import and profile photos
└── utils/                  # Paths, error types, report exporter
```

## Getting Started (Windows)

1. Download and install Python 3 from [python.org](https://www.python.org/downloads/). During installation, make sure to select **Add python.exe to PATH**.
2. Download or clone this repository, then open a terminal in the project folder.
3. Create a virtual environment and install the required packages:

   ```powershell
   python -m venv venv
   venv\Scripts\activate
   python -m pip install -r requirements.txt
   ```

4. Run the application:

   ```powershell
   python main.py
   ```

On the first run, finOX creates its database and a separate administrator account. The administrator must set a new password when signing in with the default password for the first time. Regular users can create their own accounts from the sign-up screen.

### Trying the App with Demo Data

To try the application with sample data, first close finOX and run:

```powershell
python make_demo_data.py
```

This creates a demo database containing sample families so that users can explore all the features. The existing database is not deleted. Instead, it is moved to a `database\backup_<date-time>` folder.

The demo account details are available in [docs/DEMO_ACCOUNTS.md](docs/DEMO_ACCOUNTS.md).

To restore your original data, close finOX and run:

```powershell
python restore_my_data.py
```

## Where the Data Is Stored

| How You Run finOX | Database Location |
|---|---|
| `python main.py` (from the project folder) | `database\finox.db` inside the project folder |
| Installed `finOX.exe` | `%APPDATA%\finOX\finox.db` |

The database file is not included in this repository. When the application starts, it automatically applies any required schema updates.

These updates may add tables or columns and fill in missing values. Existing database rows are not deleted during these migrations.

## Running the Tests

Run the following command from the project folder:

```powershell
python -m pytest tests -q
```

The test suite contains 23 tests: 17 for the budget engine and 6 for the investment engine.

To check whether all application pages load correctly, run:

```powershell
python main.py --selftest
```

If the check passes, the application should print:

```text
finOX self-test OK
```

## Building the Windows App and Installer

Run `build_installer.bat` from the project folder.

The script installs the required packages, runs the tests, and builds the application at:

```text
dist\finOX\finOX.exe
```

If Inno Setup 6 is installed, the script also creates the installer at:

```text
installer\Output\finOX_Setup_2.1.0.exe
```

## Documentation

- [docs/DEMO_ACCOUNTS.md](docs/DEMO_ACCOUNTS.md): Contains the demo account details and explains what each account can show.
- [docs/DATA_SOURCES.md](docs/DATA_SOURCES.md): Explains the sources of the Bangladesh-related figures and identifies which values are estimates used by finOX.

## Known Limitations

- The application is designed for Windows. The build script and database location also follow Windows conventions.
- finOX does not fetch live exchange rates. Users must enter the exchange rate manually when recording foreign-currency income.
- Cost-of-living and basic-food figures are estimates. The application labels them as estimates, and both administrators and users can change them.
- All data is stored on one computer. There is no cloud backup or data synchronisation, so users should back up the database file regularly.
- Automated tests currently cover only the budget and investment engines.

## Authors

Developed as a course project at the Bangladesh University of Business and Technology (BUBT), Department of Computer Science and Engineering, by **Fariha Lubaba**.

## Acknowledgements

- **Inter font and Noto Sans Bengali font**: Distributed under the SIL Open Font License. The licence texts are available in `assets/fonts/`.
- **Lucide icons**: Distributed under the ISC License. The licence text is available in `assets/icons/`.

## License

No open-source license has been selected for this project yet. Until a license is added, others do not have permission to reuse or redistribute this code.
