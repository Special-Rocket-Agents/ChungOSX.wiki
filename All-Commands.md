This lists __nearly__ all the commands you can use in ChungOS/X

_NOTICE: All commands are lowercase_

# date
This prints the date (today) in very simple terms
# r
Reloads the system but this command is bugged
# fall
Falls back into a more minimal version of ChungOS
# raise
Usage: `raise <errcode>`
This simulates working errors in ChungOS - Working error codes are listed in the Errors page.
# RegEdit
Opens up a versatile Variable editor you can use to have fun with namings!

While in program, you can use `list` to list **ALL** variables in memory or `exit` to get out
# Dot
By putting an `.` at the start of your command, you can run python files located in `files/programs`
# Browser
This is a shortcut to open Chungle the web browser.
# Update
Does a `git pull` to get the latest version of ChungOS/X

This command is partially bugged, meaning you have to restart very manually to finish the Update process
# Do
Usage: `do <cmd>`

You can enter in SHELL commands (cmd in windows and bash/zsh in linux/mac)
# Dir / ls
Does what you expect it to do. Lists all directories where `main.py` was executed.
# Memory
Prints out your memory usage in KBs
# Change
This command changes your preferences on the syntax below:

`change {setting} <true|false>`

The settings are located in `files/data/config.json`

# ~
By putting an ~ at the start of your command, You can perform single-line lua commands e.g.

`~print("Hello World")`

# halt
This command does nothing than either actually halting your system if you are on Mac or Linux OR just exit

This relies on RNG to do this
# Exit
exit...?

Or if the `ACPI` config is off, It will stop the system and show goodbye quotes

# Chung
This command simply shows some info about SRA and ChungOS

Usage: `chung <discord | version | os | sra>`
# mkdir
Creates a directory on the root folder

Usage: `mkdir <YourDesiredNameForTheDirectory>`
