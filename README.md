# HomeLab-Dashboard

## Problem Statement
The default Linux environment can feel disorganized and cluttered, making it harder to monitor system vitals or manage processes efficiently. This project aims to solve that problem by creating a simple, centralized hub that displays key system information and allows management of essential processes, providing a more organized workspace for future projects.

## Programs & Tools Used
All tools are either pre-installed on Linux or installed via `sudo apt install`.

- **tmux** – Terminal multiplexer that allows multiple panes in a single terminal.  
- **btop** – System monitor for CPU, memory, and processes.  
- **neofetch** – Displays system information such as OS, hostname, CPU, and memory.  
- **nano** – Text editor used to create and edit scripts.  
- **bash** – Shell used to run the dashboard script.  
- **sudo** – Provides necessary permissions for accessing system logs and administrative tasks.

## Project Objectives
- Design a multi pane termianl dashboard to consolidate Linux system information, logs, and performance. 
- Develop practical Linux and scripting skills utilizing 3rd party applications.
- Improve workflow efficiency by reducing clutter and streamlining access to information in a reusable form

## Steps and Reasoning

### Step 1: Open the Server
<img width="1116" height="746" alt="Screenshot 2026-02-05 200054" src="https://github.com/user-attachments/assets/a8a218cd-e8b3-460b-9d7a-1ae81090659a" /> <br>
**Reasoning:**  
- Access the Linux environment to begin development and testing.  
- Establishes a controlled workspace for the dashboard project.

### Step 2: Install tmux, btop, neofetch, and figlet
<img width="1826" height="960" alt="Screenshot 2026-02-05 200223" src="https://github.com/user-attachments/assets/b806b290-4042-4db3-9dfc-d821c935839b" /> <br>
**Reasoning:**  
- Provides advanced terminal functionality not available in the default Linux setup.  
- Enables monitoring and visualization of system performance for real-time feedback.  
- Offers practical experience with Linux tools that can be reused in future projects.

### Step 3: Create a Folder to Hold the Dashboard
<img width="1894" height="1079" alt="Screenshot 2026-02-05 201611" src="https://github.com/user-attachments/assets/7048f937-2fdd-43c8-8fdf-8d17a1c00458" /> <br>
**Reasoning:**  
- Organizes project files in a single, accessible location.  
- Teaches folder creation, directory management, and navigation commands in Linux.  
- Supports maintainability and scalability for future enhancements.

### Step 4: Write the Script Within the Folder
<img width="1919" height="1079" alt="Screenshot 2026-02-05 205146" src="https://github.com/user-attachments/assets/17e615dd-4151-4578-b99f-1e989982a30c" /> <br>
**Reasoning:**  
- Encapsulates all dashboard functionality in a single, executable Bash script.  
- Facilitates automation and reproducibility of the multi-pane terminal setup.  
- Introduces scripting logic and text editor usage in a Linux environment.

### Step 5: Check the Terminal: error with top left segment not displaying correctly
<img width="1916" height="1079" alt="Screenshot 2026-02-05 231942" src="https://github.com/user-attachments/assets/b4a2c9c2-2369-4a4c-a953-4d4f30b5c429" /> <br>
**Reasoning:**  
- Validates that panes are created correctly and displays are functional.  
- Identifies missing segments or errors, such as the top-left pane content.  
- Reinforces iterative testing and debugging practices.

### Step 6: Edit Script
<img width="1910" height="1079" alt="Screenshot 2026-02-05 232118" src="https://github.com/user-attachments/assets/1b806ac1-1f8d-4e5e-a22d-0a5f0b8e4110" /> <br>
**Reasoning:**  
- Added `neofetch` to the top-left pane to display system information.  
- Improves clarity and usability of the dashboard.  
- Demonstrates modification of Bash scripts to achieve desired output.

### Step 7: Fix the Issue, But Instructions Are Missing
<img width="1913" height="1078" alt="Screenshot 2026-02-05 232326" src="https://github.com/user-attachments/assets/9207f7b8-0b46-4714-9629-caeb05ca9adb" /> <br>
**Reasoning:**  
- Ensures the dashboard panes are stable and functional.  
- Highlights the need for user guidance and future-proofing instructions.  
- Emphasizes iterative development and refinement.

### Step 8: Add Simple Text Script for Instructions
<img width="1919" height="1079" alt="Screenshot 2026-02-05 233704" src="https://github.com/user-attachments/assets/256f3e45-43ec-4af0-950f-e07ad2574e1c" /> <br>
**Reasoning:**  
- Provides clear instructions in the top-left pane for future users.  
- Enhances usability and self-documentation of the dashboard.  
- Demonstrates combining scripting, text output, and user guidance in one solution.

## Key Takeaways
- Centralizing a system improves efficiency and oragnization
- Linux Skills with hands on experience with applications like Bash, tmux etc.
- testing and debugging developmental skills.
- Organized file management ensures maintainability and scalability for future projects.

## Conclusion 
The dashboard project centralizes Linux system monitoring in a multi-pane terminal dashboard, providing real-time visibility of CPU, memory, disk usage, and logs. The project strengthened skills in Bash scripting, tmux, and CLI tools like btop and neofetch, while producing a reusable, modular framework with intuitive instructions. It demonstrates how automation, organized workflows, and iterative development can create efficient and visually engaging server management tools.
  
