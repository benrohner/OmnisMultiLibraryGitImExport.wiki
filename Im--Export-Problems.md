# Introduction
On this page I would like to collect problems that occurred during the import and document the solution if available.

# 1. Error: "The object cannot be found" during import.

## Hypothesis

Omnis stores all information about an attribute of a class or window in separate subfolders. The existence of an attribute fixes Omnis to the existence of the folder. The folder contains further files with the parameters of the attribute. However, if the folder is empty, which can happen because Git is only interested in files and not in folders, the import fails.

## Solution approach

1. Check which object it is
1. Navigate to the appropriate location on the file system
1. If you remove this folder the error should have disappeared
Caution: The object is then of course also deleted


# 2. Error: Error setting method text: [0].name (Unexpected error code: 1)

## Hypothesis
Variables are used in the code which are not defined in the class.json. 

## Solution approach

1. Find out in git history what has last changed in the specified object.
1. Check if something is lost during merging.
1. Update missing entries, if necessary.  


# 3. Merge conflict for same ident OR Error: Imported Object with a duplicate ident

## Hypothesis
Two developers changed the same object at the same time in different branches. Problem appears mainly with UI elements, but can also be an issue with new methods in an object etc.

![Merge Conflict because of same Ident](https://raw.githubusercontent.com/benrohner/OmnisMultiLibraryGitImExport/assets/images/MergeConflict.png)

![Error: Duplicate Ident](https://raw.githubusercontent.com/benrohner/OmnisMultiLibraryGitImExport/assets/images/ImportError.png)

## Solution approach

The idents must be adjusted manually in a text editor.
1.) Change the idents in the affected object.json files so that they are correctly in ascending order.
2.) Enter the next free ident (last ident you used+1) to the class.jason file.

![State after merge](https://raw.githubusercontent.com/benrohner/OmnisMultiLibraryGitImExport/assets/images/OverviewChanges.png)

![Overview required changes](https://raw.githubusercontent.com/benrohner/OmnisMultiLibraryGitImExport/assets/images/ReorderIdents.png)

