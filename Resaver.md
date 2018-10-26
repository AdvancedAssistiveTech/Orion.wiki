# Resaver
## "This loop prints out the existing information"
-> _Comment within code_

This function exists within the program to allow users to clone current ancillary information to a directory of their choosing. This function also allows the user to review the current information

### How to use:

Typing the number 2 and then pressing "enter" will initialise the resaver function. At this point, the current information about products is printed to the screen. The user is then asked to "specify a backup drive". This accepts an input (non case sensitive) from a - z. A directory containing this information will then be created in the selected drive.

To restore this information, after reinstallation of Orion, the text file should be copy-pasted into the "impfiles" directory

### Detailed breakdown of process:

When the user specifies a directory, it changes the letter in this code:

`new File("A:\\Obups").mkdir();
try {
  writer = new Formatter ("A:\\Obups\\prodinf.txt");
}
catch(Exception e) {
error = true;
}`

A writer is then used to save this file to the disk