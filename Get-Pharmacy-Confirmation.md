
<img width="705" alt="Pharmacy_Confirmation" src="https://user-images.githubusercontent.com/67758661/101630294-ffcf3200-3a22-11eb-89cc-aec93159441b.png">

The pharmacy has to confirm, that the patient received the drug. This is done by simply submitting the patient ID via [Google Forms](https://docs.google.com/forms/d/e/1FAIpQLSdF8RJAyRuUuCu3af-3a4_LmaKEE6ebuqUplmPJCxX79SdAOw/viewform), then the Integromat scenario is triggered and sends an HTTP request to the Camunda instance (hosted on Herokuapp). For that, a message is used in Camunda (Message Name: Message_0rs41im). 

This confirmation then triggers the creation of the [patient's treatment plan.](https://github.com/DigiBP/Team-Chillon-Castle/wiki/Create-Calendar-Entry-for-Medication-Intake)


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
  "processVariables": 
   {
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