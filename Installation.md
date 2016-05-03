### Steps to install the library 

1. Download the code as a ZIP file to your hard drive.

2. Extract the zipped files to a local directory. Note that the files will install themselves into a directory called "idl_cpu_pm-master". 

3. Add the files of the library to your IDL path. You have many possibilities to do that:

    3.1 From your IDL Workbench, go to _Window -> Preferences -> IDL -> Paths_ tab. Click the "_Insert..._" button and search for the idl_cpu library directory.

    3.2 From the command line, expand the path to include the directory of the library 

        `!PATH = Expand_Path('_your_cpu_pm_path_')  + ';' + !PATH`