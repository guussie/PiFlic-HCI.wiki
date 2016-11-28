Welcome to the PiFlic-HCI wiki!

Explanation how to install the HCI implementation of Flic on a Raspberry Pi or C.H.I.P. computer.

Note that these instructions are written based on using a Mac. Windows or Linus users should be able to replicate these instructions and probably know how to access their C.H.I.P. On the Mac, you use the Terminal app.

Install Samba:

    sudo apt-get install samba samba-common-bin
    sudo nano /etc/samba/smb.conf

Change as follows:

    readonly = no
    browsable = yes
    
    create mask = 0775
    directory mask = 0775

Add the following to the end of the file:

    [root]
        comment = Root
        path = /
        writable = yes
        force user = root
        force group = root

Save and exit.

Change the samba password (Source: [http://blog.nextthing.co/secure-a-chip/](http://blog.nextthing.co/secure-a-chip/) ):

    sudo smbpasswd -a chip

Restart the Samba service:

    sudo service smbd restart
    sudo service nmbd restart

Change C.H.I.P. name:

    sudo nano /etc/hostname

Change the name of your C.H.I.P.

    sudo nano /etc/hosts

Change the name of your C.H.I.P.

Change the password of your C.H.I.P.:

    passwd

Follow the instructions and change the password.

Do the same thing for the root password:

Log in as root:

    ssh root@chip.local

And change the password as above. Note that the default password for user root and user chip is "chip" (without the quotes).

Now reboot the system

    sudo reboot

And log in again with your new credentials. Note that C.H.I.P. will not revert to the usual Terminal prompt.

Disable the bluez stack:

    sudo nano /etc/default/bluetooth

Make sure the first variable looks like this:

    BLUETOOTH_ENABLED=0

Save, exit and reboot.

Install make

    sudo apt-get install make

Install c++ and other essential stuff:

    sudo apt-get install build-essential

Run flicd:

    ./flicd -f flic.sqlite3

Move to the simple client directory:

    cd
    cd fl*
    cd sim*

Compile the software:

    make

