The service is only available through the API.
For details on how to make calls, access the page [← Making Requests To API](https://github.com/rlacerda83/lumen-email-microservice/wiki/Makint Request To API)

## Parameters

Field     | Required | Type   | Description   
:--------:|:--------:|:------:|:---------------------: 
to        | yes      | string | Receiver
from      | no       | string | if not informed uses the configuration file
origin    | no       | string | Defines the origin of the email
send_type | yes      | string | Defines the send method **queue** / **now**
cc        | no       | array  | Cc emails
bcc       | no       | array  | Bcc emails
subject   | yes      | string | Email subject
html      | yes      | text   | Email body

### Get All Emails:
To make the ordering, you need only send a parameter called sort, and the value should be the field you want to sort.

**Sort asc**:
- Example call - `http://yourapi.com/users?sort=id`
- Result - `Select * from users order by id asc;`

**Sort desc**:
To sort desc need to put the character **-** before the field.

- Example call - `http://yourapi.com/users?sort=-id`
- Result - `Select * from users order by id desc;`

To order multiple fields, you must separate the fields by commas.

**Sort multiple**:
- Example call - `http://yourapi.com/users?sort=id,name`
- Result - `Select * from users order by id, name asc;`

### Filter Example:
To make the filter, you need to send a parameter with the name of the field, and the value should be the value you want to filter.

You can send more than one value per field, separating them with commas.

**Filter simple**:
- Example call - `http://yourapi.com/users?id=2`
- Result - `Select * from users where id = 2;`

**Filter multiple value**:
- Example call - `http://yourapi.com/users?id=1,5`
- Result - `Select * from users where (id = 1 or id = 5);`

**Combined filters**:
- Example call - `http://yourapi.com/users?id=1&name=Alex`
- Result - `Select * from users where id = 1 and name = 'Alex';`

[← Installation](https://github.com/rlacerda83/lumen-api-query-parser/wiki/Installation)