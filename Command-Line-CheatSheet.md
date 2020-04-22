Terminal notes

NOTE: This will work for:
- Terminal on Macs (Applications -> Terminal)
- Windows Power Shell (Programs -> Power Shell)

Better Cheatsheets
- [Mac Terminal Cheatsheet](https://gist.github.com/poopsplat/7195274#core-commands)
- [Windows PowerSheel Cheatsheet](http://ramblingcookiemonster.github.io/images/Cheat-Sheets/powershell-basic-cheat-sheet2.pdf)

directory = folder

- `pwd`
    - print working directory (current directory)
    - prints path to the folder you’re currently looking at

- `ls`
    - list all files in your current directory

- `cd`
    - change directory (change folder)

- `cp <from_file> <to_folder>`
    - replace <from> with the file to copy from, <to> where to copy to
    - copies a singular file
    - example: `cp Desktop/lol.jpg Downloads/`
        - copies file ‘lol.jpg’ from Desktop to Downloads

- `cp -r <from_folder> <to_folder>`
    - the `-r` is called a flag, this means “recursive” will copy all nested folders
    - copies everything inside of from_folder to to_folder
    - this is what we used to copy Desktop/Catalog to Desktop/HW_Catalog

- `.` (called “dot”)
    - this directory that I’m currently in
    - example: `cp some_folder/some_file .`

- `..` (called “dot dot“)
    - parent directory
    - example: `cd ..`
        - this means, “change directory to folder above me“ 

- `cd /`
    - change directory to “root” (goes all the way to root folder, all users)

- `cd ~`
    - change directory to “home” (goes all the way to home, your user)
