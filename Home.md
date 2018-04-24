# Overview 

The redcap_report_generator is a tool that facilitates automation of report generation in word document format 'docx'.

# Installation 

 `$ pip install redcap_report_generator`

Prerequisites are PyCap, argparse and docx modules. Pip automatically checks and installs these packages.

To upgrade to newer versions,

 `$ pip install --upgrade redcap_report_generator`

# Template Document 
redcap_report_generator requires a template document to be provided under argument -f. The template document has to contain the fields from REDCap that needs to be replaced in the report.

# Help
 
`$ redcap_report_generate -k {REDCap API KEY} -r {FIELDS} -f {PATH TO TEMPLATE DOCUMENT} -p {PARTICIPANT_ID} -d {DESTINATION FOR WORD FILE TO BE SAVED} -u {FIELD NAME FOR FILE UPLOAD}`

 usage: redcap_report_generate [-h] [-k REDCAP_KEY] [-r REPLACEMENT] [-f FILE] [-p PARTICIPANT_ID] [-d DESTINATION] [-u UPLOAD]
 REDCap Report Generator
 optional arguments:
  -h, --help            show this help message and exit
  -k REDCAP_KEY, --key REDCAP_KEY
                        Redcap API Token
  -r REPLACEMENT, --replace REPLACEMENT
                        words to be replaced
  -f FILE, --file FILE  Path to template document
  -p PARTICIPANT_ID, --participant PARTICIPANT_ID
                        Participant Id
  -d DESTINATION, --dest DESTINATION
                        Destination for output files
  -u UPLOAD, --uploadTo UPLOAD
                        Redcap field where generated document is to be
                        uploaded to

To get help on terminal, type 
 `$ redcap_report_generate --help`

# Example 

The template document created by the user should contain the variable name in place of the field that needs to be fetched from REDCap form.

Example template document:

>  Name: 	dl_first_name dl_last_name |
>  Date of Birth:  dl_dob |
>  Age: dl_age |
>  Date of Evaluation: dl_date |
>  This report shows his/her basic demography.

> $ redcap_report_generate -k {REDCap API KEY} -r dl_first_name,dl_last_name,dl_dob,dl_date,dl_age -f {PATH TO TEMPLATE DOCUMENT} -p {PARTICIPANT_ID} -d {DESTINATION FOR WORD FILE TO BE SAVED} -u {FIELD NAME FOR FILE UPLOAD}

After running the above command, the document saved would contain the values corresponding to the records of the PARTICIPANT ID provided. Also, if a REDCap 'file' field is provided, the file shall be uploaded. Note that multiple comma separated PARTICIPANT IDs may be provided.

Example output after running redcap_report_generator:

 > Name: 	John Doe |
>  Date of Birth:  12/31/2000 |
>  Age: 17.3 |
>  Date of Evaluation: 2018/04/09 |
>  This report shows his basic demography.

The filename of the document would be the Participant ID provided(participant_id.docx).

Also, note that redcap_report_generator can replace 'his/her' in your document with the appropriate replacement if gender of the participant is obtained in the REDCap form.