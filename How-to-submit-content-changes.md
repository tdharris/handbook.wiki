### 1) Make changes on the staging 'live-xeditable' branch
* git checkout live-xeditable
* git pull
* make necessary content changes:
  * Either edit `data/handbook.json` as needed
  * OR launch app `node app.js` and then live-edit in browser (`:3000`) 
* git add data/handbook.json <br>_Note: If changes are made using live-xeditable in-browser, then be sure to JSON pretiffier `data/handbook.json` prior to commit._
* git commit -m <message>
* git pull
* git push

### 2) Pull changes into master
* git checkout master
* git merge live-xeditable
* git push

### 3) File bug with IS&T Web Services 
Classification: Marketing Services
<br>Product:        Microfocus.com Development
<br>Component:      Support
<br>Version:        Global
<br><br>i.e. https://bugzilla.novell.com/show_bug.cgi?id=998229

#### Comment example:
There has been a change in the handbook data.

The change has been reflected in the master branch:
https://github.com/tdharris/handbook/commit/c6e1fee649e8d00c7b8372dd1928fdcacf5b11de

```
commit c6e1fee649e8d00c7b8372dd1928fdcacf5b11de
Author: Tyler Harris <tylerdavidharris@gmail.com>
Date:   Fri Sep 9 12:46:29 2016 -0600

    3 phone number changes: All numbers were on the Attachmate support handbook in the “Open a Support Incident” subsection. Number changes were for New Zealand, Japan, and Hong Kong.
```

### 4) Email
Send a courtesy email to Jon Henage and CC Ken Davis