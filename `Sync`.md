### Do <u>not</u> sync when you...
- Changed anything in the command/autcomplete function's body (after the `async def ():` part)
- Added/Modified/Removed library side checks:
  - `(@)app_commands.checks...`
  - `(@)commands...(.check)`
  - `@app_commands.checks.(dynamic_)cooldown(...)`
### Sync when you...
- Basic
  - Added/Removed a command
  - Added/Modified/Removed autocomplete (decorator, transformer)
  - Added/Removed an argument
  - Added/Modified/Removed locale strings
  - Converted the global/guild command to a guild/global command
- Modify 
  - Changed a command's...
    - name (`name=` kwarg, function name)
    - description (`description=` kwarg, docstring)
  - Changed an argument's...
    - name (rename decorator, param name)
    - choices (Literal, choices decorator, enum type)
    - description (describe decorator, docstring)
    - type (`arg: str` str is the type here)
- Permissions
  - Added/Modified/Removed permissions:
    - `default_permissions` (decorator, kwarg)
    - `nsfw` (kwarg)
  - Changed installs or contexts:
    - `allowed_installs`  (decorator, Bot(), CommandTree())
    - `allowed_contexts` (decorator, Bot(), CommandTree())
    - `guild_install`, `user_install`, `guild_only`, `dm_only`, `private_channel_only` (decorators)

*This is the same for hybrid app commands*