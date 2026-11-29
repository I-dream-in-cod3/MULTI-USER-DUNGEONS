# Setup
- follow basic steps for installing tintin++ on your desired machine. IDK if it works on WSL or wintin. See steps here:
  - https://tintin.mudhalla.net/install.php
- cd
- git clone https://github.com/I-dream-in-cod3/MULTI-USER-DUNGEONS.git

  
# Set up local directory
- follow basic steps for installing tintin++ on Ubuntu
- Then make this folder
  - sudo mkdir /home/git3k/
  - Everything must be ran form this directory so set this alias:
    - alias u='cd /home/git3k/'
  - go to folder and run these commands
    - cd /home/git3k/
    - sudo git clone https://github.com/I-dream-in-cod3/MULTI-USER-DUNGEONS.git
- give folder ownership too: sudo chown $USER /home/git3k/
- also give files ownership too: sudo chown $USER filename (might be redundant)
 



## after cloning
- set this alias in .bashrc:
  - alias git3k='sudo ./sync-3k-Repo-w-sudo.sh'
- use cp to copy sync-3k-Repo-w-sudo.sh from the cloned repo into the root of git3k directory 
  - ie :
  - cp /home/git3k/MULTI-USER-DUNGEONS/sync-3k-Repo-w-sudo.sh /home/git3k/
  - sudo chmod +x sync-3k-Repo-w-sudo.sh
- Make file called localpass in git3k directory
- in git3k directory use git3k command ->> so you can  update local repo or undo local edits at any time



## Editing The Main Files
- every file is based of the scripts I originally made on my iphone - which was soley used for 3kingdoms at the time
- Main 3 Kingdoms stuff: https://github.com/I-dream-in-cod3/MULTI-USER-DUNGEONS/tree/main/3K/iOS-PROTOTYPE
  ## Other links
  - https://github.com/jmitchell33/3kdb/tree/master/docs
  - https://github.com/I-dream-in-cod3/MULTI-USER-DUNGEONS/blob/main/Resources/TT%2B%2B%20fork%20and%20other%20links.md
  - https://github.com/I-dream-in-cod3/MULTI-USER-DUNGEONS/blob/main/3K/iOS-PROTOTYPE/cbot.tin
