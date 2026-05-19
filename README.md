# User Configuration Manager

A Python lab project that allows users to manage their configuration settings such as theme, language, and notifications through a set of custom functions. Built as part of the [freeCodeCamp Python Certification]((https://www.freecodecamp.org/learn/python-v9)).
 

## What It Does

- Add new settings to a user configuration dictionary
- Update existing settings with new values
- Delete settings that are no longer needed
- View all current settings in a formatted display

## Functions

| Function | Parameters | Description |
|---|---|---|
| `add_setting` | `settings, (key, value)` | Adds a new key-value pair if the key doesn't exist |
| `update_setting` | `settings, (key, value)` | Updates the value of an existing key |
| `delete_setting` | `settings, key` | Removes a key-value pair from the settings |
| `view_settings` | `settings` | Displays all current settings in a formatted string |

## Example Usage

```python
test_settings = {
    'theme': 'dark',
    'language': 'english',
    'notifications': 'enabled'
}

add_setting(test_settings, ('volume', 'high'))
# Setting 'volume' added with value 'high' successfully!

update_setting(test_settings, ('theme', 'light'))
# Setting 'theme' updated to 'light' successfully!

delete_setting(test_settings, 'volume')
# Setting 'volume' deleted successfully!

print(view_settings(test_settings))
# Current User Settings:
# Theme: light
# Language: english
# Notifications: enabled
```

## Example Output

```
Setting 'volume' added with value 'high' successfully!
Setting 'theme' already exists! Cannot add a new setting with this name.
Setting 'theme' updated to 'light' successfully!
Setting 'font' does not exist! Cannot update a non-existing setting.
Setting 'volume' deleted successfully!
Setting not found!
Current User Settings:
Theme: light
Language: english
Notifications: enabled
No settings available.
```

## Rules

- All keys and values are automatically converted to **lowercase** when stored
- Keys are **capitalized** only when displayed via `view_settings`
- Duplicate keys cannot be added — use `update_setting` instead
- Attempting to update or delete a non-existing key returns an error message

## How to Run

```bash
python user_config_manager.py
```

## Technologies Used

- Python 3
- Built-in dictionary methods (`.items()`, `del`, `in`)

## Author
Ann Ahmad
