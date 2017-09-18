#### 1. The main UI is divided into what three sections?
* Banner frame, application navigator and content frame

#### What does the banner frame contain?
* Logo and global navigation control

#### What does the application navigator contain?
* Provides links to all application menus and modules

#### What does the content frame contain?
* Displays info like lists, forms, home pages and wizards

#### What's the name of the application navigator search box?
* Type filter text

#### What's a module and application in the example ... Incident > create new?
* Incident is an application and create new is the module

#### What is the edge?
* It's new gray toolbar on the left hand side of the screen

#### What are the 5 ways you can search in ServiceNow?
Lists, global text search, knowledge base, navigation filter, live feed

#### Where is the list search option?
Above lists view; let's you narrow down search

#### Where is the global text search?
* In the banner

#### T or F searches are case sensitive?
* False

#### What's the name of text indexing search engine?
* Zing

#### Where would you change the banner icon and text?
* System properties > my company's

#### Where would you change banner color and other colors?
* System properties > CSS

##### What two ways can something in the edge bar be opened?
* In a window flyout or in the window pane

#### What does a list display?
* It displays information in a table, organized in sortable columns

#### What does a form display?
* Display information from a record

#### Lists can display how many tables?
* One table; however not that it can reference other tables

#### What is a record?
* It is one set of table fields

#### What does the list editor do?
* It allows you to update the record without having to into a form

#### What is a sys_id?
* It is a unique 32 character globally unique id used to identify a record; so, when you send someone an incident link ... The sysid is within the link

#### Where are bread crumbs in SN?
* It's the filter views (i.e., when you run a report); the more you add the longer it gets.

#### What options do you have for saved filters
* You can save to yourself or a group. Admins can save it to everyone

#### Where do saved filters end up?
* Click on the arrow next to the application and right click select filters

#### What does the search term !*search do
* Means does not contain

#### What does !=search do
* Does not equal

#### What happens to the gear icon once you've made changes?
* It means you've customized the columns in your list

#### What does the gear in list view allow you to do.
* It's a slush bucket that allows you to add or remove columns just from your view

#### How does a sys admin set list layout view globally?
* Go to the list and right click; select personalize and list layout

#### T or false: resetting the list layout globally will over ride personal preferences?
* False; not out of the box. You can probably blow away a database record to do that

#### How do you edit a form?
* Go to a form, right click and select personalize form

#### What does the light red form field indicator mean?
* A requires field that has a saved value

#### What does the light green form field indicator mean?
* Means the field has been modified; to retain you have to click save

#### What does the red form field indicator mean?
* Its a required field that requires a value

#### What does the orange form field indicator mean?
* Read only data that is not editable on this form

#### What does a red dashed line indicate in a form field?
* That there is invalid data or a mistyped word

#### What iOS versions are supported for sn?
* iOS 6

#### What version of droid is supported?
* Android 4.0

#### How do you get to the mobile and tablet version of sn?
* Go to your instance and add the following to the end $m.do ... $tablet.do ... e.g., name.service-now.com/$m.do

#### What functionality do you get from the mobile version of sn?
* Application navigator, labels and favorites, list and forms

#### What do plugins do?
* They provide additional optional functionality

#### How do you get to plugins?
* Search the navigator for plugins and activate them

#### What is a user
* It's one record stored in the user [sys_user] table

#### What form can a user see their user record?
* My profile

#### How are users brought into snow? Both account and authentication?
* Manually in snow, ldap or sso

#### What type of connection does snow make to LDAP?
* A read only connection

#### Sn can integrate with any solution that uses one of the following 5 techniques?
* Unencrypted http browser, digest token authentication, SAML 1.1 browser POST file, SAML 2.0 web browser SSO profile stateless Open ID with signature verification

#### What is a group?
* One record stored in the sys_user_group table; and, it's a collection of users who share a common purpose

#### What's one way to create a group?
* In a user record form, create the group. That user will automatically be added

#### Why would you create a group?
* To assign permissions, identify a subset of skills for skills assignment, provide a reference for alerts

#### What is a role?
* It is one record in the sys_user_role table; and, it's a persona that is assigned to a group or person, i.e., grant access and assign security controls

#### What are the SN provided roles?
* System administrator, fulfiller, requester, approvers

