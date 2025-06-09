Python Manager uses JSON configuration files to manage scripts and settings.

## Main Configuration File

Location: `py_manager/config.json`

### Structure
```json
{
  "manager_settings": {
    "port": 8080,
    "log_retention_days": 7,
    "check_interval_seconds": 5,
    "auto_restart_max_attempts": 3,
    "auto_restart_delay_seconds": 10
  },
  "scripts": [
    {
      "id": "example_script",
      "name": "Example Script",
      "path": "scripts/example.py",
      "args": ["--verbose", "--mode=production"],
      "auto_restart": true,
      "enabled": true,
      "max_memory_mb": 512,
      "log_file": "example.log"
    }
  ]
}
```

## Manager Settings

### port

Type: integer

Default: 8080

Description: Port for the API server



### log_retention_days

Type: integer

Default: 7

Description: Days to keep old log files



### check_interval_seconds

Type: integer

Default: 5

Description: How often to check script status



### auto_restart_max_attempts

Type: integer

Default: 3

Description: Maximum restart attempts before giving up



### auto_restart_delay_seconds

Type: integer

Default: 10

Description: Delay between restart attempts



# Script Configuration


## Required Fields

### id

Type: string

Description: Unique identifier for the script

Example: "data_processor"


### name

Type: string

Description: Display name in the UI

Example: "Data Processing Service"


### path

Type: string

Description: Path to the Python script

Example: "scripts/processor.py"



## Optional Fields

### args

Type: array

Default: []

Description: Command-line arguments

Example: ["--config", "prod.json"]



### auto_restart

Type: boolean

Default: true

Description: Restart automatically on failure



### enabled

Type: boolean

Default: true

Description: Whether script appears in UI



### max_memory_mb

Type: integer

Default: 512

Description: Memory limit (informational)



### log_file

Type: string

Default: "{id}.log"

Description: Log file name



## API Configuration

Location: py_manager/api_config.json

```json
{
  "api": {
    "host": "0.0.0.0",
    "port": 8080,
    "debug": false
  },
  "cors": {
    "origins": ["*"]
  }
}
```




## Environment Variables
You can override settings with environment variables:

PM_API_PORT: Override API port
PM_LOG_LEVEL: Set logging level (DEBUG, INFO, WARNING, ERROR)
PM_CONFIG_PATH: Custom config file location


## Hot Reload
Configuration changes can be reloaded without restarting:

Edit config.json
Click "Reload Config" in web interface
New scripts appear immediately


# Best Practices

Use descriptive IDs: Choose meaningful script identifiers
Set appropriate memory limits: Monitor actual usage
Configure auto-restart wisely: Not all scripts should auto-restart
Use absolute paths: For scripts outside the project directory
Regular log cleanup: Set appropriate retention days
