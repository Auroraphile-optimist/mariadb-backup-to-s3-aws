# 🚀 Automated MariaDB Backup to Amazon S3 (AWS)

This project demonstrates a **production-style automated backup pipeline** where MariaDB databases running on an AWS EC2 instance are backed up and securely synchronized to Amazon S3 using **IAM Role–based authentication**.

---

## 📌 Features

- Automated MariaDB backups using `mysqldump`
- Compressed backups with timestamps
- Secure S3 access using IAM Role (no access keys)
- AWS CLI–based synchronization
- Daily automation using cron
- Amazon Linux 2023 compatible

---

## 🏗 Architecture Overview

EC2 (MariaDB)  
→ Shell Script (`mysqldump`)  
→ Local Backup Directory  
→ AWS CLI (IAM Role)  
→ Amazon S3  

---

## 🛠 Tech Stack

- AWS EC2
- Amazon S3
- IAM Role
- Amazon Linux 2023
- MariaDB 10.5
- Bash scripting
- Cron

---

## 📂 Backup Script

```bash
#!/bin/bash

DATE=$(date +%F-%H-%M-%S)
BACKUP_DIR="/var/backups/mariadb"
DB_USER="root"
DB_PASS="<password>"

mysqldump -u "$DB_USER" -p"$DB_PASS" --all-databases \
| gzip > "$BACKUP_DIR/mariadb-backup-$DATE.sql.gz"
