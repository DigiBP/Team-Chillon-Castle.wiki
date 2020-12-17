<img width="1000" alt="Confirm_Treatment_End" src="https://user-images.githubusercontent.com/67758661/101808385-8fa1d880-3b16-11eb-86a0-a3dddd3c558f.png">
<br>
<br>

This service will only send an E-Mail to the patient if in the previous step ([Get Patient Confirmation](https://github.com/DigiBP/Team-Chillon-Castle/wiki/Get-Patient-Confirmation)) the patient indicates that no more drugs are needed. Thus, it is a final message to confirm that the treatment has ended. From the [patient database](https://docs.google.com/spreadsheets/d/1tbLYRSAfDMbr8cueQInhWVA6ISAD2c8kc9X7EonvOX8/edit?usp=sharing) we are able to get the variables needed for the E-Mail.
<p>To send the E-Mail, Google Mail is used with the following credentials: 
<ul>
<li> E-Mail: chillon.drugtracker@gmail.com</li>
<li> Password: ChillonDrugtracker2020 </li>
</ul>

### Request: 

| Parameter |     Value| 
| :---       |     :---      |
| URL  | https://hook.integromat.com/ipilubp2pab3ua6tltqd4rsfmx4t3oek | 
| Method   |POST| 
| Headers   | Map; ```Content-Type: application/json```| 
| Payload | ```out = JSON.stringify({"businessKey":businessKey});```|

### E-Mail template: 

Subject: Your Treatment is finished! 

Dear {PatientName},
<br>

you have finished your treatment with {PatientDrug}.
<br>

Thank you for using the Chillon DrugTracker.
<br>

We are glad that you feel better,
<br>

Your Chillon DrugTracker Team

