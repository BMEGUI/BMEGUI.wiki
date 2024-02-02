(for Praful)

Before actually diving into the updating the code, the following steps need to be done:

1. Remove different versions of the same code

2. Finalize the code that is executable and push that to the repo (for Praful)

2. Finalizing the files that needs to be tracked, in such a way that different versions of the code can tested, they should be using almost the same test-data unless specified. Also, keeping track of all the binary and txt files wouldn't be meaningful.

3. Understand the meaning of each file extensions and how they are being used in the code and how they are created at the first place.

| Extensions  |  Meaning          |   Purpose        |    Comments   |
| :----:      | :-------:         |  :-------       |    :-------: |
| .py         |  Python files     |    
| .exe        |  Executable files |                 |
| .c          | C program fles  |   Mostly exported using Matlab .m files to make the code run the code outside Matlab |
| .txt        | Mostly example data files |
| .mat        | Matlab data files  |  Created to avoid Matlab reading the txt or csv files rather binary files. | For efficiency |
| .m.         | Matlab scripts     |
| .ysd        |                    | the files are using in the python scripts. But they seem to be mostly a replacement for txt files | 
| .pyc | Python compiled byte code | A .pyc file is not necessary for the Python script to run, but it can improve performance by avoiding the need to recompile the source code every time the script is executed. | For efficiency. |
| .txt |
| .log |
| .prj |
| .in  |
| .DLL |
| .glade |
| .bmp |
| .h |
| .dsp |
| .dsw |
| .dev |
| .am | 

## Purpose of different directories in the main directory
