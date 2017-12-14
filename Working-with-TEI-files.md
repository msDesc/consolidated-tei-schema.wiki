****** DRAFT ******

The manuscript descriptions are encoded using a customized TEI schema and stored in repositories (one for each catalogue) on GitHub hosting service.

## Setting up GitHub
1. Go to https://github.com and sign up for a GitHub account.
2. Send a request that the username you have chosen be able to modify TEI files for your catalogue. This might be something you send to the organizer of your catalogue, or directly to your contact at the Bodleian.
3. Go to https://desktop.github.com, download and run the installer.
4. Sign in to GitHub in the desktop client with the account you just created.
5. Click the _Clone a repository_ button.
6. Select the option that corresponds to your catalogue name and ends with "-mss".
7. Choose a location on your PC (on Windows it must be on local or network drive that has been assigned to a letter) as the _Local Path_.
8. Click _Clone_.

You now have a copy of everything you need to get started, including the latest versions of all the TEI files.

## Editing TEI manuscript descriptions
1. Find the folder you specified as the local path when cloning.
2. The TEI XML files are kept in a subfolder called 'collections'. This must not be renamed or moved. 
3. You can edit the TEI XML files, using Oxygen or another editor, saving as you go along. Organize the collections folder however you wish, creating subfolders as needed. You can delete and create new files. Individual TEI XML files can be named however best suits your collections, but ensure that:
    * Underscores are used instead of spaces in filenames.
    * Only keep one file for each manuscript description in the _collections_ folder. Do not create backup copies or maintain two versions in two files.
    * Each manuscript description must be give a unique identifier in an `xml-id` attribute on the root `TEI` element within the TEI XML file. This will be used to create the URL of the manuscript on the web site. To ensure that this is unique it might be a good idea to maintain a spreadsheet to keep track of identifiers, shared by everyone who works on your catalogue.
4. Keep the GitHub desktop client open while editing and it will keep your local copies of the files synchronised with the central repository.
5. When you have completed a specific task (such as adding a new manuscript description, or searching and replacing to fix a misspelling across all existing ones), you should commit. This stores the state of all the files, labelled so you can easily revert back to that point in the future. To commit:
    1. Ensure all the files you want to include are selected in the _Changes_ tab, deselecting any you may have been working on for some other reason, or which aren’t ready.
    2. Enter a summary (something short, like the subject if you were sending an email to someone about what you've done.) 
    3. Optionally, enter a description (typically a sentence or two expanding on the summary.)
    4. Click _Commit to master_.

## Validating against the schema
TODO

## Making your changes available others and visible on the web site
The steps documented above only keep track of your work on your local PC. Your changes still have not been made available to anyone else. This is an extra step, which you should do as frequently as possible, to avoid making conflicting changes to the same files. But it will also make your changes available to be viewed on GitHub, and ready to be updated on the web site, so shouldn't be done if any of the commits you have made include files not ready for display to visitors.
1. When you are ready to share your changes, click _Push origin_.
2. This uploads the files you have changed to GitHub. Most of the time, this will simply report back that it has succeeded. But, if someone else has been editing some of the same files, you may be told there is a conflict. To resolve this, _________
3. Pushing also updates the central repository's history log with the commits you have made, and the summary messages you attached to them. Therefore it is not necessary to inform the person who is responsible for updating the web site (although, if you have fixed something important, you can email them directly to ask them to [[run the processing scripts|Processing]] to update the web site immediately.)

The above is the simplest method of managing TEI files on GitHub. There are other methods to share changes between all the members of a group of cataloguers, and hold them back from being displayed on the web site, perhaps to allow major re-cataloguing to be done, while still being able to correct minor errors as push them to the web site in the meantime, but this is complicated and best attempted once you are familiar with the basic workflow described above.
