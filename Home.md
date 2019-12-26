# Description
Piratenmandate is a web-based tool for managing and displaying elected officials and files from the german pirate-party. 

The tool displays elected officials in a list and on a map. Files are collected in dossiers. 

This is one of my first projects with PHP Frameworks and Authentication, so there are many (hardcoed) things that can be done better, but hey, it works!

# Functions overview
* Mandates
  * Searchable List
  * Map
  * Statistics
  * Single View
  * External Link for more information
  * Automatically hidden if mandate ended
  * Default: Mandates needs to get acknowledged
* Archive
  * Searchable List
  * Single view
  * Add as many files as you want to a dossier
  * Add files to foreign dossiers
* Management
  * Acknowledge users (Mandates are displayed directly)
  * Add Superusers that can delete and edit stuff
  * Management Page for Mandates, Dossiers and Files with mass deleting
  * Delete Users or their entries

# Pages
## Public available
### Home (/mandates/map)
This page shows a map with alle the mandates on it. Mandates with the same postal code and the same institution (local once are summed) are displayed together. Undearneath some simple stats are displayed. 

Outdated mandates are not displayed!

### Mandates list (/mandates/list)
A list with all actual mandates. They can be sorted via the search bar. It uses HTTP-GET method, so you can copy and paste the url to share search results.

Outdated mandates are not displayed!

Logged in users have the abilitiy to list their inserted mandates. Here also outdate ones are shown. Edit/Delete buttons might be shown. 

### Mandates Statistics (/mandates/stats)
Some more advanced statistics about the mandates. Most of them work with `like` statements, sometimes resulting in double countings.

### Archive (/archive/list)
Here all dossiers are listed. The searchbar can be used to search for dossiers, it uses HTTP-GET method, so you can copy and paste the url for sharing search results. 

Logged in users have the abilitiy to list their inserted dossiers Edit/Delete buttons might be shown. 

# Models
1 elected official contains 1 state, 1 user and 1 city.

1 dossiers contains 1 user, 1 state, 1 topic and multiple files. 

1 file contains 1 user and 1 dossier. 
## Elected official
Keep in mind, we call them mandates now!

A mandate contains the following information: 
* Full name
* Institution (Gemeinderat, Kreisrat, Bürgermeister, Sonstiges kommunales Mandat, Sonstiges Mandat, Landesparlament, Bundestag, Europaparlament)
* Institution display name 
* Election list
* Election result
* Parliamentary group
* Mandate start
* Mandate end
* postal code (refers to a city)
* state id (refers to a state)
* inserted by (refers to a user)
* insert datetime
* status (0-3, pending, normal, removed, deletion requested)

## Dossier
A dossier contains:
* Title
* Description
* Date
* Files
* Topic id (refers to a topic)
* Keywords
* inserted by (refers to a user)
* state id (refers to a state)

## File 
* File name (encrypted and unique)
* File display name
* File typ
* File size
* Inserted by (refers to a user)

## User
* Username
* First name
* Last name
* Password (hashed)
* Last Login
* Mail
* Active
* some additional stuff for mail acitivition and brute force detection

## State
* slug
* display name

## Topic
* slug
* display name

## City
* name
* postal code
* longitude
* lattitude

## Special database modifications
I am using a MySQL database, therefore you need to change the group by mode: 
`SET GLOBAL sql_mode=(SELECT REPLACE(@@sql_mode,'ONLY_FULL_GROUP_BY',''));`

# Permission management
## Permissions
**Create new mandate**
User can create a new elected official/mandate. They are not displayed automatically, they need to be acknowledged by another user.

**Edit mandates**
User can edit his own mandates and remove them from beeing displayed. 

**Acknowledge Mandates**
User can acknowledge mandates, so that they are visible. 

**Manage Mandates**
Edit and permanently remove all mandates.

**Manage Users**
User can acknowledge Users.

**Create Dossier**
User can create dossiers and add files to dossiers. Own dossiers and files can be deleted permanently

**Manage dossiers**
User can delete files and dossiers from all users. 

**Administration**
User can edit all users and manage all roles. 

## Roles
**Member**
- [x] Create new mandate
- [x] Edit mandates
- [ ] Acknowledge mandates
- [ ] Manage mandates
- [ ] Manage users
- [x] Create dossiers
- [ ] Manage dossiers
- [ ] Administration

**Acknowledged User**
- [x] Create new mandate
- [x] Edit mandates
- [x] Acknowledge mandates
- [ ] Manage mandates
- [ ] Manage users
- [x] Create dossiers
- [ ] Manage dossiers
- [ ] Administration

**Superuser**
- [x] Create new mandate
- [x] Edit mandates
- [x] Acknowledge mandates
- [x] Manage mandates
- [x] Manage users
- [x] Create dossiers
- [x] Manage dossiers
- [ ] Administration

**Admin**
- [x] Create new mandate
- [x] Edit mandates
- [x] Acknowledge mandates
- [x] Manage mandates
- [x] Manage users
- [x] Create dossiers
- [x] Manage dossiers
- [x] Administration

# Known issues
## Mandates overlap on map
**Description:**
Mandates can overlap and hide each other. Mostly zooming in solves this problem. The only case where a marker is permanently hidden is for mandates from different institutions with the same postal code. They can be hidden in the layers menu. 

**Solution**
* Hide them in the layers menu
* User mandates list
* Long term solution is to change the function for sorting

## Statistics double counting
**Describtion**
Sometimes mandates are counted several times for the statistics at /mandates/stats. 

**Solution**
* Change the SQL Statements, they are using `like` statements