🚀 JobPilot – Background Job Controller and Resource Summary

JobPilot is a lightweight, web-based UNIX/Linux application designed to manage background processes and monitor system resources through a simple, interactive dashboard.

It bridges traditional command-line process management with a modern web interface, allowing users to start, stop, and monitor predefined background jobs while viewing real-time CPU and RAM utilization.

---

📌 Project Overview

Managing multiple background processes through the terminal can become difficult when users need to track their execution status, process IDs, and resource consumption.

JobPilot provides a centralized dashboard that simplifies this process by combining Bash scripting, Python Flask, and system monitoring tools.

✨ Key Features

- Background Job Management: Start and stop predefined UNIX/Linux background jobs.
- Process ID Tracking: Displays the PID of each running process.
- Job Status Monitoring: Tracks three job states:
  - 🟢 RUNNING
  - 🔵 COMPLETED
  - 🔴 STOPPED
- System Resource Monitoring: Displays CPU and RAM utilization using "psutil".
- Activity Logs: Displays recent job activities.
- Concurrency Control: Restricts execution to a maximum of three simultaneous jobs.
- Trusted Command Execution: Executes only predefined commands from "commands.conf".
- Automatic Cleanup: Terminates remaining active jobs during normal application shutdown.
- Interactive Dashboard: Provides a clean, dark-themed interface for easy monitoring and control.

---

🛠️ Technologies Used

Technology| Purpose
Python 3| Backend development
Flask| Web application framework
Bash Scripting| Background process management
HTML| Dashboard structure
CSS| Dashboard styling
JavaScript| Frontend interactions
psutil| CPU and RAM monitoring
Ubuntu / WSL| Execution environment
Git & GitHub| Version control

---

📂 Project Structure

JobPilot/
│
├── app.py
│
├── job_controller.sh
│
├── commands.conf
│
├── templates/
│   └── index.html
│
├── .gitignore
│
└── README.md

File Description:

- "app.py" – Flask backend responsible for dashboard operations, job management, resource monitoring, and shutdown cleanup.
- "job_controller.sh" – Bash script responsible for starting and stopping background jobs.
- "commands.conf" – Contains predefined trusted commands.
- "templates/index.html" – Contains the HTML, CSS, and JavaScript dashboard.
- ".gitignore" – Excludes virtual environments and unnecessary generated files.

---

⚙️ Predefined Background Jobs

JobPilot supports four predefined jobs:

Job Name| Command| Description
sleep_job| "sleep 60"| Long-running test process
date_job| "date"| Displays the current date and time
directory_job| "ls -la"| Lists directory contents
system_info| "uname -a"| Displays system information

---

🔄 System Workflow

1. Launch the Flask application.
2. Load trusted commands from "commands.conf".
3. Open the JobPilot dashboard.
4. Select a predefined background job.
5. Start or stop the selected process.
6. Track the Process ID (PID) and job status.
7. Monitor CPU and RAM utilization.
8. View recent activity logs.
9. Clean up active jobs when the application shuts down normally.

---

💻 Installation and Setup

1. Clone the Repository

git clone <YOUR_GITHUB_REPOSITORY_URL>

2. Navigate to the Project Directory

cd JobPilot

3. Create a Virtual Environment

python3 -m venv .venv

4. Activate the Virtual Environment

source .venv/bin/activate

5. Install Dependencies

pip install flask psutil

6. Give Execute Permission to the Bash Script

chmod +x job_controller.sh

7. Run the Application

python3 app.py

8. Open the Dashboard

Open your browser and visit:

http://127.0.0.1:5000

---

🧪 Testing and Results

The following functionalities were successfully tested:

- Successful Flask server startup and dashboard access.
- Starting background jobs and displaying their PIDs.
- Successfully stopping running background jobs.
- Updating job status after natural completion.
- Displaying CPU and memory utilization.
- Enforcing the maximum three-job concurrency limit.
- Displaying recent activity logs.
- Cleaning up active jobs during normal server shutdown.

---

🔐 Security and Limitations

- Only predefined trusted commands are available for execution.
- Arbitrary shell commands are not accepted through the dashboard.
- A maximum of three simultaneous jobs is permitted.
- Automatic cleanup was verified during normal Flask shutdown using "Ctrl + C"; cleanup after every possible crash or forced termination is not guaranteed.

---

🚀 Future Enhancements

- Support for additional background job configurations.
- Advanced process monitoring and analytics.
- Improved logging and historical activity tracking.
- Enhanced process recovery and failure handling.
- User authentication and access control.
- Deployment for remote access.

---

🎯 Learning Outcomes

Through this project, we explored:

- UNIX/Linux process management.
- Background process execution using Bash.
- Process ID tracking and lifecycle management.
- Python Flask backend development.
- System resource monitoring using "psutil".
- Frontend and backend integration.
- Git and GitHub version control.

---

👩‍💻 Author

Nikhita M Sherakhane

Computer Science and Engineering
RV Institute of Technology and Management

---

⭐ Acknowledgement

This project was developed as part of the UNIX/Linux System Programming Project under Visvesvaraya Technological University (VTU).

If you find this project useful, feel free to ⭐ the repository!

JobPilot – Monitor. Control. Optimize. 🚀
