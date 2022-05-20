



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
You can get a maximum of 9 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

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

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://dbdesigner.net">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

:pencil2: *The table can have the following structure*

Users table

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|integer|Can not be null||Unique|Priamry key| 
|username|string|Can not be null||Unique|| 
|password|string|Can not be null||Unique|| 

Recipes table

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|integer|Can not be null||Unique|Priamry key| 
|title|string|Can not be null|||| 
|content|string|Can not be null|||| 
|user_id|integer|Can not be null|||Foreign Key|

Comments table
 
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|integer|Can not be null||Unique|Priamry key| 
|comment_body|string|Can not be null|||| 
|user_id|integer|Can not be null|||Foreign Key|
|recipe_id|integer|Can not be null|||Foreign Key| 

Categories table

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|integer|Can not be null||Unique|Priamry key| 
|name|string|Can not be null||Unique|| 

 Category_Recipe table

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|Cat_id|integer|Can not be null|||Primary key, Foreign key| 
|Recipe_id|integer|Can not be null|||Primary key, Foreign key| 

Favorites table

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|user_id|integer|Can not be null|||Primary key, Foreign key| 
|recipe_id|integer|Can not be null|||Primary key, Foreign key| 

![](https://github.com/NiloofarMeftahi/Recipe-Keeper/blob/668d534eef6cff4bca32b46e15e6ce14e279f2a9/MicrosoftTeams-image.png)


:pencil2: *Do not forget to include a diagram presenting the relations*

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
<li>A <var>.sql dump</var> of a database or the <var>.db file</var> (if you are using SQlite). You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>
<li>If you are using python, the requirements.txt file.</li> 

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

README.md file: https://github.com/NiloofarMeftahi/Recipe-Keeper/blob/0790bba6b46c052ae8b66e188c95556983b58029/Deadline2/README.md

[requirements.txt](https://github.com/NiloofarMeftahi/Recipe-Keeper/blob/c8f89b2ea504a5e5cb81f588df138695f2c6d648/Deadline2/requirements.txt)


[requirements.txt](https://github.com/NiloofarMeftahi/Recipe-Keeper/blob/dd7133e7ab10799c58a3b926687f3e9bf4574e5b/Deadline2/requirements-dep.txt)
 (requirements.txt with the dependencies)

Link to the database:

https://github.com/NiloofarMeftahi/Recipe-Keeper/blob/01c3231c4a4afe2a5d15e3ae7cf7b6aa2bdd3e91/Deadline2/RecipeKeeper.db

Link to the code:

https://github.com/NiloofarMeftahi/Recipe-Keeper/blob/83cedfba7b1ed6ca7225234d97989d3476a02293/Deadline2/projcet.py


:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Implementing the database and the test data, updating the wiki page|Niloofar Meftahi|5.5 h| 
|Implementing the database and the test data, Creating the diagram|Maha Eldamnhory|4.5 h| 
|Implementing the database and the test data|Marwa Zabara|4h| 


We have been collaborating online to implement the database.