## DAC (Digital Anesthesia Consultation) Project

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

Furthermore, even in cases where all the necessary information is available to the anesthetist at the consultation, further issues exist regarding how the information is used to make an Anesthesia risk assessment. A major failing of the current process is the inconsistent and subjective calculation of anesthesia risk categories, or ASA score, with a need for an evidence-based algorithm to support the ASA assessment.

In summary, the current process has consequences for the actors involved:
* For Anesthetists, there is frequent disruption and inefficiency in their consultation process, and their decisions may be compromised by incomplete information.
* For surgeons, there is a risk of disrupted surgery schedules due to delays in the Anesthesia consultation and assessment process.
* For the patient, there is a risk of surgery delay, and in the worst case, sub-standard surgery preparation and care.

We believe it is possible to improve this process through the digitization of patient information collection, integration of scheduling and patient information requests, and automated risk assessment.

<img src="https://github.com/DigiBP/Team-Hallwyl-Castle/blob/master/src/main/resources/Full BPMN and DMN/AS-IS.png" width=100%></img>

## 3 TO-BE Process  

The main goal of a new model is to minimize the usage of human resources and to perform the surgery as soon as possible. 

A digital consultation tool should be designed to help the anesthetist compute the anesthetic risk and to decide which management is best adapted to each particular patient. If the risk is considered too high, the surgery should be either postponed pending further investigations or even cancelled should the risk be deemed too high. 

The following development steps were considered important improvements to ensure complete and timely provision of patient data, and to ensure better personalized patient management in anesthetic care: 
* Digitalisation of documentation 
* Flow of information between different systems/institutions 
* Risk assessment  
* Decision support tool 

<img src="https://github.com/DigiBP/Team-Hallwyl-Castle/blob/master/src/main/resources/Full BPMN and DMN/TO-BE.png" width=100%></img>

Step-by-step review of implemented improvements: 

**1. The process of scheduling appointment**

* in the process «as-is» scheduling anesthesia consultation is a human task; in the model «to-be» the same task will be done automatically with the help of an external software 

