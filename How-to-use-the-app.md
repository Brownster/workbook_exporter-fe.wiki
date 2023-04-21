User Guide for Workbook Exporter App
Overview

The Workbook Exporter App allows users to upload a CSV file, select desired exporters, and process the data. The app will filter the data and generate a YAML output file according to the selected exporter(s) the file is suitable to use with puppet - prometheus pipeline.

etting Started:

    This script builds successfully with render for this repo to your own.
    
    goto render.com sign up for free account and connect your git hub account

    choose new web app on render choose name and location at the bottom in place of app:app put workbook_exporter-fe:app

    run the build and after a few minutes..

    Open a web browser and navigate to the Workbook Exporter App URL (e.g., https://your_app_name.onrender.com/).

    You will see the home page, where you can upload your CSV file and select the desired exporter(s).

Uploading a CSV File

    On the home page, click the "Choose File" button to open a file picker dialog.

    Browse to the location of your CSV file and select it.

    Click the "Upload" button to upload the file to the Workbook Exporter App.

Selecting Exporter(s)

    After uploading your CSV file, you will see a list of available exporters.

    Choose one or more exporters by clicking the checkboxes next to their names.

    Click the "Submit" button to submit your selections.

Processing Data

    The app will now filter and process your data according to the selected exporter(s).

    Once the processing is complete,  the yaml file download will be presented to save the file to your local machine.
  
    When finished click finish and clean to go back to start and clear out tmp directory.

Troubleshooting

If you encounter any issues or errors while using the Workbook Exporter App, please refer to the following troubleshooting tips:

    Ensure that your input CSV file is properly formatted and contains the required columns, such as 'Exporter_name_app'.

    If you receive an error message related to missing data or an incorrect data format, double-check your input file and try again.

    If the app is not functioning as expected or you receive an unexpected error, contact the app's support team for assistance.