
# Data Structure
The initial dataset comes in the form of a .csv file, named according to the date and time of export from the survey dataset. The internal structure consists of one line per site, with multiple panels (groups of columns corresponding to individual survey sections), of which the panels of interest are: 
*	[Cts] (information about CT units at a site)
*	[Mris] (information about MRI units at a site)
*	[Spects] (information about SPECT units at a site)
*	[Pet cts] (information about PET-CT units at a site)
*	[Pet mris] (information about PET-MRI units at a site)
*	[Spect cts] (information about SPECT-CT units at a site)
*	[Equipment details] (information about use of units)
*	[Equipment]
*	[Pac] (information about PACS)


# Data Cleaning 

The master script (2M_OP0529-CMII2-MASTER-SCRIPT-restructure.R) runs the data preparation script (2_OP0529_CMII2_all_data_prep.Rmd) eight times, one for each panel. Each of the single lines with multiple entry cells is split into a multi-line single-entry, one line per site x unit combination for individual modality panels, and one line per site x modality combinations for site panels. The separated data is merged back with site information. Each panel is exported as a separate dataset. 
Several data-fixes are also included:
*	String replace `Oem model [Mris]` to change 1,5T to 1.5T
*	Drop remaining columns with recurrent comma issues and that are not required for the analysis: `Oem model [Spects]`, `Mobile sites [Mris]`, Other [Pac]
*	Drop any lines that represent test sites or duplicates, as identified in a separate file of IDs of entries to be deleted. 
*	Replace `site ID` = 000 with the actual Site ID in multi-entry panels. (If there were more than five entries in the multi-entry panels, entries six and above were assigned IDs of 000 for both `Id` and `site Id`. Thus, they can't be uniquely identified once the dataset has been restructured.) 

# Data Pipeline

A summary of the workflow follows, and a detailed mapping of the file names for scripts, inputs, and outputs... 
![image](https://github.com/user-attachments/assets/df11185c-2498-45f8-84e2-86e79cbcf895)



