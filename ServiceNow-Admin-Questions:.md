#### The main UI is divided into what three sections?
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
It's one record stored in the user [sys_user] table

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

