To implement this service, it was first considered to integrate automated decision making and modeling. Since  the decision "ePharmacy: yes/no" is only based on one variable and is a rather simple decision, the direct implementation with Integromat fits better. The requirement of this project to implement an automated decision making and modeling in our process was therefore rejected.

## 1. Send E-Mail to Patient with ePharmacy Information

<img width="1238" alt="Mail_ePharmacy" src="https://user-images.githubusercontent.com/67758661/101630532-458bfa80-3a23-11eb-86f3-0ac99e1fadf0.png">

After the patient uploaded a photo of the prescription (see [here](https://github.com/DigiBP/Team-Chillon-Castle/wiki/Artificial-Intelligence)), the patient receives this E-Mail to help to choose an ePharmacy. That way the patient can immediately start the treatment and does not have to wait until the drug is back in stock.  

We use the module "Text Aggregator" to provide the needed information from the ePharmacies. For this, we filter the pharmacy database by ```ePharmacy == yes```. The output contains the following content and is represented as {{21.text}}: 
```
<ul>
   <li>{{name}},{{link ePharmacy}}</li>
</ul> 
```

The patient simply has to choose from one of the ePharmacies and order the drug. 

<p>To send the E-Mail, Google Mail is used with the following credentials: 
<ul>
<li> E-Mail: chillon.drugtracker@gmail.com</li>
<li> Password: ChillonDrugtracker2020 </li>
</ul>

### Request: 

| Parameter |     Value| 
| :---       |     :---      |
| URL  | https://hook.integromat.com/5451qi4l9bi3mntr2td8uyzohxg8q99v | 
| Method   |POST| 
| Headers   | Map; ```Content-Type: application/json```| 
|Payload| ```out = JSON.stringify({"businessKey":businessKey});```|

### E-Mail template: 

Subject: Choose your ePharmacy

Dear {{patientName}},

thank you very much for submitting your prescription through Chillon DrugTracker! 

Below you will find possible pharmacies where you can choose from, click on the link and order your drug. 

{{21.text}} 

Please provide your patient ID {{businessKey}} to the chosen ePharmacy. Otherwise, we will not be able to process your medication plan. 

Should you have any further questions you can reach out to chillon.drugtracker@gmail.com.

Get well soon, 

Your Chillon DrugTracker Team


## 2. Send E-Mail to Patient with Pharmacy Information

<img width="1238" alt="Mail_pharmacy" src="https://user-images.githubusercontent.com/67758661/101630852-b501ea00-3a23-11eb-9ca4-5621ec21d092.png">

After the patient uploaded a photo of the prescription (see [here](https://github.com/DigiBP/Team-Chillon-Castle/wiki/Artificial-Intelligence)), the patient receives this E-Mail to help to choose a pharmacy that has the prescribed drug in stock (filter: ```drug in stock contains patientDrug```). That way the patient can immediately start the treatment and does not have to wait until the drug is back in stock.  

We use the module "Text Aggregator" to provide the needed information from the pharmacies. For this, we filter the pharmacy database by ```pharmacy == no```. The output contains the following content and is represented as {{17.text}}: 
```
<ul>
   <li>{{name}}, {{street}}, {{zip code}} {{city}}, {{opening hours}}</li>
</ul>
```
Now the patient simply has to choose from one of them and visit the pharmacy to get the drug.

<p>To send the E-Mail, Google Mail is used with the following credentials: 
<ul>
<li> E-Mail: chillon.drugtracker@gmail.com</li>
<li> Password: ChillonDrugtracker2020 </li>
</ul>

### Request: 

| Parameter |     Value| 
| :---       |     :---      |
| URL  | https://hook.integromat.com/qcbviqs5kr2iwii7yc3lyhiglhdwru4i | 
| Method   |POST| 
| Headers   | Map; ```Content-Type: application/json```| 
|Payload| ```out = JSON.stringify({"businessKey":businessKey});```|

### E-Mail template: 

Subject: Choose your pharmacy

Dear {{patientName}},

thank you very much for submitting your prescription through Chillon DrugTracker! 

Below you will find pharmacies in your area that have {{patientDrug}} in stock: 

{{17.text}}

Please provide your patient ID {{businessKey}} to the chosen pharmacy. Otherwise, we will not be able to process your medication plan. 

Should you have any further questions you can reach out to chillon.drugtracker@gmail.com.

Get well soon, 

Your Chillon DrugTracker Team

