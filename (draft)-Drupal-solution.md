Drupal v7 webforms plugin (webforms plugin for v8 doesn't work)

https://www.drupal.org/project/webform
https://www.drupal.org/node/1526208

###ΥΠΟΣΤΗΡΙΖΕΙ:
* How to assign “Edit” permission per Webform? [closed]
 (http://drupal.stackexchange.com/questions/108565/how-to-assign-edit-permission-per-webform#108570)
It actually can be done by "Enable per content node access control settings", which is under "Structure > Content types > Edit Webform > Access Control".
* 


####ΝΑ ΔΙΕΡΕΥΝΗΘΕΙ : 
* Loop questions (πχ. πόσα παιδιά και τα ονόματα τους) (Μάλλον στο 7 δεν υποστ. στο 8 υποστηρίζεται)-υπάρχει το buggy plugin https://ftp.drupal.org/files/projects/wfm-7.x-1.x-dev.tar.gz
* Multiple Participants μέ copy/paste λίστας ή με εισαγωγή από csv/xls.LDAP..
* CAS authentication ja-sig (έχει ήδη CAS video)
* Δυνατότητες εξαγωγής αποτελεσμάτων
* Τρόπος αποθήκευσης στην βάση (αν εαρκεί για μεγάλο όγκο)
* Να τρέξει το σενάριο ΑIΤΗΜΑ-CREATE EMPTY AND ASSIGN TO SPECIFIC USER - PUBLISH

####NOTES:
*Loop answers :Webform Multiple (WFM) 	Allows Webform components to have more than one value. Similar to Webform Add More, with a different approach. The user completing the form can add instances of the component with an 'Add another item' button. Works with or without JavaScript.