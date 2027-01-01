
# Lesson 03: Linux File Management

## 1. Learning Objectives

Learn how to create, read, copy, rename, inspect and search files.

## 2. Commands Practised

| Command | Purpose |
|---|---|
| touch | Create an empty file |
| cat | Display file contents |
| nano | Edit files |
| cp | Copy files |
| mv | Move or rename files |
| rm | Remove files |
| file | Identify file type |
| stat | Display metadata |
| find | Search for files |
| head | Display first lines |
| tail | Display last lines |

## 3. Practical Activity

Created introduction.txt.

Added training information using nano.

Created a backup using cp.

Renamed backup using mv.

Inspected the file using file and stat.

Located the file using find.

Displayed contents using cat, head and tail.

## 4. Important Observation

Linux commands are case-sensitive.

A space is required between a command and its options.

Correct:
ls -l

Incorrect:
ls-l

## 5. File Permissions Observation

Example:

-rw-r--r--

This represents:
- Owner: Read and write
- Group: Read
- Others: Read

Detailed permissions will be covered in a separate lesson.

## 6. Real-World Application

File management is essential for:

- SSL certificate installation
- Private key management
- Server configuration
- Log analysis
- Application deployment
- Backup management

## 7. Security Reminder

Never expose production private keys or credentials.
Use lab-generated certificates for practice.
