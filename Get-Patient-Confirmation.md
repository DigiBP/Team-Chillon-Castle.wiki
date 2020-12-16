
<img width="700" alt="Patient_Confirmation" src="https://user-images.githubusercontent.com/67758661/101628735-89c9cb80-3a20-11eb-8add-7e3c68231833.png">

### HTTP Request (made to Camunda): 

| Parameter |     Value| 
| :---       |     :---      |
| URL  | https://drugtracker.herokuapp.com/rest/message | 
| Method   |POST| 
| Headers   | ```Content-Type: application/json```| 



### Payload: 

```
{"messageName": "Message_10kclha",
 "businessKey":{{BusinessKey}},
  "processVariables": {
    "NewPackage": { "value": "{{NewPackage}}", "type": "string" }
  }
}
```

### Payload parameters
| Parameter |     Explanation| Value to use|
| :---       |     :---      | :---|
| messageName  | The name of the message used in Camunda. | Message_10kclha |
| businessKey   |businessKey of the running instance in Camunda. |BusinessKey |
| processVariables   | A single variable containing the name, value and type of the variable. <p>This value will then be mapped inside the process. | NewPackage|