#### What does the system administrator role have access to?
* All system features, applications, functions, and data

#### What are the ess requester have access to?
* Users can submit requests and manage their own requests, access public pages, take surveys, and use live feed and chat

#### T or F: a role does not inherit all the permissions of any other roles it includes?
* False

#### What is the personalize_form role do?
* Can manage all form and list changes

#### What's the best practice for assigning roles?
* Assign roles to groups

#### What does the ITIL fulfiller role have access to?
* ITIL activities associated with the itil workflow

#### What is a delegate?
* Another user designated to receive and interact with approvals and tasks assigned

#### T or F: the role delegation comes turned on and ready to go out of the box
* F: it's a plugin you have to make sure is turned on

#### What does the skills plugin allow you to do?
*You can assign competences to groups or individuals

#### What tabs will you find in the bottom of a user record by default
* Role, groups ... If skills and delegate are turned then you'll see those tabs too

#### How do you toggle tabs in a form?
* By clicking on the toggle tabs icon

#### What's considered best practice when it comes to assigning roles?
* Give it to the group

#### What type of db is sn built on?
* MySQL

##### What does a db table contain?
* Records

#### What does a db record contain?
* Fields

#### What is a db field?
* It's a column in the record. It's where you store individual pieces of data

##### How does a table organize data?
* By rows, records and fields

#### How could you modify a field?
* With a form or list editor

#### What are the two most commonly used core tables?
* Task [task] and Configuration item [cmdb_ci]

#### What are the 5 most common extended tables off of task?
* incident, problem, change_request, sc_request, sc_req_item

#### What are the 3 most common extended tables off of cmdb
* sys_user, sys_user_group, kb_knowledge

#### Where can you get a list of existing tables, with column, column attributes and indexes?
* Tables & Columns (sys-db_objects)

#### What is the primary use of the tables & columns module?
* To view the schema map

#### Aside from viewing the schema map ... What else can you do in tables & columns module?
* Create a new table or edit an existing table, create a new application or browse existing applications, delete all records from a table

#### Who has access to schema maps and tables and column module?
* Only administrators

#### How are tables related to each other?
* One to many, many to many, extensions, db views

#### What are three examples of one to many db?
* Reference fields (caller id can be pulled from many in user table); glide list (multiple records from a table like watch list can have multiple users); document field id

#### What is an extended table?
* It's a table that includes all the entries from the parent table and unique values

#### What are the mechanics of making extended tables
* Create a new table and fill out he extend table field. You can only do this when creating the table

#### What related tables does the schema map show?
* Class extension or reference

#### On the schema map, boxes that have green or blue bars are what?
* Have been extended

#### Tables that have red bars in the schema map are what?
* Referenced tables

#### How are referenced fields identified in snow?
* With a reference lookup icon ... Think of the caller field. You can look them up.

#### What's in the data dictionary table?
* It defines every table and field in the system. It contains information about a field's data type, character limit, default value, dependency and other attributes

#### How does the field type collection behave?
* It's the control record of the table and determines whether the table will be audited, default sorting, attributes of table and how it will behave when it is a reference field

#### What does a dictionary override do
* It provides the ability to override several aspects of a field in extended tables

#### What's a good use case of extend tables?
* You want the default value of incident to be different from task. Because the task field state controls default value. On task it's set to one. We'll you would use a dictionary override to change the default value for incident ... Great video in snow wiki

#### What are the default values for the numbering?
* Starts at 1000 and has 7 characters

#### Sn automatically provides numbers for which tables?
* incident, problem, change, request and knowledge

#### Where do you manage record numbering?
* System definition > number maintenance

#### What db field stores the record number?
* Sys_number

#### What tables can't be deleted?
* Base tables, e.g., task, cmdb_ci

#### How would you delete a custom table?
* Go to system definition > table and click on delete all records in table. You'll get a few "are you sure prompts"

#### When you delete a table what else gets deleted?
* Records, choice list items, forms, form sections. Lists. And related lists, reports, gauges and reference fields

#### What is the app creator?
* It allows citizen developers to create apps

##### How do you work on your app
* After creating it ... Select it as your current application and begin developing

#### How do you deactivate an application?
* System applications > applications ... Open the app record and uncheck the active check box

