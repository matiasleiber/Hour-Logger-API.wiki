# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview


---

Everything needs to be tracked these days and hour logger API offers functionality that helps you track how you have used your precious time. With hour logger API you can log and track your how you spend your days. For example after a day you just log what activities you have done and which times. The activities are categorized in different sections depending on the action for example: exercise, work, cleaning and etc. API's main responsibilities are logging those activities in to the database and getting the grouped information for the user that show how the hours have been spent. This kind of API could be part of larger social media platform for example where you can share or compare your hours spent with your friends or even strangers. The activities you log could also be used as data that specifies what posts or adds the user could be interested in.

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

:pencil2: *Write your text here and draw the diagram*

---

## API uses


---

![kuva](https://github.com/user-attachments/assets/ee4c0cf1-72d8-401c-9f57-c5248b31cec3)

API allows user to log hours to certain activities. Activities are grouped to categories. There can be 0 or more activities in the category. Category is the upper-level concept for the activities that roughly divides the activities to different types. Activity is then linked to every single log, that is the single entry added by the user. Log holds in start and end time of the log with the user information. There can also be optional comments added to single log. User can also access the time reports that construct the visuals shown to the user. Time report holds information about the logs in certain time period. For example you take certain month and the time report groups all the logs from that time period for certain user.




## Related work


---



There are multiple similar APIs because basically the API that so many workplaces use to track their workers' hours. One with pretty similar functionalities is My Hours API v1.1 https://documenter.getpostman.com/view/8879268/TVmV4YYU. The API allows you to create projects and under projects you can create multiple tasks. For these tasks you can then add hours for each day. There are a lot of functionalities in the API so we do not explain everything in detail, but the idea is that employee logs their daily/weekly/monthly hours to the API and the data is used then to billing customers, paying the employee's paycheck and evaluating the projects (if they bring in money or if they are expensive to the company).     From the documentation we can see that the API uses pure REST architecture using the HTTP methods GET, POST, PUT and DELETE. Also it uses JSON format in transferring data. We can also see that the structure of the API that every single operation works on its own and they are not dependening on each other. This points out that the structure is indeed stateless, which is pointing to pure REST architecture.

---

## Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 
|||| 