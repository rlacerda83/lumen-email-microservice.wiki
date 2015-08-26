The service is only available through the API.
For details on how to make calls, access the page [← Making Requests To API](https://github.com/rlacerda83/lumen-email-microservice/wiki/Makint Request To API)

### Parameters

Field     | Required | Type   | Description   
:---------|:---------|:-------|:---------------------
to        | yes      | string | Receiver email
from      | no       | string | if not informed uses the configuration file
reply_to  | no       | string | Reply e-mail
origin    | no       | string | Defines the origin of the email
send_type | yes      | string | Defines the send method **queue** / **now**
save      | no       | boolean| Defines if the email is stored in the database
cc        | no       | array  | Cc emails
bcc       | no       | array  | Bcc emails
subject   | yes      | string | Email subject
html      | yes      | text   | Email body


### API Methods

Request Type | URL             | Description   
:------------|:----------------|:--------------------------- 
GET          | api/emails      | Returns all emails saved in the database *
GET          | api/emails/id   | Returns the requested email
DELETE       | api/emails/id   | Deletes the email
POST         | api/emails/send | Send email based in the parameters tables

It can sort and filter fields in the method that returns all mail.
These features are provided by QueryParser API package, see more details in the documentation from this link:[QueryParser Wiki](https://github.com/rlacerda83/lumen-api-query-parser/wiki/Usage)


[← Configuration](https://github.com/rlacerda83/lumen-email-microservice/wiki/Installation) | [Making Requests To API →](https://github.com/rlacerda83/lumen-email-microservice/wiki/Making Requests To API)