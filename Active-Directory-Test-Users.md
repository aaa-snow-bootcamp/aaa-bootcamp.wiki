# Active Directory Test Users - Lab Guide

We Requirements for Active Directory test user data. To be used for generating a data-set of Active Directory users with a script.

## Overview

## Data Set Requirements

100 Users and nested groups.

User attributes:

- First Name
- Last Name
- E-Mail
- Account Name
- Department
- Enabled
- Account Password
- Office Phone
- Country 
- City 
- Zip
- State
- Street

## Generating user data

We first use https://mockaroo.com/ to generate user data in Excel/CSV format. Here, make sure to enter the LDAP attribute names in the Field Name column.

> [Reference of LDAP attribute names](https://www.manageengine.com/products/ad-manager/help/csv-import-management/active-directory-ldap-attributes.html)

![](https://i.imgur.com/8APDxNx.png)

## Importing user data into Active Directory

We will create a Microsoft PoweShell import script to load the user data from the generated file into Active Directory. 

 

## Resources 

- https://auth0.com/docs/connector/test-dc
- https://helgeklein.com/blog/2015/02/creating-realistic-test-user-accounts-active-directory/
- https://www.petri.com/populate-active-directory-with-test-user-accounts
- https://github.com/cunninghamp/New-LabUsers.ps1