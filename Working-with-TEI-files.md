****** DRAFT ******

The manuscript descriptions are encoded using a customized TEI schema and stored in repositories (one for each catalogue) on GitHub hosting service.

## Setting up GitHub
1. Go to https://github.com and sign up for a GitHub account.
2. Email the username you have chosen to ____ so we can grant you the ability to modify the TEI files (you can proceed with the following steps while waiting).
3. Go to https://desktop.github.com, download and run the installer.
4. Sign in to GitHub in the desktop client with the account you just created.
5. Click the _Clone a repository_ button.
6. Select the option that corresponds to your catalogue name and ends with "-mss". Choose a location on your PC (must be on local or network drive that has been assigned to a letter) into which to download the files.

You now have a copy of everything you need to get started, including the latest versions of all the TEI files.

## Editing TEI files
1. The TEI XML files are kept in a folder called 'collections'. You can edit them on your PC, using OxygenXML or another editor, saving as you go along. You can create or delete files.
2. Create subfolders as needed to keep the files for each collection together. Individual TEI files can be named as you wish but ensure that:
    * Only one version of manuscript description exists in the _collections_ folder. Do not store backup copies or maintain two versions in two files.
    * Each manuscript description has a unique identifier in an `xml-id` attribute on the root `TEI` element within the TEI XML file. This will be used to create the URL of the manuscript on the web site. To ensure that this is unique it might be a good idea to maintain a spreadsheet to keep track of identifiers, shared by everyone who works on your catalogue.
3. Periodically click _Fetch origin_ to download changes anyone else might have made since in the meantime. Doing so regularly helps to avoid making conflicting changes to the same files.
4. When you have completed a task (such as adding a new manuscript description, or searching and replacing something across all existing ones), you should commit. This stores the state of all the files, labelled so you can easily revert back to that point in the future. To commit:
    1. Ensure all the files you want to include are selected in the _Changes_ tab, deselecting any you may have been working on for some other reason, or which aren’t ready.
    2. Enter a summary (something short, like the subject if you were sending an email to someone about what you've done.) 
    3. Optionally, enter a description (typically a sentence or two expanding on the summary.)
    4. Click _Commit to master_.

## Validating against the schema
TODO

## Making your changes available to others and the web site
The steps documented above only keep track of your work on your local PC. Your changes still have not been made available to anyone else. This is an extra step, which you should do as frequently as possible, to avoid making conflicting changes to the same files. But it will also make your changes available to be viewed on GitHub, and ready to be updated on the web site, so shouldn't be done if any of the commits you have made include files not ready for display to visitors.
1. When you are ready to share your changes, click ‘Push origin’. This uploads the files you have changed to GitHub.
2. It also updates the central repository's history with the commits you have made, and the summaries you attached to them. Therefore it is not necessary to inform the person who is responsible for updating the web site (although, if you have fixed something important, you can email them directly to ask them to [[run the processing scripts|Processing]] to update the web site immediately.)

The above is the simplest method of managing TEI files on GitHub. There are other methods to share changes between all the members of a group of cataloguers, and hold them back from being displayed on the web site, perhaps to allow major re-cataloguing to be done, while still being able to correct minor errors as push them to the web site in the meantime, but this is complicated and best attempted once you are familiar with the basic workflow described above.
