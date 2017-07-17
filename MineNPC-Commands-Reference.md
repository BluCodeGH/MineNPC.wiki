MineNPC provides some commands in addition to the default minecraft ones to expand MineNPC's functionality.

#### `/end`
End the NPC's speech, forcing the player to reset it by moving away and waiting for 15 seconds, or by staying nearby and waiting 20 seconds.

#### `/qs num name`
MineNPC automatically creates an objective called `qs`, which stands for quest stage, when it is setup. All players start with a score of zero. If a player has a qs score less than num, the NPC will say 'You should probably go talk to [name] first.' and will then stop.

#### `/qss num`
Set everyone with a qs score of one less than num's qs score to num.

#### `/branch before | option1 | option2 | ...`
This starts a choice. The options must be separated by ` | `. Make sure to include the spaces around it.
Look at the `choicesExample` example for a good idea on how to use `/branch` and `/next`.

**Note:** Every option of a branch must have at least one command that is not `/wait`. The NPC *will* break if there is an empty option.

#### `/next`
This separates outcomes for the options of a branch, and finishes a branch. Look at the `choicesExample` example for a good idea on how to use `/branch` and `/next`.

#### `/move direction blocks seconds`
Move the NPC. `direction` should be one of `n`, `s`, `e` or `w`. `blocks` is the number of blocks to move, and `seconds` is the number of seconds it should take to move that far, which can be a decimal number. Look at the `movementExample` example for a good idea on how to use `/move` and `/wait`.

**Note:** `/move` *will not delay the running of the following line.* It should probably be used in conjunction with `/wait`.

#### `/wait seconds`
Delay the execution of the following line by `seconds` seconds. `seconds` can be a decimal.