Here is the basic format for an NPC file:

    NAME
    seconds text
    seconds text
    ...

Your may see a first line that looks like this:

    NAME e

The `e` means that the NPC already exists in the world, so it knows to replace the old one, and to put its command blocks in the same place.

**Note:** NPC names *cannot* have spaces in them, due to how selectors work (I think). Please correct me is there is a way to make them work with spaces.

There are four different legal syntaxes for each line after the first:

- `seconds text`
- `/minecraft-command`
- `/MineNPC-command`
- `# comment`

All of the syntaxes can be prefixed with a `.` to make them conditional, so they will only run if the previous line succeeded. Also, all leading whitespace will be removed from every line.

`seconds` is the number of seconds until the next line runs. It can be a decimal number.

`text` is the text the NPC will say. You can use `@a` to get the names of all the players, but other selectors won't work. Avoid characters such as `"` or `\` in the text area, or really anywhere.

MineNPCs can run minecraft commands by simply writing the command, as can be seen in the `basicExample` NPC.

Check out the [MineNPC Commands Reference](https://github.com/BluCodeGH/MineNPC/wiki/MineNPC-Commands-Reference) for information about the MineNPC commands such as choices, movement and more.