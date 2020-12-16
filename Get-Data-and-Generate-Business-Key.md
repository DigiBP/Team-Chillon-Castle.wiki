<img width="1291" alt="Check Data" src="https://user-images.githubusercontent.com/67758661/101631074-132ecd00-3a24-11eb-8f4e-96508d730f1d.png">


### HTTP Request (made to Camunda): 

| Parameter |     Value| 
| :---       |     :---      |
| URL  | https://drugtracker.herokuapp.com/rest/message | 
| Method   |POST| 
| Headers   | ```Content-Type: application/json```| 



### Payload: 

```
{"messageName" : "ePrescription1", 
"businessKey": "{{businessKey}}",
"processVariables" : 
{"PatientName" : {"value" : "{{patientName}}", "type": "String"},
"PatientZIP" : {"value" : "{{patientZip}}", "type": "Integer"}, 
"ePharmacy" : {"value" : "{{ePharmacy?}}", "type": "String"}, 
"PatientEmail" : {"value" : "{{PatientEmail}}", "type": "String"},
"PatientDrug" : {"value" : "{{PatientDrug}}", "type": "String"},
"MedicationPlan" : {"value" : "{{MedicationPlan}}", "type": "String"},
"PackageSize" : {"value" : "{{PackageSize}}", "type": "Integer"}, 
"businessKey" : {"value" : "{{businessKey}}", "type": "Integer"}, 
"NumberOfDays" : {"value" : "{{NumberOfDays}}", "type": "Integer"}}}
```

### Payload parameters
| Parameter |     Explanation| 
| :---       |     :---      |
| messageName  | The name of the message used in Camunda. | 
| businessKey   |businessKey of the running instance in Camunda. | 
| processVariables   | All variables used for the Chillon Drugtracker process. | 