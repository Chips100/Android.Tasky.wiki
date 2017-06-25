# Global Rules
* All tables have a column **Id** of type _Integer_ as the _primary key_.
* All columns are not nullable unless explicitly marked as **NULLABLE**.

# Tables
## Task
* Title: TEXT
* CreatedOn: INTEGER (Date)
* DoneOn: INTEGER (Date)
* Priority: INTEGER
* PostponedUntil: INTEGER (Date) NULLABLE
* CreatedFromRecurringTaskId INTEGER NULLABLE REFERENCES RecurringTask(Id)
* DueDate: INTEGER (Date) NULLABLE (NULL means always due; only important when created in advance from a recurring task.)
## RecurringTask
* Title: TEXT
* StartDate INTEGER (Date)
* EndDate: INTEGER (Date) NULLABLE (NULL means running infinitely.)
* Interval: INTEGER
* IntervalUnit: INTEGER (Identifies an enum value defined in the application.)
