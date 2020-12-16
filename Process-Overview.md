In the following, the As-Is Process and the To-Be Process of our Project work will be described. 
<br><br> 

# The As-Is Process
![As-Is Process](https://user-images.githubusercontent.com/73244755/101992452-b21d2880-3cb3-11eb-8adb-d5fdfe017508.png)

The topic is the drug therapy. The process we automated starts with the prescription of a drug and ends with the end of the drug therapy. 
<br>The focus will be on a reminder function, as the Chillon Castle team has already had its own experience with forgetting to take medication and to buy a new package. But first, let's desribe the steps in detail. <br> <br>
After getting a prescription from the doctor, the first thing you usually do is to look for a pharmacy. The difficulty with this is that you don't know whether the pharmacy you've chosen has the drug in stock or not.<br>
So that's something you only find out at your local pharmacy. 
<br><br>
If the drug is not available, you have to go home again until the pharmacy has received it. 
<br><br>
If the drug is in stock, you skip these steps and immediately end up at the intermediate event "Drug received". 
<br><br>
After having received the drug, the therapy starts and you have to take the medication regularly as prescribed. Here, too, we have identified a problem: Often there is no medication schedule on the prescription and you forget to take it. 
<br><br>
At some point, the package is empty. Then it depends on whether it is a temporary therapy (e.g., antibiotics) or a permanent prescription or medication that must always be taken (e.g., birth control pills, thyroid hormones). If the former is the case, the process is over. Otherwise, the pharmacy search begins again.  
<br> 
This process only consists of manual tasks. Time to change something about it!
<br><br>
# The To-Be Process
What luck! the Chillon Castle team has improved and digitalized the process. At last, medication therapy is no longer a problem. 
<br><br>
While the As-Is Process is shown from the patient's perspective, the To-be Process is described from the Drug Tracker's perspective.
<br><br>

![To-Be Process](https://user-images.githubusercontent.com/73244755/102214649-e45b9f80-3ed8-11eb-9e02-fa9e34a31f08.png)

The first step is, again, about receiving the prescription from the medical physician. (See [[here|Artificial-Intelligence]] for more information about the AI part) The prescription includes the following information:
<ul>
<li>Patient Name</li>
<li>Zip</li>
<li>e-Mail</li>
<li>Information, if patient prefers an ePharmacy or not</li>
<li>Name of the Drug</li>
<li>Medication Plan</li>
<li>Package Size</li>
</ul>
These information will be loaded into a patient database. 
<br><br>
What you can't see in the process is that an individual patient ID is now generated in the background. It is needed in the further process. (See [[here|Get-Data-and-Generate-Business-Key]] for more information)
<br><br>
Based on the input from the prescription regarding pharmacy preference, a Mail is sent to the patient with pharmacy information. Participating pharmacies are stored in a pharmacy database. Only those pharmacies are suggested to the patient which also have the respective drug in stock. Thus, it no longer happens that one chooses a pharmacy that has to order the drug first. (See [[here|Send-Mail-to-Patient-with-Pharmacy-Information]] for more information) The xor gateway displays the different options (ePharmacy or not). Subsequently, the gateway is merged again. Alternatively, this gateway could also have been represented in Integromat with a router. Nevertheless, in order to clarify what happens within the business process model, it was also represented in the camunda process.
<br><br>
Once the medication has been delivered or collected, the pharmacy confirms this using a Google Form and the individual patient ID. (See [[here|Get-Pharmacy-Confirmation]] for more information)
<br><br>
The DrugTracker thus knows when the therapy can start and sends the customer a calendar entry for taking the medication. The necessary information (medication plan and package size, on which basis the length of therapy is calculated) again comes from the patient database. (See [[here|Create-Calendar-Entry-for-Medication-Intake]] for more information)
<br><br>
3 days before the pack becomes empty, the patient receives a reminder by mail. He/she is also asked to inform the DrugTracker via a Google Form whether the treatment should be continued or not. (See [[here|Send-Reminder-to-Patient]] for more information)
<br><br>
If yes, the process starts again with sending the patient suitable pharmacies via Mail. In this case, the system automatically assumes that the prescription is a permanent one, so the information from the patient database remains. If something changes, the patient would have to refuse further treatment and upload a new prescription.
<br><br>
The process ends with the decision that the treatment should not be continued. In this case, the customer get's a conformation Mail about the end of the drug therapy. (See [[here|Confirm-Treatment-End]] for more information)