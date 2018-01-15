**File upload**
   - Function to upload files with email addresses and additional info,  like names, addresses, phone numbers, etc.
File formats should be csv or txt. If it’s possible to upload zip archive with csv or txt files it will be even better.


**Categories**

- Ability to create / edit / copy / delete categories for better management of the email lists.


**Segmentation**

- Option to create segments (new lists) from existing lists that meet given criteria. 
For example: we have a email list called “List 1” and we want to separate the gmail.com email addresses, and create a new list that includes ONLY gmail.com addresses from “List 1”. 
Here are some screen shots from MailWizz segmentation:
************
https://drive.google.com/file/d/1FgAa3Y00gRDvsPyAOu8LNz-KxeLFqpfc/view?usp=drivesdk
https://drive.google.com/file/d/12WpAloCNQRxDEZekoVadbBpYkwQiKlTJ/view?usp=drivesdk
https://drive.google.com/file/d/1NrkYhV4lsG2j2o7LzuzdjkxWjvrqUhun/view?usp=drivesdk
https://drive.google.com/file/d/1NrkYhV4lsG2j2o7LzuzdjkxWjvrqUhun/view?usp=drivesdk



**Suppression list**

- List that will be used as a filter against new data import. 
When new file with email addresses is uploaded, the content will be scrubbed against the suppression list and if any email address from the new file is in the suppression list it will be ignored and it is not going to imported in the new list.

Option to scrub on-demand, manually, email lists that are already in the system against the suppression list.
When new record is added to the suppression list, (manually or in bulk from file upload) all existing email lists should be checked if that record is present and if yes, it should be deleted from that / those email lists.
From the above requirements, it’s obvious that there needs to be option to upload records in bulk from a txt or csv file in the suppression list and option to add individual records manually.
https://drive.google.com/file/d/10m1VyOLNOtlwFYuZeDDfI0pILRQF1i9D/view?usp=drivesdk



**Download / export**

- Option to export entire lists or segments with all the available data for the records in csv, txt file format (if it’s possible to be archived in .zip, even better)



**Email format validation**

- Prior import of the email addresses make sure they are in valid email format (there are no special characters, spaces, more than one "@" etc.)
Maybe these two links can help:

[Link 1](http://www.codeigniter.com/user_guide/helpers/email_helper.html?highlight=valid_email#valid_email), [Link 2](https://www.formget.com/regular-expression-for-email/)
