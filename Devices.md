# Creating Devices
Devices are the hands of your laboratory. In PyAres, a **Device** is a service that translates ARES commands (like "Set Temperature") into actual hardware instructions (like serial commands or USB signals).

## The Core Concept
A Device Service in PyAres has three main responsibilities:
1. **Execute Commands:** Perform actions when asked by ARES.
2. **Report State:** Tell ARES what the hardware is currently doing (for logging).
3. **Ensure Safety:** Provide a `safe_mode` that ARES can trigger in emergencies.
> ⚠️ IMPORTANT Variable Naming Rule: When defining a command, your Python callback function must use argument names that exactly match the keys defined in your input_schema.
> * **Incorrect:** Schema key is `"voltage"`, but function is `def set_volts(v):`
> * **Correct:** Schema key is `"voltage"`, and function is `def set_volts(voltage):`
> <br></br>
> PyAres maps the incoming data directly to your function arguments by name. If they do not match, the command will fail.

## Key Classes
`AresDeviceService`
The main wrapper for your device.
* `add_new_command(descriptor, callback)`: Registers a specific action (like `set_voltage`) and links it to a Python function.
* `add_setting(name, default_value)`: Creates a configuration option (like "Max Voltage") editable in the ARES UI.

`DeviceCommandDescriptor`
Defines the "Contract" for a command. You must define:
* **Name & Description:** What the ARES user sees.
* **Input Schema:** What arguments the command needs (e.g., a number for voltage)
* **Output Schema:** What data the command returns (e.g., a measured current)

## Example Implementation
```Python
from PyAres import AresDeviceService, AresDataType, DeviceSchemaEntry, DeviceCommandDescriptor

# 1. Define your hardware logic
def set_speed(rpm: float):
    print(f"Setting motor speed to {rpm}")
    # Hardware communication goes here...
    return {} # Return empty dict if no data needs to be sent back

def get_status():
    # Return a dictionary matching your state schema
    return { "rpm": 1200 } 

def safe_mode():
    print("Stopping motor immediately!")

# 2. Initialize Service
service = AresDeviceService(
    safe_mode, 
    get_status, 
    "Rotary Mixer", 
    "High-speed mixer control", 
    "1.0.0",
    port=7101
)

# 3. Define the 'Set Speed' Command
# Input: One number (Speed)
input_schema = { 
    "rpm": DeviceSchemaEntry(AresDataType.NUMBER, "Speed in RPM", "RPM") 
}
cmd_descriptor = DeviceCommandDescriptor("Set Speed", "Sets mixer speed", input_schema, {})

# 4. Register the command
service.add_new_command(cmd_descriptor, set_speed)

# 5. Start
service.start()
```

   