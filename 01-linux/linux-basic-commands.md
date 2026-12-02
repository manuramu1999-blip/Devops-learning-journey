# Linux Basic Commands

This file contains basic Linux commands with practical examples.

## 1. Check Current Directory

```bash
pwd
```
Displays the current working directory.

## 2. List Files

```bash
ls
ls -l
ls -la
```

Displays files and directories.

## 3. Create a Directory

```bash
mkdir devops-practice
```

Creates a new directory.

## 4. Create a File

```bash
touch practice.txt
```

Creates an empty file.

## 5. View File Content

```bash
cat practice.txt
```

Displays file content.

## 6. Copy a File

```bash
cp practice.txt backup.txt
```

Copies a file.

## 7. Rename a File

```bash
mv practice.txt linux-practice.txt
```

Renames a file.

## 8. Delete a File

```bash
rm linux-practice.txt
```

Deletes a file.

## 9. Check Disk Usage

```bash
df -h
```

Displays disk space usage.

## 10. Check Memory Usage

```bash
free -h
```

Displays RAM usage.

## 11. Check Running Processes

```bash
ps aux
```

Displays running processes.

## 12. Check System Uptime

```bash
uptime
```

Displays how long the system has been running.

## 13. Check IP Address

```bash
ip addr
```

Displays network interface information.

## 14. Check Running Services

```bash
systemctl list-units --type=service
```

Lists active services.

## 15. Check Linux Version

```bash
cat /etc/os-release
```

Displays Linux distribution information.

---

**Practice:** Execute these commands on your Linux EC2 instance and understand their outputs.
