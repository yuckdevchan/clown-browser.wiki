# Info
Harlequin is the name of the backend for Clown Browser. (The part that actually does stuff)

# What it Does
Harlequin pings websites with `urllib3` and downloads files from them using `wget`.

# Folders & Stuff
## Cache Folder
Harlequin dumps files downloaded from a website in a folder inside `webcache` named after the website's name, stripped of protocol header.

For example, if the user is going to the website `https://gnu.org`, then Harlequin would create a folder for all the files & cache in a folder like this: `$CLOWN_BROWSER_ROOT/webcache/gnu.org`

## How to Clear Cache or Reset
There is a reset program in the root of repository named `reset.py` which will always be shipped with the main program. This file contains the `reset_app()` function which can also be run from the main program. If you can't open clown browser for some reason, just create a new python file of any name and put in it:
`from reset import reset_app`

`reset_app()`

After running this python file, the browser should have reset itself.