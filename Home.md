Welcome to the workbook_exporter-fe wiki!

In the Workbook Exporter Flask web application, there are several main functions responsible for handling different aspects of the application. Here is an overview of these functions:

    upload_file(): This function handles the file upload process. It is responsible for accepting both the CSV and the optional YAML configuration files. It validates the files, saves them to a temporary directory, and redirects the user to the process_file function.

    allowed_file(filename): This helper function checks if the uploaded file has an allowed extension. It is used in the upload_file function to ensure that only valid file formats are processed.

    process_file(): This function is responsible for presenting the available exporters to the user, processing the selected exporters, and generating the output file. It takes the uploaded files, reads the selected exporters from the submitted form, and runs the selected exporters on the uploaded files.

    run_scripts(scripts, file_path, output_file, output_dir): This helper function is responsible for running the selected exporter scripts on the uploaded files. It takes the list of selected exporter names, the uploaded file paths, and the output file and directory paths. It then calls the appropriate exporter functions and combines their output into a single file.

    get_logs(): This function serves as an endpoint for the client-side JavaScript to retrieve the latest log messages. It reads the log file, returns its content as a response, and allows the client-side JavaScript to update the terminal window with the latest log messages.

    finish_and_clean(): This function is responsible for cleaning up temporary files and returning the user to the initial file upload screen. It deletes all files in the temporary directory and redirects the user back to the main file upload screen.

    log(message): This helper function is used for logging messages to a file. It takes a message as input and appends it to the log file with a timestamp. This log file is used by the get_logs function to display log messages in the terminal window.



Here is an overview of the exporter_ functions in the Workbook Exporter Flask web application:

    exporter_linux(file_path, output_file, output_dir): This function is responsible for processing the input CSV file and generating the configuration files for the Linux exporter. It takes the file_path of the uploaded CSV file, the output_file path, and the output_dir path. It reads the CSV file, extracts the relevant data, generates the configuration files, and saves them to the specified output directory.

    exporter_blackbox(file_path, output_file, output_dir): Similar to the exporter_linux function, this function processes the input CSV file and generates the configuration files for the Blackbox exporter. It follows the same pattern of taking the file_path, output_file, and output_dir as input and generating the corresponding configuration files.

    exporter_breeze(file_path, output_file, output_dir): This function is responsible for processing the input CSV file and generating the configuration files for the Breeze exporter. It takes the file_path, output_file, and output_dir as input and generates the required configuration files.

    exporter_sm(file_path, output_file, output_dir): This function processes the input CSV file and generates the configuration files for the SM exporter. It takes the file_path, output_file, and output_dir as input and creates the corresponding configuration files.

These exporter_ functions serve as the core processing components of the Workbook Exporter web application. They are responsible for generating the configuration files for the various exporters based on the input CSV file.

You can create similar functions for other exporters, following the same pattern, and add them to the run_scripts function so that they can be selected and executed based on the user's choices.
