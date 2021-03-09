# Contributions

### Making modifications to the zine machine blocks or adding block variations

_If you wish to add a new block variation for letters, spacers, or graphics_

If the scope of your change is larger than a days work, or will alter the folder structure, or modify some other aspect of the project, please follow the instructions for making a change to the zine machine body. Otherwise:

* create a branch with your name and a short 2-3 word description of your addition (e.g. gavin-owens-add-font-roboto)
* on the branch, add your blocks to the appropriate folder
  * if that folder doesn't exist, please create it using your best judgement
* push 

### Making a change to the zine machine body

_If you wish to make a change to some element of the zine machine body_

Open an issue and include the following: 

* Make the issue name simple and descriptive
* Images, diagrams, or graphics explaining the problem and proposed solution.
* A detailed description of why this proposed solution will improve the function of the zine machine.
* Tag a PR moderator of the zine-machine repository in your description using the @
  1. current moderator is @gavin-owens

Once the proposal is approved. 

* create a local branch on your computer with your name and the issue number connected by a hyphen (e.g. gavin-owens-11) 
* on the branch, make your changes to the .3dm source file
  * for now there is only one source file, but we may need to break it apart to parallelize work.
* generate the necessary STL exports and replace the old STLs
* if necessary, include new documentation for print settings, assembly, or usage.
* push your branch up to the repository
* submit a pull request for your branch and reference the issue number in the description
* include images of any test prints or evidence of testing the designs functionality

Once a moderator has examined your changes and deemed them to be of satisfactory quality, the pull request will be approved. Voila! The zine machine has evolved!