## In General
This package conatins all classes related to persistence, the local files and the remote (ftp) files.

## MapFileSingleton
This singleton holds a refrence to a local map `File` choosen my the user. 
This map will be displayed in the `FragmentNavigation` and can be chaned by the user at any time.

### Methods 

| Name | Returns | Parameters | Description | Notes |
|-|-|-|-|-|
| MapFileSingleton() ||||(Singleton) private constructor| 
| getInstane() | MapFileSingleton, the instance ||Will return the saved instance or a new instance in case it wasnt initialized before||
|getFile() | File, the saved file ||returns the saved file||
|setFile(File) | void ||setter for the referenced File||

## RemoteDirectory
A class to discribe a remote directory (from the FFTPServer).
Used in `FtptaskDirListing`.


### Methods 

| Name | Returns | Parameters | Description | Notes |
|-|-|-|-|-|
| RemoteDirectory(String, String) ||path = the path of the dir on the FTPServer, String creationDate| |constructor| 
|getFilename() | String, the name of the file||Getter for the filename||
|getCreationDate() | String, the creationdate||Getter for the creation date||
|getPath() | String, the path of the dir on the FTPServer||Getter for the path|
|setFilename() |void|String, the name of the file|Setter for the filename||
|setCreationDate()|void|String, the creation date|Setter for the creation date||
|setpath() |void|Strin, the path of the dir|Setter for the path|
