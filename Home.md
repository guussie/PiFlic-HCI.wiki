Welcome to the PiFlic-HCI wiki!

Explanation how to install the HCI implementation of Flic on a Raspberry Pi or C.H.I.P. computer. Some steps may not be necessary on the Raspberry Pi.

Note that these instructions are written based on using a Mac. Windows or Linus users should be able to replicate these instructions and probably know how to access their C.H.I.P. On the Mac, you use the Terminal app.

You can install via Samba or directly download from Github.

###Install via Samba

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

###Install directly from Github

    git clone https://github.com/50ButtonsEach/fliclib-linux-hci.git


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

    cd
    cd fl*
    cd bin
    cd ar*
    ./flicd -f flic.sqlite3

Open another terminal window and move to the simple client directory:

    cd
    cd fl*
    cd sim*

Compile the software:

    make

Run simpleclient

    ./simpleclient localhost

While running, the following commands are available:

Available commands:
getInfo - get various info about the server state and previously verified buttons
startScanWizard - start scan wizard
cancelScanWizard - cancel scan wizard
startScan - start a raw scanning of Flic buttons
stopScan - stop raw scanning
connect xx:xx:xx:xx:xx:xx id - first parameter is the bluetooth address of the button, second is an integer identifier you set to identify this connection
disconnect id - disconnect or abort pending connection
changeModeParameters id latency_mode auto_disconnect_time - change latency mode (NormalLatency/LowLatency/HighLatency) and auto disconnect time for this connection
forceDisconnect xx:xx:xx:xx:xx:xx - disconnect this button, even if other client program are connected
getButtonUUID xx:xx:xx:xx:xx:xx - get button uuid for a verified button
help - prints this help text

In order to add a button, type:

    startScanWizard

Make the flip daemon start at boot:

    sudo nano /etc/rc.local

Add the following line before exit 0:

    /home/chip/fliclib-linux-hci-master/bin/armv6l/./flicd -d -f /home/chip/fliclib-linux-hci-master/bin/armv6l/flic.sqlite3 -l /tmp/log_flicd -w &
    sudo reboot


