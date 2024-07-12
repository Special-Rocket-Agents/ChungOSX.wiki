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
![image](https://github.com/user-attachments/assets/d9a01837-f35c-415d-ad7c-a7098b447584)

This error is caused when you run ChungOS with a Python version lower than 3.10

The system also encourages the user to download the newer versions.

Triggering this error using `raise` creates very concerning outputs
## TIMED_OUT
![image](https://github.com/user-attachments/assets/8bf36c3c-2c2c-4abf-8b9c-bd056172b587)

TIMED_OUT Errors are rarely used in real-time situations and are 0 related to your internet connection
## !AUTH
![image](https://github.com/user-attachments/assets/c9a3b5b6-703c-4d1a-9eda-b0f478297067)

The Unauthorized error is triggered when you somehow get yourself in a `PermissionError` situation

Custom-made programs can also raise this error
## UNACCEPTABLE
![image](https://github.com/user-attachments/assets/fb8b66bf-8c5c-4ef6-bd05-d568c1152b20)

Putting in a badly named codeblock will trigger this - Also triggered by NameErrors
## FILE404
Well yes. File not Found
## SYNTAX400
![image](https://github.com/user-attachments/assets/059034ef-8e7f-46e1-ba2e-1d9ae5fedf1d)

Can be triggered from badly-entered commands aka weird args

Also can be triggered from TypeErrors and AttributeErrors
## UNADDED
![image](https://github.com/user-attachments/assets/d11f12e1-db52-4fda-8665-e61a873f3d40)

This error is rarely used and `raise` makes it weirder
## INDEX
![image](https://github.com/user-attachments/assets/08612839-a501-4d28-a5b9-5c4e58744686)

The most common error in the making & usage of ChungOS.

This likely happens when you don't provide an argument for a command aka `Change` or `Edit` or get a Python IndexError
## SMTH_WRONG

![image](https://github.com/user-attachments/assets/206d668a-162c-4b04-9b97-78407918b040)

This error is triggered by:
- A strange but unknown bug
- Python's SystemError

This error can disguise itself as if it was not triggered by `raise`

## !NET
![image](https://github.com/user-attachments/assets/72fc877c-056b-40a6-a532-405fafbe53b5)

Not connected to the Internet or connection problem

Rarely used
## UNDERAGE?
![image](https://github.com/user-attachments/assets/267760a3-32a7-4862-8687-8dea8d90f972)

This error is just for ~~shits~~ raises and giggles

It has a special message if your system's region is set to United States
## Anything else
You may encounter something such as EOFError and those will appear in a special error screen designed for misc. errors.

Also using `raise <somethingthatisnotinthespecialerrorcodes>` will open in this error screen