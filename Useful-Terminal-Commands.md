## Useful Shell Commands that you will need a lot

**Grant access rights to files and folders**  
_You have to do this whenever you create a file or a folder that you want to be accessible for others._  
  
`cd [to desired directory]`  
`chown -hR your_login:nbp *; chmod -R 770 *`


## Hard reset your local git repository

**(if important changes have been made to the remote repo)**
```bash
git fetch origin
git reset --hard origin/master
```