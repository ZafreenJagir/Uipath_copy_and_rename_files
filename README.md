# Exercise 6: Copy and Rename Files
##### Name : Zafreen J
##### Register Number : 212223040252
## Aim:
To copy a file (or folder) from a source location to a destination location with a new name using UiPath.

## Procedure:
For Copying a File and Renaming
Drag and drop the Copy File activity.

In Path (Source), give the full path of the file to copy. Example: "C:\Users\Admin\Documents\Report.xlsx"

In Destination, give the target path with the new name. Example: "C:\Users\Admin\Documents\Report_Backup.xlsx" Here, the file is not only copied but also renamed.

For Copying and Renaming a Folder
Use Copy Folder activity (UiPath.System.Activities package).

In Path, give the source folder path.

In Destination, give the new folder path with the renamed name. Example:

Source: "C:\Projects\OldFolder"

Destination: "C:\Projects\NewFolder"

Alternative Using Assign (If no activity is used)
If you want to rename after copy:

Use Copy File activity to copy with the same name.

Then use Move File activity to rename the copied file to the new name.
## Design Workflow:

<img width="947" height="704" alt="image" src="https://github.com/user-attachments/assets/82fd7545-6c39-4754-9dcb-42cdf37bc9f4" />


<img width="746" height="579" alt="image" src="https://github.com/user-attachments/assets/8e663ffa-4c31-4c42-bc35-14c35d64a622" />




## OUTPUT :

<img width="846" height="381" alt="image" src="https://github.com/user-attachments/assets/16018270-11a2-43d2-aa67-fbbb9194ea28" />


## RESULT:
The file/folder is successfully copied to the destination path with the new name.
