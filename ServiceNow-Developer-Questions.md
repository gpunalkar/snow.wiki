# ServiceNow Developer Questions?

**1. Are searches in lists case sensitive?**
* Searches in lists are not case sensitive 

**2. What does the * character mean in the search: *server?**
* The * character tells ServiceNow to search for the string server anywhere in the specified field. In this case, look for the string server anywhere in the Short description field. There are other wildcards: Searching with wildcards

**3. Are there application files? Should there be?**
* The Innovate application you created in the last Exercise does not yet have application files. No application files are created when using the Create from scratch option to create applications.

**4. Why are there fields in the Columns section?**
* All ServiceNow tables have a default set of fields.

**5. **In this Exercise, you created a table. Why were the additional application files created?****
* The configuration used to create the Innovate table automatically created the additional application files.
* **Role:** the role was created by the Controls section, User role field.
* **Access Controls:** All scoped application tables create Access Controls. Notice that the Controls section, Create access controls option is selected and is not editable.
* **Application Menu:** The application menu was created by the Add module to menu and the New menu name options.
* **Module:** Created by the Create module option.
* **Mobile Module:** Created by the Create mobile module option.

**6. Why did you use an existing record when testing the Advanced view instead of creating a new record? If you aren't sure, scroll to the Answers section at the bottom of this page.**
* Change the view back to the Default view.
* Workaround for table dialog: If there are no tables in the tables dialog, follow these steps to proceed:
* Click the Create button in the tables dialog.
* In Form Designer, open the Select a table choice list and select the Innovate table. 

**7.  Can you tell the difference on the form between Sections with titles and sections without titles?**
* Sections with titles display the section name on a form. The Innovate form only has one section with a title. If there were two or more sections with titles, the default behavior would be for each titled section to have its own tab. Sections without titles do not appear in separate tabs.

**8. Why did you use an existing record when testing the Advanced view instead of creating a new record?**
* The view cannot be changed for unsaved records. To test a view with a new record, you must first populate all mandatory record fields and save the record. It is faster to test views using an existing record.
