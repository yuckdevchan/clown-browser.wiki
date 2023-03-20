# Info
Harlequin is the name of the backend for Clown Browser. (The part that actually does stuff)

# What it Does
Harlequin pings websites with `urllib3` and downloads files from them using `wget`.

# Folders & Stuff
Harlequin dumps files downloaded from a website in a folder inside `webcache` named after the website's name, stripped of protocol header.

For example, if the user is going to the website `https://gnu.org`, then Harlequin would create a folder for all the files & cache in a folder like this: `$CLOWN_BROWSER_ROOT/webcache/gnu.org`