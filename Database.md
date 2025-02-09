# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>
Our database has 5 distinct models. User model holds in the user's credentials: username and password. Username works as a Primary Key at this instant and must be unique. Password is simply user's password string. Both values must be less than 32 marks.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:-------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|username|String|Primary key, Not Null, Unique|User's username|Primary key|-|
|Password|String|Not Null|User's password|-|-|

Category: represents a classification for activities.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:-------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|name|String|Unique, Not Null|Category identifier|Primary key|-|
|description|String|Nullable|Category explanation|-|-| 

Activity: represents activity that can be logged under a specific category

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:-------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|name|String|Primary key, Not Null|Activity name|Primary key|-|
|category_name|String|Not Null, Foreign key|Category of the activity|References Category.name|Foreign key (Category)| 
|description|String|Nullable|Details of the activity|-|-| 

Log model is the single entry that hold in the information the user has added. Simply put log is one activity done certain amount for certain user. Log model has six columns: Rid, User, Activity, StartTime, EndTime and Comments. Rid is the auto incremented primary key that is obviously int. Rid acts as a identification for our Logs. User is the username of the user that has logged the entry. User acts as foreign key and it is nullable for the case that user is deleted but we do not want to delete the logs. Activity is the name of the activity done. This also acts as a foreign key and is nullable for the same reason as User. Start and EndTime are pretty self explaining. These both are not nullable and are in datetime format. Lastly the Comments is nullable field that holds the freely added comments from the action done.

Log

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:-------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Rid|int|Primary key, Not Null, auto increment|Row identificator for Log table|Primary key|-|
|User|String|nullable, Foreign key|User's username who logged the entry|References User.username|Foreign key (User)| 
|Activity|String|nullable, Foreign key|Logged entry's activity|References Activity.name|Foreign key (Activity)| 
|StartTime|datetime|Not Null|Logged entry's start time|-|-| 
|EndTime|datetime|Not Null|Logged entry's end time|-|-| 
|Comments|string|nullable|Freely added comments for the action|-|-| 

TimeReport: summary of logs within a specific time period

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:-------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|rid|Integer|Primary key, Auto-increment|Unique identifier for the time report|Unique|-|
|user_id|String|Not Null, Foreign key|The user who's log is summarized|References User.username|Foreign key (User)| 
|start_time|DateTime|Not Null|Start time of the report period|-|-|
|end_time|DateTime|Not Null|End time of the report period|-|-|



<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

:pencil2: *The table can have the following structure*

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
||||||| 
||||||| 
||||||| 

:pencil2: *Do not forget to include a diagram presenting the relations*
![kuva](https://github.com/user-attachments/assets/70491997-85d6-4a6a-94d6-e55141633dad)

---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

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