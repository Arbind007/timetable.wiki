## Login
## Endpoint :- /stulogin
### Type : POST
### Params :
* email: username for login  
* password : password for the username   
* Response:
* status : returns Success if login is successfully else Failure
### Sample Reqs :
{"name":"arbind","password":"arbind123"}
### Sample Response :
{"status": "Success"}

## Endpoint :- /stusignup
### Type : POST
### Params :
* email: username for login  
* password : password for the username   
* Response:
* status : returns Success if login is successfully else Failure
### Sample Reqs :

### Sample Response :
[
  {
    "_id": "61de4ceb1d6f1712b268243e",
    "sensor_reading": "30",
    "date": "Wed Jan 12 2022 09:07:15",
    "__v": 0
  },
  {
    "_id": "61de4ce51d6f1712b268243c",
    "sensor_reading": "42.2",
    "date": "Wed Jan 12 2022 09:07:09",
    "__v": 0
  }
]