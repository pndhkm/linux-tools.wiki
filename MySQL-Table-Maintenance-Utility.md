## **Features**

- Check table integrity and display unique log messages  
- Repair corrupted MyISAM tables  
- Convert MyISAM tables to InnoDB with confirmation prompt  
- Automatically detect table engine type  
- Works with `.my.cnf` (no password prompt)  
- Logs all actions to `/var/log/mysql_table_maint.log`



## **Quick Run**

Example:

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/pndhkm/linux-tools/main/mysql_table_maint.sh) exampledb/exampletable
```

---

## **Usage**

Basic syntax:

```bash
mysql_table_maint.sh <database>/<table>
```

Example:

```bash
mysql_table_maint.sh exampledb/exampletable
```

If the file is in your `$PATH`:

```bash
chmod +x /usr/local/bin/mysql_table_maint.sh
mysql_table_maint.sh exampledb/exampletable
```

---

## **Interactive Menu**

When executed, you’ll see:

```
Select action for exampledb.exampletable:
1) Check table 
2) Repair table
3) Convert to InnoDB
0) Exit
```

---

### **Option 1 – Check Table**

Performs an integrity check:

```sql
CHECK TABLE `exampletable` EXTENDED;
```

Displays only **unique** error or warning messages from the output.

Example:

```
Checking exampledb.exampletable ...
Unique log messages:
Error : Table is marked as crashed and should be repaired
```

---

### **Option 2 – Repair Table**

Executes:

```sql
REPAIR TABLE `exampletable`;
```

* Works only on **MyISAM** tables
* Automatically skipped for **InnoDB**

---

### **Option 3 – Convert to InnoDB**

Executes:

```sql
ALTER TABLE `exampletable` ENGINE=InnoDB;
```

If already InnoDB, the script asks:

```
Table is already InnoDB. No conversion needed.
```

---

### **Option 0 – Exit**

Stops execution safely and returns to shell.

---

## **Logging**

Logs are written to:

```
/var/log/mysql_table_maint.log
```

Each operation includes a timestamp, database name, and action performed.

Example:

```
[2025-10-21 14:35:12] Checked table: exampledb.exampletable
[2025-10-21 14:36:20] Repaired table: exampledb.exampletable
```

---

## **Requirements**

* MySQL or MariaDB client installed
* Root or administrative privileges
* `.my.cnf` configured for local access:

```ini
[client]
user=root
password=yourpassword
```

