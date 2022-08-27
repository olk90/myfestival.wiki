# Backups

Regular backups are always in the best interest. The installation's owner can
create backups manually. A backup here is generally a dump of the database
written to a JSON file.

As owner navigate to the Administration panel by clicking *Administration* in
the upper bar of the main view. The panel consists of three actions. The second
and the third are covered in this article. Registration codes are part of 
[User and Account Management](https://github.com/olk90/myfestival/wiki/User-and-Account-Management).

[[/images/administration/admin_page.png]]

## Create a backup

Clicking this action will open a new tab with the current content of the
database as a JSON string. Depending on the browser you are using, the layout of
the tab might be different. In any case, you have to save the shown content
manually to a JSON file.

## Import backup

[[/images/administration/import_backup.png]]

To import a backup, the file must be uploaded in the import form. Selecting a
backup file is either by possible by browsing the local file system or simply by
drag and drop it over the *Browse* button. Importing the backup must be
confirmed by entering the owner's account password.

### IMPORTANT NOTICES

- Importing a backup will overwrite the existing database contents.
- **The password hash of the owner will not be changed by the import.** So, if
  the owner account had another password at the time the backup was created, the
  corresponding hash in the database will not be overwritten.