# "Splash" Screen
![SpRIT Splash Screen](https://github.com/user-attachments/assets/defd38f6-7529-49eb-b2ba-33186a7bc4ab)

When you first open the app, you will see an introductory screen. This shows the version information, license information, and other information about the app itself. Once you begin working on data, this screen will not be accessible for the rest of your session. However, in the top right of the screen, you may click the three dots to access the About window, which has some of the information in the introductory screen. Other useful information may be found in that menu as well. 
![About menu](https://github.com/user-attachments/assets/292625ef-379e-40aa-992d-8f38336655f6)

# Sidebar
The left side of the screen houses the sidebar, where you can adjust settings and run initial processing or input/output steps. When you initially open the app, you will be given the option to read in demonstration ("Demo") data (Demo Read) or Run processing on demo data (Demo Run).
![Sidebar Preview](https://github.com/user-attachments/assets/f3d681e4-d00b-42b1-9ce8-a11336bef3a3)

You can adjust the width of this sidebar by dragging the border of it, and there are two useful expanders that allow additional processing inputs:
* Data Uploader (below the Input Data field)
* Additional Settings (at the bottom of the sidebar)

The data uploader will allow you to upload files to the app. If you are running the program via the web app, this is the recommended way to upload data to be processed. The filetypes are limited to files that can be read by the Obspy package (as well as supported .trc files from Tromino instruments). Because streamlit's data uploader can only upload files (and not folders), some of the SpRIT features may be limited, so that only specified files can be processed. (on the web app, the "Raw", "Directory", and "Batch" sources will not work. When running locally, you will need to copy the directory path directly in the Input Data/datapath field).

After you have uploaded data, click the "Run" button to process your data using the settings specified. You may also choose to use the "Read" button to simply read in and preview the data stream before processing.

# Read Data (Data Preview Dashboard)
![Data Preview Dashboard](https://github.com/user-attachments/assets/76512d65-7214-4221-8e85-55e00bb1a165)

When you use the Read button, you will be shown the Data Preview Dasbboard. You may optionally remove windows from further analysis by Click-Dragging over the windows/times that you would like to remove in the "Raw Seismic Data" tab. Note that this will reload the Data Preview chart. There is also a tab that will show you information on your data.

![image](https://github.com/user-attachments/assets/c001b0dd-60b8-4663-b732-519d284c41ea)

# Run Data (Results Dashboard)
When you use the Run button, the data loaded into your session will be processed using the [sprit.run(*) command](https://github.com/RJbalikian/SPRIT-HVSR/wiki/04.-Python-API-and-SpRIT-Worfklow#example-workflow-spritrun-recommended). If you have read in data and removed windows, these will be incorporated into your processing. This will load the Results dashboard, which allows you to view, post-process, and export your processed HVSR data.

## Results Dashboard
![Results Dashboard](https://github.com/user-attachments/assets/8bf6a459-271c-418e-b043-24e6300f6022)
The Results Dashboard allows you to view, post-process, and export your processed HVSR data. Along the top of the Results Dashboard are buttons for downloading data. These are explained below:

### Download Buttons
| Button | Downloaded Item |
|--------|-----------------|
| Report (.pdf)  | A PDF containing the plot, SESAME test results, and summary table  |
| Data (.mseed)  | A MiniSEED file containing the seismic data read into the app. |
| Table (.csv)   | A Comma-Separated Values (CSV) value containing a summary table, including the results of the SESAME validation tests |
| Plot (.png)    | A Portable Network Graphics (PNG) file containing the results plot |
| Pickled (.hvsr)| A pickled/serialized file containing all the relevant information about the data, saved as a .hvsr file (this can be imported back into SpRIT for additional post-processing or review of data) |

### Results Dashboard Main Page
There are four main tabs (and the "Results" tabs has 3 subtabs), explained below:
| Tab      | Information Contained |
|----------|-----------------------|
| Reults   | Three subtabs, including: <br> * Plot: a plotly plot (currently only plotly supported for the streamlit app) showing the main "HV_Plot" figure with the results <br> * Results Table: an HTML table containing a summary of the results (this is useful for copy-pasting into local spreadsheet(s) <br> * Print Report: a printout of the results summary in monospace text |
| Data     | A MiniSEED file containing the seismic data read into the app. |
| Outliers | A Comma-Separated Values (CSV) value containing a summary table, including the results of the SESAME validation tests |
| Info     | A Portable Network Graphics (PNG) file containing the results plot |



# Additional Settings
Additional settings and parameters can be adjusted by expanding the "Additional Settings" expander.
![image](https://github.com/user-attachments/assets/163d8165-b8f7-4d7c-a49f-4467c90bf931)
