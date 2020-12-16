# Send Reminder to Patient

<img width="800" alt="Send_Reminder_Patient" src="https://user-images.githubusercontent.com/67758661/101629586-e37ec580-3a21-11eb-81f0-21ee30483357.png">

This service sends a reminder a few days before the patient runs out of the drug. 
<p>By clicking on the provided link in the mail, the patient needs to indicate on a GForm if the treatment should be continued or not. <br> If the patient clicks "yes" the process will start from the beginning with receiving a mail with the suitable pharmacies that have the prescribed drug in stock (see here...). If the patient clicks "no", the treatment is finished. 
<p> From the Google Sheet (Patient Database) we are able to get the {PatientName}, {BusinessKey} and {PatientDrug}.
<p>To send the E-Mail, GMAIL is used with the following credentials: 
<ul>
<li> E-Mail: chillon.drugtracker@gmail.com</li>
<li> Password: ChillonDrugtracker2020 </li>
</ul>

### Request: 

| Parameter |     Value| 
| :---       |     :---      |
| URL  | https://hook.integromat.com/usb4wppdls6stg39p7nhxigayv6gwjfr | 
| Method   |POST| 
| Headers   | Map; ```Content-Type: application/json, Accept: application/json```| 
|Payload| ```out = JSON.stringify({"businessKey":businessKey});```|

### E-Mail template: 

Subject: Reminder: Drug almost empty

Dear {PatientName},

you are running out of {PatientDrug}.

Please fill out the following <a href="https://docs.google.com/forms/d/e/1FAIpQLSdlIxQjXDUEb427Nzel6AJRELq8gFuHE-RcE4QUQ5Y0j_mepQ/viewform?usp=sf_link">form</a> by indicating if you need to continue your treatment or not. 
<p>Do not forget to also fill in your patient ID: {BusinessKey}. 

Should you have any further questions you can reach out to chillon.drugtracker@gmail.com.

Get well soon, 

Your Chillon Drugtracker Team