#### What else happens When you make an application inactive?
* All associated menus, modules, and ACLs are set inactive

#### What are the two ways you can access the application creator?
* Either go to system applications > create application; or, click on the create new application icon in the banner next to application

#### When you create a new app ... What automatically gets created?
* Roles, menu and files under related links ... But not a table

#### Where would you add a table for a new application?
* Go to the application. Click on the table tab and click new

#### Where would you add a module for a new application?
Pick the application from the picker in the banner. Click on the gear so that you bring the application up. Click on the modules tab and add new.

#### What are the major steps to building an application?
* Create it, add a table, add fields, add a module to use a form

#### What is an import set?
* It's a took used to import data from various data sources, and it maps that data in servicenow tables

#### T or F: all users can manage and setup import sets
* False: only users with the admin role

#### What happens if the data being imported by an import set is the same as the data in the table?
It skips it

#### What external sources can you import using an import set?
* Jdbc, http, FTP, excel, cab, XML

#### How would you import data from LDAP?
* Through leap server record configuration ... Not an import set

#### What function does the import set table serve?
* It's a staging area for records imported from a fat source

#### What does the transform map do?
* It determines the relationship between fields displaying in an import set table to fields in an existing ServiceNow table

##### What is the auto matching functionality of the transform map?
* It looks at the column names in the import set table and automatically matches to production table columns

#### What parts of SN are designed to be integrated with?
* cmdb, incident, problem, change, user administration, and single sign on

#### What are best practices of importing data into SN?
* Know what you're bringing in and where it should be placed; verify the data before you import; remove obsolete data

#### What are the 4 major steps of importing data into sn?
* Load the data into an import set table; create a transform map to match. What's going where; run transform; cleanup the import set table

#### What does specifying a coalesce mean?
* The field or fields you specify will be used as a unique key

#### Where would you go to start an import set?
* System import sets > load data

#### Where would you to do a transform map
* After you import using load data ... Under next steps you'll see a link to create transform map

#### T or F: transform maps can only be used once
* false ... You can use them over and over to bring data over

#### How does automating in an import set work?
* It takes the names of import set table headings and matches it against the existing column field names

#### What does the mapping assist utility do for an import set?
* It let's you align what fields are going with what

#### What happens if a match is found with the field that's been marked coalesce?
* The existing record will be updated with the new information

#### Where would you go to clean up and remove a used import set table?
* System import sets > import sets tables > cleanup

#### T or F: asset and CIs are often the same entity - but information about them are expressed differently
* True

#### Itil says that asset information is used for?
* Valuing, depreciating, determining, cost allocation strategy

#### What is a ci?
* A tangible device or intangible dedicated software in the CMDB

#### Why is it better to manage machines in the cmdb than assets?
* Because the data gets stored somewhere that can take advantage of other sn tools, e.g., if a card on a switch goes down the. Who's affected?

#### What is a business service map?
* It's a tool that allows you to see a ci and everything that's needed to support it (upstream) and everything it supports (downstream)

#### What is a cmdb according to sn?
* It's a series of tables that contain all the assets and business services controlled by your company as well as their configuration

#### What are the two main cmdb tables?
* cmdb_ci (all basic attributes) and cmdb_rel_ci (CI relationship between CIs)

#### What are the two base tables in SN?
* Task and cmdb_ci

#### What is a schema map?
* It displays the details of the cmdb ... Showing the relationships between ci

#### What does inheritance do for extended tables?
* It allows child tables to share fields from a single source

#### If a table is extended, but itself is not an extended table, it's called a
* Base class

#### How do you populate the CMDB?
* discovery, import sets, integrate with cmdb, web services, help the Helpdesk, manual

#### Where would you go app navigator to add a server to the CMDB?
Configuration > servers > all and click add new

#### Where can you access the knowledge base from?
* Any form that has the know icon: ESS self service; ITIL users can get it through self service and Service Desk; admins and knowledge managers have additional ability with other modules

#### How can you populate the knowledge base?
* Manually, from the service catalog record producer, automatically from events, most importantly, from incidents or other tasks

#### Give an example of an automatically created event driven know article
* Server outage triggers a kb news item

#### What are the notable kb db fields?
* topic, category, valid to, attachment link, workflow, roles, article type

