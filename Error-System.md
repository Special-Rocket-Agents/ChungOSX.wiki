Error systems live in a class named `errors()`

# Raise%
`raise` is a command in ChungOS/X that lets you trigger errors that live in `errors()`

Simply input `raise yourerrorcode` and it will show up

# List of special error codes and causes
`UNDERVER`
`TIMED_OUT`
`!AUTH`
`UNACCEPTABLE`
`FILE404`
`SYNTAX400`
`UNADDED`
`INDEX`
`SMTH_WRONG`
`!NET`
`OSFLICT`
`UNDERAGE`
## UNDERVER
This error is caused when you run ChungOS with a Python versioned lower than 3.10

The system also encourages the user to download the newer versions.

Triggering this error using `raise` creates very concerning outputs
## TIMED_OUT
TIMED_OUT Errors are rarely used in real-time situations and are 0 related to your internet connection
## !AUTH
The Unauthorized Error is triggered when you somehow get yourself in a `PermissionError` situation

Custom-made programs can also raise this error
## UNACCEPTABLE
Putting in a badly named codeblock will trigger this - Also triggered by NameErrors
## FILE404
Well yes. File not Found
## SYNTAX400
Can be triggered from badly-entered commands aka weird args

Also can be triggered from TypeErrors and AttributeErrors
## UNADDED
This error is rarely used and `raise` makes it weirder
## INDEX
The most common error in the making & usage of ChungOS.

This likely happens when you don't provide an argument for a command aka `Change` or `Edit` or get a Python IndexError
## SMTH_WRONG
This error is triggered by:
- A strange but unknown bug
- Python's SystemError

This error can disguise itself as it was not triggered by `raise`

## !NET
Not connected to the Internet or connection problem

Rarely used
## UNDERAGE?
This error is just for ~~shits~~ raises and giggles

It has a special message if your system's region is set to United States
## Anything else
You may encounter something such as EOFError and those will appear in a special error screen designed for misc. errors.

Also using `raise <somethingthatisnotinthespecialerrorcodes>` will open in this error screen