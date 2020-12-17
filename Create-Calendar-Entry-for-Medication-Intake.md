

<img width="1328" alt="Create_Calendar_Entry" src="https://user-images.githubusercontent.com/67758661/101630042-96e7ba00-3a22-11eb-9c93-81a614695e22.png">

The patient receives a treatment plan with the information from the prescription. This is done by sending an E-Mail with an invitation to the treatment plan as an event in Google Calendar. The treatment starts the day after the pharmacy confirmed that the patient received the drug (```Start Date: {{addDays(Zeitstempel; 1)}}```).  

The calendar invite is set for the duration of her treatment (```End Date: {{addDays(Zeitstempel; sum(1; NumberOfDays))}}```). From the [patient database](https://docs.google.com/spreadsheets/d/1tbLYRSAfDMbr8cueQInhWVA6ISAD2c8kc9X7EonvOX8/edit?usp=sharing), we are able to get the variables needed for the Google Calendar Event. 

<p>To create an Google Calendar Event, Google Mail is used with the following credentials: 
<ul>
<li> E-Mail: chillon.drugtracker@gmail.com</li>
<li> Password: ChillonDrugtracker2020 </li>
</ul>

### Request: 

| Parameter |     Value| 
| :---       |     :---      |
| URL  | https://hook.integromat.com/b6t9okdp3kq45uj4jcvuywibya4ync6x | 
| Method   |POST| 
| Headers   | Map; ```Content-Type: application/json```| 
|Payload| ```out = JSON.stringify({"businessKey":businessKey});```|

### Google Calendar Event template: 

Event Name: Your Medication Plan for {{PatientDrug}}

Dear {{patientName}},

this is your medication plan for {{patientDrug}}. Please take your medication as follows: 
<ul>
<li> Morning: {{Morgens}}</li>
<li> Midday: {{Mittags}}</li>
<li> Evening: {{Abends}}</li>
</ul>

Should you have any further questions you can reach out to chillon.drugtracker@gmail.com.


Get well soon, 

Your Chillon DrugTracker Team
