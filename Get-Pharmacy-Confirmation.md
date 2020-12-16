
<img width="705" alt="Pharmacy_Confirmation" src="https://user-images.githubusercontent.com/67758661/101630294-ffcf3200-3a22-11eb-89cc-aec93159441b.png">

Whenever a new form was submitted via Google Forms, then the Integromat scenario is triggered and sends a HTTP request to the Camunda instance (hosted on Herokuapp). For that a message is used in Camunda (Message Name: Message_0rs41im)

Link to the Google Forms:

### HTTP Request (made to Camunda): 

| Parameter |     Value| 
| :---       |     :---      |
| URL  | https://drugtracker.herokuapp.com/rest/message | 
| Method   |POST| 
| Headers   | ```Content-Type: application/json```| 



### Payload: 

```
{"messageName": "Message_0rs41im",
 "businessKey": {{Business Key}},
  "processVariables": {
    "timestamp": { "value": "{{Zeitstempel}}", "type": "string" }
   }
}
```

### Payload parameters
| Parameter |     Explanation| Value to use|
| :---       |     :---      | :---|
| messageName  | The name of the message used in Camunda. | Message_0rs41im |
| businessKey   |businessKey of the running instance in Camunda. |Business Key |
| processVariables   | A single variable containing the name, value and type of the variable. <p>This value will then be mapped inside the process. | Zeitstempel|