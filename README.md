# Linux Terminal Practice — htop Lab

## Objective
Learn to monitor system processes and understand CPU/memory usage on a 
Unix-like system using `htop`.

## Commands Used
- `brew install htop` → Installed htop using Homebrew (macOS package 
manager)
- `htop` → Launches the interactive process viewer
- `F1` → Help menu
- `F3` → Search processes
- `F4` → Filter processes
- `F5` → Tree view (parent/child relationships)
- `F6` → Sort by column
- `F9` → Kill a process
- `q` → Quit htop

## Observations
- CPU usage per core is displayed with color bars
- Memory (RAM) and swap usage are visible
- Processes are shown with PID, USER, CPU%, MEM%, and COMMAND
- Running CPU-intensive commands (like `yes > /dev/null`) causes 
noticeable spikes in CPU%
- Killing a process immediately frees up CPU resources

## Screenshot
![htop Terminal Screenshot](screenshots/htop.png)

## Learnings
- Learned to navigate and interpret htop columns
- Practiced killing a process safely
- Gained early Linux/sysadmin skills
- Learned how terminal-based monitoring tools are used in real-world 
environments