##### What does the article type field do in the KB form?
* Let's you pick between an HTML and wiki editor for writing your article

#### What happens to kb articles that are flagged?
* They end up in the flagged article section; you'll also see any feedback someone left

#### T or F: the knowledge base can only be viewed by someone logged into to sn
* False - a kb can be both public and private. By default it's set to private so only logged users can see it

#### T or F you can limit SN access by IP ranges
* True - you can make your SN instance only available to certain instances

#### What does the kb search icon look like?
* Blue book

#### What does a service catalog do according to SN?
* It's an ordering system for goods and services (i.e., one stop shopping); access to service desk; where you get help and training

#### What are the major components of the SN service catalog?
* Record producers (builds system components associated with the request), items, variables (help the shopper), order guides (to bundle items), and workflows

#### What is a record producer?
* It's an interface used to create service catalog records; an alternative to lists and forms

#### What can the record producer be used for?
* Workflow based things - request emergency change, wizards, etc

#### What does requesters see when they go to the service catalog?
* Workflow based things - request emergency change, wizards, etc

#### What does requesters see when they go to the service catalog?
* Self service items

#### What do Fulfiller ITIL users see when they access the service catalog?
* They can see open records: requests, items & tasks

#### What do admins see when they access service catalog?
* Everything: catalog definitions, policy and variables

#### How do you get to the categories on an incident and other tables?
* Go to system definition > choice list

#### What are the out of box progress stages for a request?
* Waiting for approval > approved > pending > completed

#### What can you do with a service catalog item once it's built?
* Publish it to the service catalog; group in an order guide; show users questions and choices

#### In regards to service catalog ... What are variables?
* They define the questions to ask the end user ordering the catalog item

#### In regards to service catalog ... What are service catalog variable types?
* Common web elements: multiple choice, select box, single line text, reference, checkbox

#### What is a variable set?
* It's a container with variables. You can reuse the sets.

#### Where would you create a variable set?
* Service Catalog > Catalog Variables > Variable Sets

#### What is an order guide?
* It allows user to order everything they need for one particular type if user

#### Where would you add a device catalog item in SN?
* Service Catalog > catalog definition > maintain items and click new

#### Where would you add options (e.g., memory) to a service catalog?
* Go to the items and add choices under the variable tab

#### Where would you go to add an order guide?
* Service catalog > catalog definition > order guides and click new

#### Where would you create the order guide choices/questions (e.g., department)?
* Go to the order guide and go to the variables section. Click new

#### Where would you create the rules for an order guide (e.g., dept = sales)?
* Go to the order guide and click on the rule base tab

### What is a workflow?
* It's a virtual representation of activities consisting of connected steps planned out in a sequential manner

#### What are workflows primarily used for?
* To automate a sequence of activities

#### What db field does the workflow keep progress?
* In the stage field in sc_req_item

#### What two workflow stages for sc_req_item are available out of the box?
* Request Cancelled and Completed

#### Where do you create a workflow?
* In the graphical workflow editor

#### What are the three basic elements of a workflow?
* Approval, notification and task

#### What table does the service catalog workflow sit on
* sc_request

#### T or F: all workflows absolutely must have a beginning and end
* True

#### Where would you go to view an existing workflow?
* Workflow > workflow editor

#### What do you have to do to a workflow to edit it?
* You need to check it out; this prevents errors

#### What is a workflow activity?
* It's the blocks that organize the individual actions the workflow performs as it runs.

##### What are the major workflow activities?
* Approvals, conditions, notifications, tasks, timers, utilities

#### Who does service catalog purchase approvals go to?
* Whoever is listed as your manager in the user table

What table are SLAs kept?









#### What is the stack for ServiceNow
* J2EE Servevr
* Linux
* MySQL / Oracle

#### What is versions of ServiceNow
* Asprin
* Berlin
* Calberry
* Dublin
* Eureka
* Fuji
* Geneva
* Helsenki
* Instanbul
* Jakarta

#### How to check the Statistics for server.
stats.do

#### Data and Process Separation
* Data - Bottom to Top
* Process - Top to Bottom

#### Choice List is 
* Process

#### Assignment Rules
* ServiceNow can automatically assign a task to a user or group based on pre-defined conditions by using Assignment Rules.
* assigned_to
* Assigned_group

