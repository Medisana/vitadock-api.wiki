## THIS INTERFACE IS DEPRICATED AND IS NOT AVAILABLE ANYMORE ##

The server can return a unique public user id that remains constant and unique for each user / application combination. It will be created the first time you access this interface: https://cloud.vitadock.com/data/publicusers/sync 
(other interfaces, e.g. for deleting or posting, are not supported)

Note: Currently, this is a global public user id. In the future, accessing this interface with different applications might end up returning different public user ids for each of them.

### Main values

No additional main values besides the standard values. Use the returned 'id' value as the public id.