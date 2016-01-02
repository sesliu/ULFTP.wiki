Welcome to the ULFTP wiki!
----------------------------------

This is my first program written in python, it is a simple command-line FTP client.

Beta version 001

   usage: ulftp.py -u <user> -p <password> -s <server> -r <port>[optional]


=============================
-h => show help
-u => user to connect
-p => password to connect
-s => FTP server
-r => port optional default 2

=============================

After login a prompt mode appears, there are some commands to operate it:

help      => show help <br>
cwd       => access ftp directory <br>
local del => delete local files in a directory<br>
localdir  => access local directory<br>
ls        => list ftp directory  or files inside it<br>
mdelete   => delete ftp files<br>
mget      => get ftp files to local directory<br>
mode      => enable or disable passive mode (default passive mode is true)<br>
mput      => put local files on ftp<br>
quit      => quit ftp<br>
