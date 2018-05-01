# user requests

***

## getting all contacts for a user
**GET  **/allContacts   
needed parameters (in req.query): **id**  -> the reuester user's mongoID

***

## adding contact to requester user
**POST  **/addContact
needed parameters (in req.body):  **number **-> the contact's number
                                  **adderId **-> the requester user's mongoID

***

## deleting specific contact from contacts list
**DELETE **/deleteContact
needed parameters (in req.body): **id** -> requster user MongoID
                                 **deletingContactId** -> target user for deleting from requeter's cantacts list