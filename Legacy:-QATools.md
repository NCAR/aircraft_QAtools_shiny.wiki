

(**This page refers to the legacy R based QAtools that was used up until 2022. In 2023 a new Jupyter Notebook based tool called [QAtools Notebook](https://github.com/NCAR/aircraft_QAtools_notebook/tree/main) was released.**)

A member of RSIG has been responsible for updating the code for the recent projects, building on Al Cooper's original work.

* WE-CAN (2018) - Adriana Bailey
* OTREC (2019) - Britt Stephens
* SPICULE (2021) - Britt Stephens
* ASPIRE-TEST (2021) - Britt Stephens
* MethaneAIR21 (2021) - Britt Stephens
* ASPIRE (2021) - Taylor Thomas
* TI3GER (2022) - Britt / Adriana / Taylor
* ACCLIP (2022) - Britt / Adriana / Taylor

# Deploying QAtools

The location where QAtools is deployed varies by the platform it is deployed on:

## Groundstation Updates

QATools is located on the ground station at /home/ads/RStudio/QAtools. The remote repo is set to https://github.com/NCAR/aircraft_QAtools so you should not need to change this unless it somehow gets altered for some reason.

## DataVis Updates

For each project, you will need to update the code deployed at: http://datavisualization.eol.ucar.edu/aircraft_QAtools/

* ```ssh -Y <username>@datavisualization.eol.ucar.edu``` Use your CIT credentials to gain access. (if you can’t then you’ll need to request access by CWIG).
* The app is deployed here: /srv/shiny-server/aircraft_QAtools

## Barolo updates

QATools is located in /h/eol/ads/RStudio/QAtools

# Updating QATools

To update QAtools:

1. Resolve all discrepancies between the two GitHub repo's for Ranadu and QAtools and update the code on local disk
    1. Resolve discrepancies between the NCAR repo and Al's repo at https://github.com/WilliamCooper/QAtools. There may also be changes to https://github.com/NCAR/Ranadu and/or https://github.com/WilliamCooper/Ranadu that need to be resolved and merged.
    1. Do a git pull from  https://github.com/NCAR/aircraft_QAtools.

1. For SPICULE, we decided to then create a project-specific branch of QAtools. After some discussion, a decision was made to use tags, over branches for projects. See QATools Maintenance Strategy > Version Control at the bottom of this page. 

1. QAtools needs access to a netCDF file from a flight so it can figure out all of the variable names being used in this project. If the project xml is changed by the SE's then the configuration may need to be rerun. The code will look for the netCDF file in the directory set by Ranadu/R/DataDirectory.R, which will be either the dir set by $DATA_DIR or a best guess based on the platform you are running on.

1. To set up a new project (**usually done by an RSIG member, as noted above**):
    1. Update QAtools/makeConfiguration.R with changes for the new project (change NewProject, Flight (to tell the code which netCDF file to use), and the appropriate PJ block for the aircraft the project is flying on, etc) and then run it.
    
        ```Rscript makeConfiguration.R```

        This will generate a file called NewConfig that contains the block for the new project.

    1. Edit global.R and change the Project variable and add the project to the PJ array.
    1. Edit Configuration.R and add the block above the previous project.
    1. There may be other changes. Feel free to add notes here as you discover them.

1. Once the RSIG member lets you know that the code is updated for the project, you can perform a git pull to fetch and merge the updated code on both the groundstation and DataVis (and barolo for local projects). 

# Running QAtools from the command line

The push_data script on the ground station runs the command-line version of QAtools on each flight to generate a PDF of the review plots. To run this by hand, from within the QAtools dir:

```Rscript DataReview.R <project> <flight>```

Note that DataReview.R requires an actual flight (RF, TF, FF). It will not run on ground data. QAtools runs on files with all the variables, not the production files. When the RAID disk crashed, we lost many of the full-varaiable files. They will need to be regenerated if anyone ever wants to run QAtools for those old projects.

# Launching the QATools App

## From within RStudio

Open either the ui.R or server.R files and click Run App or type in a R console:
```shiny :: runApp()```

## On DataVis 

In a browser window, go to: http://datavisualization.eol.ucar.edu/aircraft_QAtools/

## On a computer on the Ops Center network

(either the groundstation computer or any other computer on the ops network)

Type the following in the address bar of a browser: 

```raf-groundstation2:3838/QAtools```

If the url does not work, check to make sure that there is a link to QATools in /srv/shiny-server.</p>

# Restarting the shiny server

You can restart the shiny server by running the following from the terminal on the groundstation:

```sudo systemctl restart shiny-server```

and wait for the new pages to render. CWIG maintains a group who can execute this.

# Other

Ranadu is a dependency, so any updates to Ranadu should be updated here, as appropriate.

Modify the server config file in /etc/shiny-server if you'd like to make changes to the hostname or other server details. 

# QAtools Maintenance Strategy

## Deployed Locations
* datavisualization.eol.ucar.[edu:/srv/shiny-server/aircraft_QAtools](http://edu/srv/shiny-server/aircraft_QAtools)
* raf-groundstation2: /home/ads/RStudio/QAtools

## Automatic Updates

A cronjob running as user 'taylort' on datavisualization.eol.ucar.edu and as user 'ads' on raf-groundstation2 performs a `git pull origin main` every night at midnight.

## Version Control:

### GitHub: NCAR/aircraft_QAtools
1. At the start of the project, create a tag at the last commit called “Pre-<PROJECT>”.
1. Create (or use an existing) branch called “<project>” and perform all project related updates on this branch. Test changes before merge with main branch
1. Commit changes and merge with main branch
1. As the project progresses, if additional changes are made, they should be made on the <project> branch and merged with the main branch in the same way. 
1. At the end of the project, the <project> and main branch should be at parity. 
1. Create a tag at the last commit called “Post-<PROJECT>”.
1. <project> branch should be deleted. 

### GitHub: Ranadu
To incorporate changes on the WAC branch of Ranadu:

1. Create pull request from WAC branch
1. Merge WAC branch with master branch

Perform git pull on datavis, gs, and as nimbus on tikal at ~/RStudio/Ranadu