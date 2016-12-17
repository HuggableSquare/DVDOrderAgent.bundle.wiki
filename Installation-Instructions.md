## Installation Instructions

### Linux / Docker

The plex library is normally in the plex home directory. 

Use "sudo" as necessary if you are not in a root shell.

    cd ~plex/"Library/Application Support/Plex Media Server/Plug-ins"
    git clone https://github.com/HuggableSquare/DVDOrderAgent.bundle.git
    /etc/init.d/plexmediaserver restart

For Docker installations, Library will be wherever you mounted the "/config" volume. For example, I run plex with ``-v /var/plex:/config``, so for my install the command is ``cd "/var/plex/Library/Application Support/Plex Media Server/Plug-ins"``