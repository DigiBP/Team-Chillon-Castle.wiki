# Get Patient Confirmation

<img width="700" alt="Patient_Confirmation" src="https://user-images.githubusercontent.com/67758661/101628735-89c9cb80-3a20-11eb-8add-7e3c68231833.png">


### Request: 

| Parameter |     Value| 
| :---       |     :---      |
| URL  | https://drugtracker.herokuapp.com/rest/message | 
| Method   |POST| 
| Headers   | Content-Type: application/json| 
|Request Content| `{"messageName": "Message_10kclha","businessKey":{{BusinessKey}}, "processVariables": {"NewPackage": { "value": "{{NewPackage}}", "type": "string" }}}` |
