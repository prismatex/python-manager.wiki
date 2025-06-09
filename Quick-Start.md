### **3. Quick-Start.md**
```markdown
# Quick Start Guide

Get Python Manager running in 5 minutes!

## 🚀 Fast Setup

### 1. Install and Start
```bash
git clone https://github.com/prismatex/python-manager.git
cd python-manager
pip install -r requirements.txt
python start_manager.py
```

### 2. Open Web Interface
Navigate to: http://localhost:5000/

### 3. Start Your First Script
Click "Start" next to "Example Script"
Watch the real-time logs appear
Monitor CPU and memory usage

📝 Adding Your Own Script

1. Create Your Script
Place it in the scripts/ directory:
python scripts/my_script.py
```bash
import time

while True:
    print("Hello from my script!")
    time.sleep(5)
```

2. Add to Configuration
Edit py_manager/config.json:
json{
  "id": "my_script",
  "name": "My Custom Script",
  "path": "scripts/my_script.py",
  "args": [],
  "auto_restart": true,
  "enabled": true,
  "max_memory_mb": 256,
  "log_file": "my_script.log"
}

3. Reload Configuration
Click "Reload Config" in the web interface.
🎮 Basic Controls

Start: Launch a script
Stop: Terminate a script
Restart: Stop and start a script
View Logs: See script output
Clear Logs: Clear log display

🔧 Common Operations
Start All Scripts
Use the bulk actions menu to start multiple scripts at once.
Monitor Resources
Watch real-time CPU and memory usage in the status column.
Auto-Restart
Scripts with auto_restart: true will restart automatically if they crash.

Next Steps

Learn about [[Configuration]] options

Explore the [[API Reference]]

Set up [[Production Deployment]]