If you are interesting in contributing to the code, here are some notes.

# Tips

- You can turn on Debug Mode in My Account -> Administrator Options -> Website Settings -> Debug Mode. Debug mode on will do PHP `error_reporting(E_ALL)`

# Suggested Style

- Whenever you make or modify a function, please add variable types. Example: Change `function setDebugMode($value)` to `function setDebugMode(bool $value): void`. This helps with tooltips and with bug catching.