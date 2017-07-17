#### `Selector '@e[name=YOUR_NPCs_NAME,tag=mark]' found nothing`
This error occurs when you have removed the NPC command blocks from your world, but the NPC generator still thinks it exists. To fix this simply open up your NPC file and change the first line from

    NAME e [NAME]

to

    NAME [NAME]

And re-generate the command.