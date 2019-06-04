# Application UI

The UI was uploaded to the ui-signatures repository of schlesingerlab-dev. It allows the user to browse their computer for a file (csv or xls) or drag and drop the file. It also asks the user to select (via radio button) if they want the contests of the file to be divided by family, superfamily, domain, or fold.

Limitations and Edge Cases:
* only accepts files with xls or csv at the end
* if there is no click on the submit button, nothing happens
* if there was no file uploaded, prompts for a file
* if there was no radio button selected, prompts for a selection of radio button
* can only select one radio button at a time

To run use:

`python3 skeleton_app.py` 
