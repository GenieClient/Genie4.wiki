## Highlights
Content coming soon.

## Triggers
Content coming soon.

## Substitutes
Content coming soon.

## Gags
Content coming soon.

## Aliases
Content coming soon.

## Macros
Macros bind commands to specific keys on your keyboard. This lets you program commands that you perform repeatedly so that they can be executed with a press of a button rather than repeatedly typing them out. One basic example would be binding the command "slice" to send every time you press the number 5 on your numpad. More complex macros are capable of handling multiple commands and even logic functions.

### Add a Macro
To add a macro, go to `Edit > Configuration`, then select the `Macros` tab. This will display a list of all current macros. Click the `Add` button below the list of tabs. There will be two blank text boxes displayed. On the left is `Macro (Press Keys)`. Click on this field and press the key you want to bind your macro to.

Now, click the the `Action Field`. This is the commend that will be sent to the game when you press the specified key, which will be executed automatically. Once you have entered the command(s) to send, click `Apply`.

Your new macro will now appear in the list of existing macros.

### Using the Command Line
You can also save a macro using the command line. The syntax is:
```
#macro {key to be bound} {action to be bound}
```
For example, if you wanted to bind "slice" to 5 on the numpad, you would enter:
```
#macro {NumbPad5} {slice}
```
Make sure to ```#macro save``` into the command line and hit enter to save your macros in this way. Genie 4 will notify you if your macros were successfully saved.

### What Can I Bind?
Macros are a way of reducing the strain of repeated typing so the best commands to bind are ones that you will use frequently. Common examples include movement (many of these are already built into Genie 4, though you may wish to change the keys to suit your preferences) weapon attacks, spells
and buffs.

Be aware of 'Num Lock' when you are binding number pad buttons. Most buttons on the number pad have two states: one when num lock is on, and another when it is off. Each can be bound to a separate macro.

### Intermediate Macro Functionality

#### Multiple Commands

You can assign multiple commands to a single macro. To do this, add a macro as normal, separating the commands with a semi-colon. For example, you might want to bind spell preparation and targeting to a single key:
```
prep bolt 15;target
```
The number of commands entered in this way is restricted by your type ahead lines, which is dependent on your [DragonRealms account type](https://elanthipedia.play.net/Accounts). Standard accounts have a single type ahead line, while premium accounts have two. A third can be acquired through LTB points.

You can get around this restriction by using the `send` command. This will place the action in a queue that Genie 4 will attempt to resolve as soon as your character is unaffected by roundtime. To use this, add a "-" sign before your command. So the above example would be:
```
-prep bolt 15;-target
```
Using the `send` command is useful for commands that you want to execute while other commands are being entered into the game. For example, if your combat script is inputting weapon attack commands, but you want to manually use Targeted Magic, using `send` in a macro would stop roundtime incurred by your scripts commands from conflicting with your macro. You will still have to wait for the roundtime to finish, but it eliminates the need to perfectly time your key presses between roundtimes.

You can also specify a number value to wait. For example, if you want to execute a first command, wait 8 seconds, and then second the second command, you would do:
```
hunt;-8 hunt 1
```

#### Macros That Do Not Auto Trigger
If you want to bind a macro that does not automatically send the commands to the game, you can include the `@` symbol at the point in your command where you want your text cursor to appear so you can manually input additional commands. For example:
```
say /quietly @
```
This will enter `say /quietly` in your command line, with the cursor positioned after the word "quietly", so you can continue to input what you want to say. Another example would be:
```
target @ with my crossbow
```
The cursor would appear between the words "target" and "with", so that you can manually input your target.

To clear any text that may already be entered in the command line when you fire your macro, include `\x` in your action:
```
\xsay /quietly @
```
You may also want to use [Aliases](#aliases) in situations like this.

## Variables
Content coming soon.