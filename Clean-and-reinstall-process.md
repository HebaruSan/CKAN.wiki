If you have installed all your mods through CKAN, it is a quick and painless process to completely re-create your modded KSP installation. This will clean up most CKAN errors you may be experiencing.

## Phase 1 - Save your installed mods as a "favourites" list.

1. Open the CKAN GUI client
1. Click on the **File** menu, then select **Export installed mods...**
1. Browse to a location in the **Export Mod List** dialog box
1. Type a filename for your mod list
1. In the **Save as type:** drop down, select "CKAN favourites list (*.ckan)
1. Click the **Save** button
1. Close the CKAN client

## Phase 2 - Clear out your KSP installation

1. Open your operating system's file manager/explorer program
1. Go to your KSP game folder (directory)
1. Copy the "CKAN" folder to "CKAN-backup"
1. Open the "CKAN" folder
1. Select all files other than the "downloads" folder
1. Delete the selected files
1. Return to KSP game folder
1. Copy your "GameData" folder to "GameData-backup"
1. Open your GameData folder
1. Select all contents, then find the "Squad" and "SquadExpansion" (if present) folders/directories and un-select them
1. Delete the selected files & folders

At the end of this process you should have a "CKAN" folder containing a "downloads" folder which contains all your cached downloads, and a "GameData" folder containing just the original "Squad" folder with all its contents as installed with the game.

## Phase 3 - Reinstall your mods

1. Open the CKAN client
1. Click on "Refresh" to get an up to date list of mod releases
1. Click on the **File** menu, then select **Install from .ckan...**
1. Find and select the file you created in Phase 1
1. Click on **Open**
1. Click on **Continue**

If any of your mods were old versions, they will be downloaded and the new versions will be installed, while all other mods should be installed from cache. 

## Phase 4 - Tidy up

If all your mods are installed successfully and you are no longer experiencing errors, perform the following steps:
1. Return to your operating system's file manager/explorer program
1. Delete the "CKAN-backup" and "GameData-backup" folders

If instead, things are now worse than they were before, perform the following steps before continuing your troubleshooting:
1. Return to your operating system's file manager/explorer program
1. Delete the "CKAN" and "GameData" Folders
1. Rename the "CKAN-backup" folder to "CKAN"
1. Rename the "GameData-backup" folder to "GameData"

