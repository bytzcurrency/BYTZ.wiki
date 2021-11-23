## Exit the wallet

 Close your wallet gracefully (File -> Exit or ./bytz-cli stop)*

*If running Qt client, wait for the shutdown message to disappear.

If running daemon, wait for the command line to reappear.

## Locate the blockchain data directory

Via the file explorer of your operating system or via command console, go to your blockchain data
directory:

### Windows data directory

Go to Start -> Run (or press WinKey+R) and run this:

%APPDATA%\bytzcoin

bytz's data folder will open. For most users, this is the following locations:

C:\Documents and Settings\YourUserName\Application data\bytzcoin (XP)

C:\Users\YourUserName\Appdata\Roaming\bytzcoin (Vista and 7, 8 & 10)

"AppData" and "Application data" are hidden by default. (Show hidden files and folders from the menu to enable viewing).

You can also store bytz data files in any other drive or folder.

### Linux Data directory

By default BYTZ will put its data here:

~/.bytzcoin/

You need to do a "ls -a" to see directories that start with a dot.

If that's not it, you can do a search like this:

find / -name wallet.dat -print 2>/dev/null

### Mac Data directory

By default bytz will put its data here:

~/Library/Application Support/bytzcoin

To search for above data directory:

Open Finder and Go to: `~/Library` ​*NOT*​ `/Library` as it’s a big difference. From there, navigate to “Application Support” -> bytzcoin

## Copy the data

Copy the following Four Items (blocks, chainstate, & zerocoin folders as well as sporks.dat file)  

Choose a secure destination other than the computer on which the client is installed. You could choose a secure external hard drive, for instance. If you don’t have a secondary storage device, save the folders in a different directory or drive.

While you’re at it, backup the wallet.dat from the file menu to a secure location.

## Restart the wallet again.

Should there be a corrupt blockchain issue on client startup, this can be remedied with your backup:

    Close the wallet
    Open the bytzcoin data directory
    Delete (or rename) the four items that were backed up previously
    Navigate to your backup folder
    Copy over all backup folders to the directory
    Restart the wallet

The wallet will still have to download any new blocks since the last backup was saved. This process can save potential client and node downtime.