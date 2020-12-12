Welcome to the Team-Hallwyl-Castle wiki!

Menu:
* [1. Introduction](#1-introduction)
* [2. AS-IS Process](#2-as-is-process)
* [3. TO-BE Process](#3-to-be-process) 
* [4. Running the Process](#4-running-the-process)
* [5. Links to Deliverables](#5-links-to-deliverables) 


## 1 Introduction

### Improved anesthetic patient management 

When a patient is programmed for surgery, he is scheduled to see the anesthetist prior to the intervention. A great deal of information must be gathered during the preanesthetic consultation (current treatments, health conditions, previous surgeries). This information is often missing or unavailable until the moment of the consultation. During the consultation, many important decisions regarding pre-, peri- and post-operative care are taken. Communication with the General Practitioner or with other specialists is often necessary to organise preoperative exams or to manage the patient’s treatment before admission. The anesthesia protocol is decided according to the type of surgery, the length of stay (inpatient or outpatient settings) and must of course be tailored to fit the patient’s condition. Particular exams and postoperative care are also adapted and organised during this consultation. 

On the day of the surgery, the patient is often taken care of by another anesthetic team and it is therefore of the utmost importance that this team is thoroughly informed of the decisions taken during the preanesthetic consultation. It ensures that the patient receives the right treatment, that the last exams have been seen and analysed and that each step of the anesthesia corresponds to what was previously discussed with him. 


## 2 AS-IS Process 

The current pre-surgery Anesthesia consultation process has a number of sub-optimal aspects.  At the same time, this process is a critical step to ensure that the right anesthesia plan is put in place for each and every patient, and a number of important decisions are made based on the information provided. The current process therefore can unfortunately have a negative impact on the patient journey and the surgery preparation process as a whole.

It is indeed common for the anesthetist to possess insufficient or incomplete patient information at the point of the consultation. This is caused by two main factors; firstly a lack of integration between the scheduling of the patient consultation and the request for information between the hospital and the patient’s family doctor or general practitioner. This creates a risk that the patient arrives for the consultation, but the required health information has not yet been provided. Secondly, there is a lack of standardization of the patient information requests, so the family doctor may not always know which patient health data is required to conduct a full anesthesia assessment, with the risk that key information is missing at the consultation. Both situations mean the anesthetist is then not able to complete the anesthesia assessment.

Furthermore, even in cases where all the necessary information is available to the anesthetist at the consultation, our experts from the field of Anesthesia confirm that further issues exist regarding how the information is used to make an Anesthesia risk assessment. A major failing of the current process is the inconsistent and subjective calculation of anesthesia risk categories, or ASA score, with a need for an evidence-based algorithm to support the ASA assessment.

In summary, the current process has consequences for the actors involved:
* For Anesthetists, there is frequent disruption and inefficiency in their consultation process, and their decisions may be compromised by incomplete information.
* For surgeons, there is a risk of disrupted surgery schedules due to delays in the Anesthesia consultation and assessment process.
* For the patient, there is a risk of surgery delay, and in the worst case, sub-standard surgery preparation and care.

We believe that there is tremendous potential to improve this process through the digitization of patient information collection, integration of scheduling and patient information requests, and automated risk assessment.
  

## 3 TO-BE Process  

The main goal of a new model is to minimize the usage of human resources and to perform the surgery as soon as possible. 

A digital consultation tool should be designed to help the anesthetist compute the anesthetic risk and to decide which management is best adapted to each particular patient. If the risk is considered too high, the surgery should be either postponed pending further investigations or even cancelled should the risk be deemed too high. 

The following development steps were considered important improvements to ensure complete and timely provision of patient data, and to ensure better personalized patient management in anesthetic care: 
* Digitalisation of documentation 
* Flow of information between different systems/institutions 
* Risk assessment  
* Decision support tool 

Step-by-step review of implemented improvements: 

**1. The process of scheduling appointment**

* in the process «as-is» scheduling anesthesia consultation is a human task; in the model «to-be» the same task will be done automatically with the help of an external software 

> For this step, a schedule was created in [Vyte API](https://www.vyte.in) with defined available slots for appointment (from 8 to 12 and 13 to 18, Monday to Friday). When the process starts it looks for free slots for a period extending from 14 to 21 days after the request has been submitted. It then automatically books the first free slot for our patient.

**2. Sending appointment**

* in the process «as-is» the appointment is then sent to the patient by regular mail and it is again a human task which can be subject to error (wrong date/time, wrong patient, etc)
* in the e-mail, the patient receives a link to a form, where he provides all the information needed to perform an appointment

> In our new model, the appointment is sent by e-mail to the patient and the information is directly gathered from the http answer from the Scheduling API. Integromat was used to as integration software as a service to pass the information and automatize the process.

<a href="url"><img src="https://github.com/DigiBP/Team-Hallwyl-Castle/blob/master/src/main/resources/Integromat/Images/send%20email.png" align="center" height="300" width="600" ></a>
<a href="url"><img src="https://github.com/DigiBP/Team-Hallwyl-Castle/blob/master/src/main/resources/Integromat/Images/send%20email%20content.png" align="center" height="400" width="250" ></a>

**3. Documents are checked in advance**
 
* In the process “as-is” documents are checked during the doctor’s appointment, in the model “to-be” they are checked in advance, making the length of doctor appointment shorter as well as the whole process faster, using automatic external services instead of human resources 
* In the process “as-is” information about the patient are being gathered in the data store, in the model “to-be” the data is then sent to external service integromat 
* After 7 days, the model checks (thanks to the patient ID) if the patient filled out the form. If it is not the case the appointment is canceled and the process must be started again.
* if a patient did not fill out the form in 7 days – with a help of timer, consultation is automatically cancelled 

  

5. Machine learning does the risk assessment based on received data 

* In the process “as-is” the risk assessment is done by a human, in the model “to-be” it is done with a help of machine learning, which was trained with data set and decision table 
* The “ASA score” prediction is done with a help of machine learning  

The path of surgery is done with a help of decision table based on “ASA score” 

 
## 4 Running the Process 

## 5 Links to Deliverables 