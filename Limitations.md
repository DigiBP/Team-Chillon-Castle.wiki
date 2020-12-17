The following limitations could be identified:
<br>
<br>

## General Process
* The payment process has been excluded as it is not in the focus.
* At the moment only one calendar entry for the whole therapy time frame is generated. Ideally, the patient gets a reminder for each drug intake. 
* There is only a limited number of pharmacies and drugs available to choose from. 
* In the pharmacy database some drugs were randomly chosen and assigned to be in stock of some pharmacies to visualize the process. A connection to real pharmacy databases could not be realized for this project. 
* Similarly, the pharmacy needs to confirm the patient received the drug via a Google Form. 
<br>

## AI Part
<ul>
<li>The AI system which reads the prescription is designed for the time being to run only for a modified prescription.</li>
<li>The handwriting recognition does not work perfectly without any spelling mistakes. However for the process to run smoothly, no spelling errors can be admitted. Therefore, a photo of a type written prescription is used for now. 
</ul>
<br>

## Service Tasks
<ul>
<li>There are several Integromat scenarios that only run every 15 minutes, anything less requires a paid subscription:</li>
<ul>
<li>Service to update the missing document(s). Google Mail scans for new mails which is only triggered every 15 minutes.</li>
<li>Service to get patient/pharmacy confirmation. Google Forms scans for new responses of the form which is only triggered every 15 minutes.</li>
</ul>
</ul>