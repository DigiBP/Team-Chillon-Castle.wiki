
<img width="700" alt="Patient_Confirmation" src="https://user-images.githubusercontent.com/67758661/101628735-89c9cb80-3a20-11eb-8add-7e3c68231833.png">

 

The Chillon Drug Tracker sends the patient a reminder a few days before running out of the drug.  

Clicking on the provided link, which is included in the reminder mail, leads to a [Google Forms](https://docs.google.com/forms/d/e/1FAIpQLSdlIxQjXDUEb427Nzel6AJRELq8gFuHE-RcE4QUQ5Y0j_mepQ/viewform). There the patient can indicate if the treatment continues or not. If the patient clicks yes, the process starts over from the beginning. If the patient clicks no, the process is finished and a last mail is sent. So, whenever a new form is submitted via [Google Forms](https://docs.google.com/forms/d/e/1FAIpQLSdlIxQjXDUEb427Nzel6AJRELq8gFuHE-RcE4QUQ5Y0j_mepQ/viewform), the Integromat scenario is triggered and sends an HTTP request to the Camunda instance (hosted on Herokuapp). For that a message is used in Camunda (Message Name: Message_10kclha).

Link to the Google Forms:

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
   "processVariables": 
   {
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
