## In General
The Package `ServerCommunication`contains all Classens wich directly communicates with the the [Server](https://github.com/OpenHistoricalDataMap/DowloadWebService)

## FtpClient
Wraps the Apache [FTPClient](https://commons.apache.org/proper/commons-net/apidocs/org/apache/commons/net/ftp/FTPClient.html) to our needs.
### Provides the methods  
* `connect()` which connects to the server defined in Variables
* `closeConnection` which logout and disconects from the server
* `getDirList(String path)`which returns an array `FTPFile[]` which contains all directories.
you can leave path ass an empty string ("") if you want the server to read from the standard directory
or you can choose a specific directory by setting path to "/namOfYourDir"

## FtpTaskDirListing
Lists directories hosted on FTP Remote Server.

## FtpTaskFileListing
Lists files hosted on FTP Remote Server

## FtpTaskFileDownloading
Downloads files from FTP Remote Server

## Variables
Contains all needed information about the Server such as IP address, ports and (ftp) user ingerdients.
You need to chane the in case you host your own Server on a different location.