![image](https://github.com/user-attachments/assets/defd38f6-7529-49eb-b2ba-33186a7bc4ab)

When you first open the app, you will see an introductory screen. This shows the version information, license information, and other information about the app itself. Once you begin working on data, this screen will not be accessible for the rest of your session. However, in the top right of the screen, you may click the three dots to access the About window, which has some of the information in the introductory screen. Other useful information may be found in that menu as well. 
![image](https://github.com/user-attachments/assets/292625ef-379e-40aa-992d-8f38336655f6)

The left side of the screen houses the sidebar, where you can adjust settings and run initial processing or input/output steps. 
![image](https://github.com/user-attachments/assets/f3d681e4-d00b-42b1-9ce8-a11336bef3a3)
You can adjust the width of this sidebar by dragging the border of it, and there are two useful expanders that allow additional processing:
* Data Uploader (below the Input Data field)
* Additional Settings (at the bottom of the sidebar)

The data uploader will allow you to upload files to the app. If you are running the program via the web app, this is the recommended way to upload data to be processed. The filetypes are limited to files that can be read by the Obspy package (as well as supported .trc files from Tromino instruments). Because streamlit's data uploader can only upload files (and not folders), some of the SpRIT features may be limited, so that only specified files can be processed. (on the web app, the "Raw", "Directory", and "Batch" sources will not work. When running locally, you will need to copy the directory path directly in the Input Data/datapath field).

