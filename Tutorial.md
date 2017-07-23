# Tutorial and explanations
## Summary
General:
- [Installation](https://github.com/Erywarn/Map-Making-Tool-for-Minecraft/wiki/Tutorial#installation)

Features:
- [The "§" symbol](https://github.com/Erywarn/Map-Making-Tool-for-Minecraft/wiki/Tutorial#the--symbol)
- [The chat message maximum size](https://github.com/Erywarn/Map-Making-Tool-for-Minecraft/wiki/Tutorial#the-chat-message-maximum-size)
- [The "commandBlockEnabled" gamerule](https://github.com/Erywarn/Map-Making-Tool-for-Minecraft/wiki/Tutorial#the-commandblockenabled-gamerule)
- [/mmt blockdata](https://github.com/Erywarn/Map-Making-Tool-for-Minecraft/wiki/Tutorial#mmt-blockdata)
- [/mmt entitydata](https://github.com/Erywarn/Map-Making-Tool-for-Minecraft/wiki/Tutorial#mmt-entitydata)
- [/mmt search](https://github.com/Erywarn/Map-Making-Tool-for-Minecraft/wiki/Tutorial#mmt-search)
- [/mmt replace](https://github.com/Erywarn/Map-Making-Tool-for-Minecraft/wiki/Tutorial#mmt-replace)
- [CTRL + F](https://github.com/Erywarn/Map-Making-Tool-for-Minecraft/wiki/Tutorial#ctrl--f)
***
## Installation
1. Download the latest mod version
2. Unzip the file
3. Drag it into the "versions" file, located in the ".minecraft" file.
4. Run your Minecraft launcher, select the mod and enjoy!
***
## The "§" symbol
This is a special character. It allows you to add colors and formats in a text (for example in a command block) without using the JSON format.
Follow this link for more information: [http://minecraft.gamepedia.com/Formatting_codes](http://minecraft.gamepedia.com/Formatting_codes)

_WARNING: If you use this symbol in a chat message in multiplayer, you will be kicked!_
***
## The chat message maximum size
The maximum size of the messages that you can send in the chat has been increased: from 256 to 32767! You can write very long commands in your chat.
***
## The "commandBlockEnabled" gamerule
This new gamerule allows you to enable or disable command blocks easily. It also disables the loop function. However, you can still use commands.
***
## /mmt blockdata
Usage: `/mmt blockdata <x> <y> <z>`
This opens you a GUI that allows you to edit the NBT of any block.
***
## /mmt entitydata
Usage: `/mmt entitydata <selector>`
This opens you a GUI that allows you to edit the NBT of any entity, except the player.
***
## /mmt search
Usage: `/mmt search text|regex <text>`
This will show you the command blocks matching with the text or regular expression.
***
## /mmt replace
Usage: `/mmt search text|regex <text>`
(You first need to use the /mmt search command)
This will edit the command of the command blocks found with /mmt search, by replacing the matching text with the text.
***
## CTRL + F
It allows you to open a GUI, that helps you to use the /mmt search and /mmt replace commands.