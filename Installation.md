# Installation

## Requirements
- Minecraft 1.21.x
- Fabric API 0.114.x or later
- Fabric Language Kotlin

## Steps
1. Download the **Flexible Commands Mod** from the [Modrinth](https://modrinth.com/mod/pebbles-flexible-commands) page.
2. Place the `.jar` file into your `mods` folder.
3. Start the server to generate configuration files.
4. Edit the configuration files as needed.

## Troubleshooting
- **Issue**: Server doesn't start.
  - **Solution**: Ensure all dependencies are installed.
- **Issue**: Commands don’t register.
  - **Solution**: Check for syntax errors in JSON configuration files.

## FAQ (Probably?)
- Where is the reload command?
  - **Answer**: As commands need to be hooked into the CommandRegistrationCallback which happens shortly after server starts, I have not included a reload command as any changes should warrant a server restart.


