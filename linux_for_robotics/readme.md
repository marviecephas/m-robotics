# Linux for Robotics Documentation

This repository contains my foundational documentation on the Linux operating system, which is the master OS that the Robot Operating System (ROS) runs on. Understanding these core commands is essential for any ROS developer.

## 1. The Shell & Terminal
The terminal is the interface used to communicate with the operating system, and the "shell" is the command-line language used to execute those communications. 
* **The Home Directory:** Typically located at `/home/user`, it is universally represented by the tilde character (`~`).

## 2. Navigation & Exploration
Navigating the Linux file system purely through text commands:
* `cd`: Change directory (move into a folder).
* `cd ../../`: Move up two directory levels.
* `ls`: List all visible children (files and folders) in the current directory.
* `ls -a`: List *all* files, including hidden files (files starting with a `.`).

## 3. File & Directory Management
Creating, moving, and destroying data blocks:
* `mkdir`: Create a new directory.
* `touch`: Create a new, empty file.
* `cp`: Copy files or directories to a new location.
* `mv`: Move (or rename) files and directories.
* `rm`: Remove a file permanently.
* `rm -r`: Recursively remove a directory and everything inside it.

## 4. The `vi` Text Editor
`vi` is a terminal-based text editor that operates without a graphical interface.
* **Command Mode:** The default state upon opening. You cannot type text directly in this mode.
* **Insert Mode:** Press `i` to enter Insert Mode, which allows you to type and edit text.
* **Save & Quit:** Press `Esc` to return to Command Mode, then type `:wq` and hit Enter to write (save) the file and quit the editor.

## 5. File Permissions
* `chmod`: Changes the read, write, and execute permissions of a file. This is critical for making bash scripts executable (e.g., `chmod +x script.sh`) so the robotic systems can actually run them.

## 6. Process Management (Foreground vs. Background)
Because robots run multiple sensors and scripts simultaneously, managing terminal processes is mandatory:
* **Foreground:** The default state. A script takes over the terminal until it finishes running.
* **Background (`&`):** Adding an `&` to the end of a command (e.g., `./script.sh &`) runs it in the background, freeing up the terminal for new commands.
* **Process Controls:**
  * `Ctrl + C`: Kills the current foreground process.
  * `Ctrl + Z`: Pauses the foreground process.
  * `bg`: Resumes a paused process in the background.
  * `fg`: Brings a background process to the foreground.
  * `jobs`: Lists all processes currently running in the background.

## 7. Bash Scripting & Environment
Automating terminal tasks using `.sh` scripts:
* **Command-Line Arguments:** Scripts can be written to accept external arguments when executed, allowing them to perform dynamic functions based on user input.
* **`.bashrc` File:** A hidden configuration script that runs exactly once every time a new terminal window is opened (unless forcefully sourced/updated). It is used to set up the environment variables required for ROS.
* **`ssh` (Secure Shell):** Used to securely log into remote machines or the actual robot's internal computer over a network.