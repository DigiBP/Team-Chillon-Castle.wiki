# Send Reminder to Patient

<img width="800" alt="Send_Reminder_Patient" src="https://user-images.githubusercontent.com/67758661/101629586-e37ec580-3a21-11eb-81f0-21ee30483357.png">

This service sends a reminder 3 days before the patient runs out of the drug. The timer is set directly in Camunda. To be able to test our process, we have chosen the following timer duration: ```PT1M```. The duration is a dynamic variable depending on the end date of the medication plan, which cannot be handled without a java class.  Within the E-Mail a link is sent, where the patient has to send a confirmation, if the treatment is finished or not (details see [here](https://github.com/DigiBP/Team-Chillon-Castle/wiki/Get-Patient-Confirmation)). 
From the [patient database,](https://docs.google.com/spreadsheets/d/1tbLYRSAfDMbr8cueQInhWVA6ISAD2c8kc9X7EonvOX8/edit?usp=sharing) we are able to get the variables needed for the E-Mail.



<p>To send the E-Mail, Google Mail is used with the following credentials: 
<ul>
<li> E-Mail: chillon.drugtracker@gmail.com</li>
<li> Password: ChillonDrugtracker2020 </li>
</ul>

### Request: 

| Parameter |     Value| 
| :---       |     :---      |
| URL  | https://hook.integromat.com/usb4wppdls6stg39p7nhxigayv6gwjfr | 
| Method   |POST| 
| Headers   | Map; ```Content-Type: application/json```| 
|Payload| ```out = JSON.stringify({"businessKey":businessKey});```|

### E-Mail template: 

Subject: Reminder: Drug almost empty

Dear {PatientName},

you are running out of {PatientDrug}.

Please fill out the following <a href="https://docs.google.com/forms/d/e/1FAIpQLSdlIxQjXDUEb427Nzel6AJRELq8gFuHE-RcE4QUQ5Y0j_mepQ/viewform?usp=sf_link">form</a> by indicating if you need to continue your treatment or not. 
<p>Do not forget to also fill in your patient ID: {BusinessKey}. 

Should you have any further questions you can reach out to chillon.drugtracker@gmail.com.

Get well soon, 

Your Chillon DrugTracker Team