> For this step, a schedule was created in [Vyte API](https://www.vyte.in) with defined available slots for appointment (from 8 to 12 and 13 to 18, Monday to Friday). When the process starts it looks for free slots for a period extending from 14 to 21 days after the request has been submitted. It then automatically books the first free slot for our patient.

**2. Sending appointment**

* in the process «as-is» the appointment is then sent to the patient by regular mail and it is again a human task which can be subject to error (wrong date/time, wrong patient, etc)
* in the e-mail, the patient receives a link to a form, where he provides all the information needed to perform an appointment

> In our new model, the appointment is sent by e-mail to the patient and the information is directly gathered from the http answer from the Scheduling API. Integromat was used to as integration software as a service to pass the information and automatize the process.

<img src="https://github.com/DigiBP/Team-Hallwyl-Castle/blob/master/src/main/resources/Integromat/Images/send%20email.png" align="center" width=50%></img>
<img src="https://github.com/DigiBP/Team-Hallwyl-Castle/blob/master/src/main/resources/Integromat/Images/send%20email%20content.png" align="center" width=25%></img>


**3. Digital Patient Form**
 
* In the "as-is" process the patient needs to fill a form on paper and needs to bring it with him to the consultation. There is the risk, that he either forgets the form or just did not provide all necessary information.
* In the "to-be" process the patient fills out the form digitally prior to appointment. Every field is mandatory, so we can ensure that the patient fills everything needed and no important information is missing.

> In our new model the patient fills out a Google Forms and the data is then stored. After seven days the system checks if the patient filled out the form. We used Integromat as an integration software as a service to pass the information back to the process.

<img src="https://github.com/DigiBP/Team-Hallwyl-Castle/blob/master/src/main/resources/Integromat/Images/Retrieve%20Patient%20Information%20scenario%20(1).png" align="center" width=60% ></img>

<img src="https://github.com/DigiBP/Team-Hallwyl-Castle/blob/master/src/main/resources/Integromat/Images/Retrieve%20Patient%20Information%20scenario%20(2).png" align="center" width=30%></img>
<img src="https://github.com/DigiBP/Team-Hallwyl-Castle/blob/master/src/main/resources/Integromat/Images/Retrieve%20Patient%20Information%20scenario%20(3).png" align="center" width=30%></img>

**4. Check Form Completeness** 

* In the "as-is" process, it is possible for the patient to come to the consultation without his completed form or with not enough information about his health status. Even if the form is complete the anesthetist can only see it when the patient gives it during the consultation   
* In the "to-be" process, the patient must complete his form for the consultation to take place.

> After 7 days, the model checks (thanks to the patient ID) if the patient filled out the form. If it is not the case the appointment is canceled and the process must be started again.
 
**5. Machine learning for risk assessment** 

* In the process “as-is” the risk assessment is done by a human, in the model “to-be” it is done with the help of machine learning 

> A dataset of 300 fictitious patients was generated. Random data were generated for 7 characteristics (smoking status, alcohol consumption, BMI, pacemaker, heart disease, recent heart disease and other severe illness) asked in the patient form and important for determining the ASA risk score. The data were manually corrected when necessary (if pacemaker is true then heart disease is true) and scored by an anesthetist following the ASA recommendations. This dataset was used to create and train a machine learning model on [bigML](https://bigml.com). This ML model was then used as remote API to make ASA score prediction on the data entered by the patient.

<img src="https://github.com/DigiBP/Team-Hallwyl-Castle/blob/master/src/main/resources/Machine%20Learning/ML%20model%202.png" align="center" width=40%></img>
<img src="https://github.com/DigiBP/Team-Hallwyl-Castle/blob/master/src/main/resources/Machine%20Learning/ML%20prediction.png" align="center" width=40% ></img>  

**6. Anesthetic Path Decision Support Tool** 

* The DAC is now used as a Decision Support tool, where the ML algorithm-generated ASA is used to compliment the physician's own Expert Opinion, based on his/her physical consultation with the patient (where all the basic patient information is also available).

>  To execute this, the Business Rule Task 'Decide Assessment Path' automatically takes the ML-generated ASA score plus the Expert Opinion input that is requested in the 'Consult Patient' user task.' 

![](https://github.com/DigiBP/Team-Hallwyl-Castle/blob/master/src/main/resources/Full%20BPMN%20and%20DMN/decision%20table.png?raw=true)

> Based on a set of Business Rules in the decision table 'DecideAssessmentPath', the decision table automatically triages the patient anesthetic path to "Proceed to Anesthesia Prep', 'Conduct Further Assessment' or 'Notify surgery cancellation'.  The rules have been set such the ML-generated score will take precedence in cases that are clearly low risk based on the patient information, enabling the patient to proceed to subsequent anesthetic path steps (preventing any unnecessary delays), but will intervene to recommend further assessment in cases where there is significant risk based on the ML-generated score but the physician has indicated to further assessment required.  The physician retains the ability to over-rule if he/she believes for whatever reason the patient should not undergo anesthesia.

## 4 Running the Process

**1. Entering correct data**

When the process begins, it is really important to enter correct data. The e-mail address should be a valid one that you have access to, otherwise you won't receive the e-mail destined to the patient. The patient ID is also very important as it allows patient identification during the whole process. We used 6-digits numbers to identify our patient. You can either create a new patient ID or use one that is already existing (see next point Patient Database).

**2. Patient Database**

To test the whole process, we created fake patient ID. [Here](https://github.com/DigiBP/Team-Hallwyl-Castle/blob/master/src/main/resources/Google%20Forms%20Data/Patient%20Information%20Form%20Answers%20-%20Form%20Answers.csv) you can find a link to the already existing patients so you don't have to create new ones. Remember that a patient ID is unique and if the same ID is used for different patients it might create troubles.

**3. Timeline trick**

For testing purposes we defined the waiting time before checking the patients database to 3 minutes. We let the describing to "wait 7 days" because we thought in "a real situation" it would be logical to wait more to let the patient fill the form. If the patient has not filled the form within 7 days then his appointment is canceled and the process should start again. In real life situation our process would then look more like this:

<img src="https://github.com/DigiBP/Team-Hallwyl-Castle/blob/master/src/main/resources/Full BPMN and DMN/timeline.png" width=100%></img>

Again we did not do it for 2 reasons:
- avoid waiting 7 days for each test
- avoid loop (if waiting time is set to 3 minutes) with too many appointments for just one patient

**4. Working with the decision table**

While the decision table itself is fully automated, the final data field required to evaluate the decision table rules, Expert Opinion, must be entered by the physician at the Consult Patient task.  The physician must enter either 'Proceed', 'Further Assess' or 'Do not proceed', and is implemented as a User Task in Heroku.

## 5 Links to Deliverables 

[Link to cloud-based instantiation of our cloud-based deployment](https://digibp-hallwyl.herokuapp.com/app/tasklist/default/#/?searchQuery=%5B%5D&filter=1b7bf421-19c2-11eb-a162-164d6ffbe272&sorting=%5B%7B%22sortBy%22:%22created%22,%22sortOrder%22:%22desc%22%7D%5D&viewbox=%7B%22Definitions_0dlz5e2%22:%7B%22x%22:1599.4780564263322,%22y%22:-0.8009404388714734,%22width%22:1014.1065830721003,%22height%22:775.8620689655172%7D%7D)

[Link to our pitch presentation video](https://www.youtube.com/watch?v=x1POPJZK8nk&feature=youtu.be)