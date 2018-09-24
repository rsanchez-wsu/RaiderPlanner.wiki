# Using FileChooser

After a lot of research into issue #325 we found that the reason that accounts weren't being created is that the original author wasn't using FileChooser correctly. The important Note to take from it was that the file needed to be created first, then the data can be written to that particular file. Here is some light reading that provides some good examples.

[Example 1](http://java-buddy.blogspot.com/2012/05/save-file-with-javafx-filechooser.html)

[Example 2](https://docs.oracle.com/javafx/2/ui_controls/file-chooser.htm)

[Example 3](https://www.programcreek.com/java-api-examples/?class=javafx.stage.FileChooser&method=showSaveDialog)

[Example 4](https://www.youtube.com/watch?v=lFkYt2jKrYc)