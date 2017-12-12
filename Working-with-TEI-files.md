## Setting up GitHub
1. Go to https://github.com and sign up for a GitHub account.
2. Email the username you have chosen to ____ so we can grant you the ability to modify the TEI files (you can proceed with the following steps while waiting).
3. Go to https://desktop.github.com, download and run the installer.
4. Sign in to GitHub in the desktop client with the account you just created.
5. Click the ‘Clone a repository’ button.
6. Select the option that corresponds to your catalogue name and ends with "-mss". Choose a location on your PC (must be on local or network drive that has been assigned to a letter) into which to download the files.
7. You now have a copy of everything you need to get started, including the latest versions of all the TEI files.

## Editing TEI files
1. The TEI XML files are kept in a folder called _collections_. You can edit them on your PC, using OxygenXML or another editor, saving as you go along. You can create or delete files.
2. Create subfolders as needed to keep the files for each collection together. Individual TEI files can be named as you wish but each must be given a unique identifier in an `xml-id` attribute on the root `TEI` element within.
3. As you make changes, if you switch back to the GitHub desktop client and you will see them listed under the ‘Changes’ tab. Click on these to see the differences you have made. You can right-click and choose ‘Discard changes...’ to revert a file back to its previous state.
4. Periodically click ‘Fetch origin’ to download changes anyone else might have made since in the meantime. Doing so regularly helps to avoid making conflicting changes to the same files.
5. When you have completed a task (maybe adding a new manuscript, maybe searching and replacing something across all existing ones), you should commit. This stores the state of all the files, labelled so you can easily revert back to that point in the future. To do so, ensure all the files you want to include are selected in the ‘Changes’ tab, deselecting any you may have been working on for some other reason, or which aren’t ready. Enter a summary (like the subject if you were sending an email to someone about what you've done) and a description (optional, typically just a sentence or two.) Then click ‘Commit to master’.

## Publishing your changes
1. The above steps only keeps track of your work on your local PC. Your changes still haven't been made available to anyone else. This is an extra step, which you should do as frequently as possible, to avoid making conflicting changes to the same files. But it will also make your changes available on GitHub, and ready to be updated on the catalogue web site, so shouldn't be done if any of the commits you have made included files not ready for display to visitors. 2. When you are ready to share your changes, click ‘Push origin’.
3. There are methods to allow multiple cataloguers to work on the same TEI files, sharing their changes with each other, but not making them available to the web site. If this is something you’d like to do, contact _____ to ask for instructions.