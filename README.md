# 🐧 Mini Shell (msh)

## 📌 Project Description

Mini Shell (msh) is a minimalistic Linux command-line shell developed using the **C programming language** as part of the Linux Internals module at **Emertxe Information Technology**.

The project aims to understand and implement Linux system calls, process creation, process synchronization, signal handling, command execution, job control, and inter-process communication using pipes.

## 🎯 Objectives

- Understand Linux process management and system calls.
- Implement command parsing and execution.
- Handle signals and process synchronization.
- Manage foreground and background processes.
- Implement inter-process communication using pipes.

## ✨ Features

### 🖥️ 1. Command Prompt
- Displays the default prompt as `msh>`.
- Supports customizable prompts using the `PS1` environment variable.
- Re-displays the prompt when an empty command is entered.

### ⚙️ 2. Command Execution
- Executes external Linux commands using child processes.
- Uses `fork()` and `execvp()` for process creation and execution.
- Uses `waitpid()` to synchronize parent and child processes.

### 🔑 3. Special Variables
- `$?` – Displays the exit status of the last executed command.
- `$$` – Displays the PID of the Mini Shell.
- `$SHELL` – Displays the Mini Shell executable path.

### 🚦 4. Signal Handling
- **Ctrl+C (SIGINT):** Sends an interrupt signal to the foreground process.
- **Ctrl+Z (SIGTSTP):** Suspends the foreground process and displays its PID.
- Handles signals when no foreground process is running.

### 🛠️ 5. Built-in Commands
- `exit` – Terminates the Mini Shell.
- `cd` – Changes the current working directory.
- `pwd` – Displays the current working directory.

### 🔄 6. Background Process and Job Control
- Supports background execution using `&`.
- `jobs` – Displays background and stopped processes.
- `fg` – Brings a background process to the foreground.
- `bg` – Resumes a stopped process in the background.
- Handles background process termination and cleanup using `waitpid()` and `SIGCHLD`.

### 🔗 7. Pipe Functionality
- Supports communication between multiple processes using pipes.
- Creates pipes and child processes dynamically based on the number of commands.

**Example commands:**
```bash
ls | wc
ls -l /dev | grep tty | wc -l
```

## 💻 Technologies Used

- **Programming Language:** C
- **Operating System:** Linux (Ubuntu)
- **Compiler:** GCC
- **Concepts:** Linux System Calls, Process Management, Signals, IPC, Pipes, File Descriptors and Job Control.

## 📚 System Calls and Functions Used

- `fork()`
- `execvp()`
- `waitpid()`
- `pipe()`
- `dup2()`
- `signal()` / `sigaction()`
- `kill()`
- `getpid()`
- `getcwd()`
- `chdir()`
- `getenv()`
- `setenv()`

## 🚀 Compilation and Execution

**1️⃣ Clone the repository**
```bash
git clone <repository-url>
```

**2️⃣ Navigate to the project directory**
```bash
cd Mini_Shell
```

**3️⃣ Compile the source files**
```bash
gcc *.c -o msh
```

**4️⃣ Run the Mini Shell**
```bash
./msh
```

**5️⃣ Example Output**
```text
msh> pwd
/home/user/Mini_Shell

msh> ls
main.c  header.h

msh> sleep 10 &
msh> jobs

msh> ls | wc
```

## 🎓 Learning Outcomes

- Gained practical knowledge of Linux internals.
- Understood parent-child process communication.
- Implemented signal handling and process synchronization.
- Learned foreground and background job management.
- Developed a better understanding of IPC using pipes.
- Improved debugging and problem-solving skills in C programming.

## 👨‍💻 Author

**Timmanna Kulagod**

🎓 Graduate Trainee – Embedded Systems

🏢 Emertxe Information Technology, Bengaluru
