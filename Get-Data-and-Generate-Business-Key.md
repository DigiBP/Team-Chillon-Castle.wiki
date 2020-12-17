<img width="1291" alt="Check Data" src="https://user-images.githubusercontent.com/67758661/101631074-132ecd00-3a24-11eb-8f4e-96508d730f1d.png">

As described in the [AI part](wiki/Artificial-Intelligence), the prescription is directly transferred to our [patient database](https://docs.google.com/spreadsheets/d/1tbLYRSAfDMbr8cueQInhWVA6ISAD2c8kc9X7EonvOX8/edit?usp=sharing). 
 
The scenario starts with the module "Watch Rows", which checks if a new row has been added to the [patient database](https://docs.google.com/spreadsheets/d/1tbLYRSAfDMbr8cueQInhWVA6ISAD2c8kc9X7EonvOX8/edit?usp=sharing). If this is the case, the scenario and thus the process in Camunda is triggered automatically. 

In a next step a random business key (or patient ID) is created and set per instance (```{{round(random * 1000)}}```), which will be used throughout the process. To ensure that this key is inserted in the correct row, we have defined a variable "rowNumber" that is increased by 1 after each cycle. 

The newly created business key is then sent directly to our [patient database](https://docs.google.com/spreadsheets/d/1tbLYRSAfDMbr8cueQInhWVA6ISAD2c8kc9X7EonvOX8/edit?usp=sharing). 

Last but not least, in order to continue our process, the necessary variables are submitted by an HTTP request to Camunda:  

### HTTP Request (made to Camunda): 

| Parameter |     Value| 
| :---       |     :---      |
| URL  | https://drugtracker.herokuapp.com/rest/message | 
| Method   |POST| 
| Headers   | ```Content-Type: application/json```| 



### Payload: 

```
{"messageName" : "ePrescription2", 
 "businessKey": "{{businessKey}}",
  "processVariables" : 
   {
   "PatientName" : {"value" : "{{patientName}}", "type": "String"},
   "PatientZIP" : {"value" : "{{patientZip}}", "type": "Integer"}, 
   "ePharmacy" : {"value" : "{{ePharmacy?}}", "type": "String"}, 
   "PatientEmail" : {"value" : "{{PatientEmail}}", "type": "String"},
   "PatientDrug" : {"value" : "{{PatientDrug}}", "type": "String"},
   "MedicationPlan" : {"value" : "{{MedicationPlan}}", "type": "String"},
   "PackageSize" : {"value" : "{{PackageSize}}", "type": "Integer"}, 
   "businessKey" : {"value" : "{{businessKey}}", "type": "Integer"}, 
   "NumberOfDays" : {"value" : "{{NumberOfDays}}", "type": "Integer"}
   }
}
```

### Payload parameters
| Parameter |     Explanation| Value to use|
| :---       |     :---      | :---|
| messageName  | The name of the message used in Camunda. |ePrescription2 |
| businessKey   |businessKey of the running instance in Camunda. |businessKey |
| processVariables   | A list of objects containing the name, value and type of the variable. <p>These values will then be mapped inside the process. | see above|