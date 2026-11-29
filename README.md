Accounting_Group2

An offline desktop accounting app for BSIT 2nd Year, 1st Semester, Group 2.

It teaches the accounting cycle. Users can record journal entries, and the app automatically builds the Ledger and a 12-column Worksheet from those entries.





FEATURES

Journal - Add, edit, delete, and search journal entries. Supports adjusting entries and custom accounts.

Ledger - View one account or all accounts with activity and subtotals.

Worksheet - Includes Trial Balance, Adjustments, Adjusted Trial Balance, Income Statement, Owner's Equity, and Balance Sheet columns.

Export - Export Journal, Ledger, and Worksheet to CSV. Export Worksheet to Excel and PDF.

Safety - Automatic saving, timestamped backups, corrupted-file protection, Validate Data, and Backup Manager.





REQUIREMENTS

Python 3.10 or newer.

Tkinter (included with standard Python installers).

Optional: openpyxl for Excel export.

Optional: reportlab for PDF export.





RUN

python main.py





YOUR DATA

Entries are automatically saved in accounting_data.json.

Backups are created automatically before saving.

Only the newest 20 backups are kept.

Corrupted data files are preserved and not automatically deleted.

To restore a backup, close the app and rename the backup file to accounting_data.json.





PROJECT LAYOUT

main.py - Main application, menus, and exports.

constants.py - Account types and formatting.

data.py - Loading, saving, and backups.

journal_tab.py - Journal form.

journal_table.py - Journal table.

ledger_tab.py - Ledger screen.

worksheet_tab.py - Worksheet screen and exports.

grid_table.py - Worksheet table.

style.py - Application design.

about_tab.py - About information.





MORE DOCUMENTATION

PRODUCT.md - What the app does.

ARCHITECTURE.md - How the app is built.

DESIGN.md - Application design rules.
