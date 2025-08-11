## Help!

This page addresses many questions of the form 'How do I...?' which may arise when first using this application. 

### How do I compare two files? 

First of all, for this program, comparing two files means the following: find all lines on the first file that *are not* on the second file. The program will perform a *direct* comparison. To perform this operation, there must exist an Operation Tab open. Once such a tab exists, select it and in the two drop down menus select the tab names which contain the files you wish to compare. Select the `Take Difference` button to load the comparison in the output window on the tab. 

### How do I get rid of unimportant parts of my data?

If you find yourself in the situation where you have columns in your data that you do not need, or you wish to get rid of them to perform a comparison, you want to use the `cut` feature. Cut is a program that was designed for this very purpose, and Blue has a very small implementation of it for use. To use it, open a Text Tab, if there is not one open already, and open the file you wish to edit. Select the `edit` menu, and select the `cut` submenu. The application will then prompt you for a range of numbers. These will be the columns which are _kept_ by the `cut` method. Currently, there is no way of specifying what the column separator is, the only supported column separator is a comma.  