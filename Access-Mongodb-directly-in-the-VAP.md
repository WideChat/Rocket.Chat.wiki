## Requirements
* Access to the VAP using kubectl
* Login creds for mongodb (stored in lastpass)

## Example
* Find the mongodb primary pod
    - ```kubectl get pods -n chatbot-messaging```
* SSH to the mongodb primary pod
    - ```kubectl exec -it rocketchat-mongodb-0 /bin/bash -n chatbot-messaging```
* Login to the mongo shell
    - ```mongo -u root -p <root_password>```
    - ```use rocketchat```
    - ```show collections``` - this will show you all the tables in the db
    - ```db.<collectionName>.find().pretty()``` - this will show you all the contents of a designated collection
    - ```db.rocketchat_room.find({ "_id": "<room_id>"}).pretty()``` - this will show just the room indicated in the dict