> UNDER CONSTRUCTION!

This article consists of three parts. First there is an explanation of the *User
Access Levels*, that are necessary to access certain parts of this application.
The second part is about all features related to your own user account. In the
third part all management feautres related to other users' accounts.

## User Access Levels

The app differentiates between three access levels:

1. **User:** The lowest access level. Can post messages to the main page and add
   items to both wishlist and utility list.
2. **Admin:** The admin has the right to create festivals 
3. **Owner:** There is only one user per instance. The account is created
   automatically during the installation process. The owner is resposible for
   managing other user's rights and creating backups. In addition to that the
   owner has all rights, an admin has.

The promotion or demotion of a user does require the access level *Owner*.

## Manage your Account

There are several accound settings to be edited on your profile page:

[[/images/account/profile.png]]

You have the option to navicate to the settings page or to deactivate your
account (by clicking *Suspend User*). After suspending your account you will no
longer be able to login until an admin or the owner has reactivated your
account. On the edit page you have following options:

[[/images/account/edit_profile.png]]

The upper part of this page consists of information about your account. You can
change your username any time and add some additional information (this is not
mandatory, though). For the proper calculation of beverage demands you must enter
your estimated consumption amounts for one day (beer, mixed beer and water).

The field parter will link your account to another one. This will make sure that
splitting invoices one of theses accounts has payed will prefer the other
account as payer.

The link to the *Security Settings* will direct you to a page where you change
your password and enable/disable 2 factor authentication.

## General User Management

The features listed in this section are restricted to Admins and Owner only. 

### Forgotten Password

The first and most important: If users have forgotten their password, an admin
or the owner must reset the password on the corresponding user's profile page
(*Reset password*):

[[/images/account/owner_profile.png]]

This will generate a 10-digit one time password. The user can enter this
password to login in order to set a new password.

### Suspending and Reactivating Accounts

Regular users can suspend their own account only, but all users with ADMIN level
or higher might also other users. A suspended account cannot be accessed by its
owner but it still remains visisble to other users and internal dependencies
will not be changed by suspending a user. A suspended user can be reactivated by
an admin or the owner. 

If a user shall be deleted permantly, the account has to be suspended first. **A
deletion of a user will also delete all their dependencies and cannot be
undone!**
