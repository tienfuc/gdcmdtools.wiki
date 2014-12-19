gdcmdtools supports GAS project import/export. 
You can use the feature to deploy your GAS project, and put your GAS project in source control(ex: github)

> Your GAS project should be standalone script, not container-bound scripts
(scripts Bound to Google Sheets, Docs, or Forms)

* Create your the standalone GAS project on Google Drive. If you don't see "script", try to search "script" in "connect more apps" and connect "Google Apps Script".

![1](https://docs.google.com/uc?authuser=1&id=0B2ZOsqPyz09ZV21Sb3dZa1dKOTg&export=download)

* Copy the file id of the new GAS project from the URL. The id is between "script.google.com/d/" and "/edit?".
ex: https://script.google.com/d/THIS_IS_THE_PROJECT_FILE_ID/edit?folder=xxxxxxx&usp=drive_web&splash=yes 

* Download the GAS project with gdget.py
> $ gdget.py FILE_ID -f json # down files associated with GAS project with id FIELD_ID, you will get PROJECT_NAME.json and the source files.

* Store the files to version control, like: github.

* Update your GAS project with gdput.py
> $ gdput.py -t gas PROJECT_NAME.json # update GAS project with project file 'PROJECT_NAME.json'

## Reference 
* https://developers.google.com/apps-script/import-export