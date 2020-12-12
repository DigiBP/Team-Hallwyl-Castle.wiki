Welcome to the Team-Hallwyl-Castle wiki!

Menu:
* [1. Introduction to Use Case - Improved Anaesthetic Patient Management](#1.-introduction)
* [2. AS-IS Process](#2.-as-is-process)
* 3. TO-BE Process 
* 4. Running the Process
* 5. Links to Deliverables 

## 1. Introduction to Use Case - Improved Anaesthetic Patient Management

When a patient is programmed for surgery, he is scheduled to see the anaesthetist prior to the intervention. A great deal of information must be gathered during the preanesthetic consultation (current treatments, health conditions, previous surgeries). This information is often missing or unavailable until the moment of the consultation. During the consultation, many important decisions regarding pre-, peri- and post-operative care are taken. Communication with the General Practitioner or with other specialists is often necessary to organise preoperative exams or to manage the patient’s treatment before admission. The anaesthesia protocol is decided according to the type of surgery, the length of stay (inpatient or outpatient settings) and must of course be tailored to fit the patient’s condition. Particular exams and postoperative care are also adapted and organised during this consultation. 

A digital consultation tool should be designed to ensure all the information is available at the time of consultation and to help the anaesthetist compute the anaesthetic risk and decide which management is best adapted to each particular patient. If the risk is considered too high, the surgery should be either postponed pending further investigations or even cancelled should the risk be deemed too high. 

On the day of the surgery, the patient is often taken care of by another anaesthetic team and it is therefore of the utmost importance that this team is thoroughly informed of the decisions taken during the preanesthetic consultation. It ensures that the patient receives the right treatment, that the last exams have been seen and analysed and that each step of the anaesthesia corresponds to what was previously discussed with him. 


## 2. AS-IS Process 

 

 

3.0 TO-BE Process  

The main goal of a new model is to minimize the usage of human resources and to perform the surgery as soon as possible. 

A digital consultation tool should be designed to help the anaesthetist compute the anaesthetic risk and to decide which management is best adapted to each particular patient. If the risk is considered too high, the surgery should be either postponed pending further investigations or even cancelled should the risk be deemed too high. 

 

The following development steps were considered important improvements to ensure complete and timely provision of patient data, and to ensure better personalized patient management in anaesthetic care; 

Digitalisation of documentation 

Flow of information between different systems/institutions 

Risk assessment  

Decision support tool 

 

Implemented improvements: 

1)    The process of scheduling appointment 

      in the process «as-is» scheduling anaesthesia consultation is a human task; in the model «to-be» the same task will be done automatically with a help of external software 

      patient receives a link with a form, where he provides all the information needed to perform an appointment 

  

2)    Document are checked in advance 

      In the process “as-is” documents are checked during the doctor’s appointment, in the model “to-be” they are checked in advance, making the length of doctor appointment shorter as well as the whole process faster, using automatic external services instead of human resources 

      In the process “as-is” an information about the patient information being gathered in the data store, in the model “to-be” the data is then sent to external service integromat 

      if a patient did not fill out the form, he gets an automatic a reminder 

      if a patient did not fill out the form in 7 days – with a help of timer, consultation is automatically cancelled 

  

3)    Machine learning does the risk assessment based on received data 

In the process “as-is” the risk assessment is done by a human, in the model “to-be” it is done with a help of machine learning, which was trained with data set and decision table 

The “ASA score” prediction is done with a help of machine learning  

The path of surgery is done with a help of decision table based on “ASA score” 

 
