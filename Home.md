# Map Making Tool

**Author:** Erywarn

**Minecraft version:** Release 1.12

**Latest mod version:** Alpha 2 (A2)

**Features added:**
- Added the '§' symbol
- Extended the chat message maximum size
- Pressing F11 while editing a command block doesn't clear the command anymore
- New gamerule : commandBlockEnabled. If false, the command blocks and the loop function will be disabled. However, the player can still use commands.
- New command : /mmt help
- New commands : /mmt blockdata <x> <y> <z> and /mmt entitydata <selector>. This allows you to edit the NBT of any block or entity.
- New command : /mmt search <text|regex> <text>. This will show you the command blocks matching with the text or regular expression.
- New command : /mmt replace <text>. This will edit the commands of the command blocks found by /mmt search, by replacing the matching text with the text.
- CTRL+F opens a GUI that helps you to use the /mmt search and /mmt replace commands.