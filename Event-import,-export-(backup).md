# Event import/export/backup

* Single file events (.qbe extension) are SQLite files. They can be used for backup purposes.
* SQL events can be exported to *.qbe file.
* qbe file can be imported as SQL event

## Event backup
* single file - copy qbe file
* SQL server - __File/Export/Event (*.qbe)__, export event to qbe file

<img width="236" height="116" alt="image" src="https://github.com/user-attachments/assets/ce04475e-34b9-4feb-b371-638bc460a2b8" />

## Event restore
* single file - open qbe file
* SQL server - __File/Import/Event (*.qbe)__, import qbe file when connected to SQL server. Currently opened event is not rewritten by imported data, the new event is created and opened after successful import.

<img width="253" height="166" alt="image" src="https://github.com/user-attachments/assets/d2611164-e583-4abd-8973-1ce1036dd628" />