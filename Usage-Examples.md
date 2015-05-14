# Command-line Parameter Usage Samples

    z x.scala -l 'def command'

Opens **x.scala**, and looks for the text **def command**.

    z x.scala -! 'scalac x.scala'

Opens **x.scala**, and executes **scalac x.scala** with **x.scala** as the window context.

    z x.scala -c y.scala z.scala 

Opens **x.scala** in one column, and opens **y.scala** and **z.scala** in another column.

# Button Action and Text

## Traversing directory trees

In the tagline of a window, say you have this piece of text:

    /home/sandgorgon/projects/z-master/bin/images Get Put Zerox Close

If you B3, no highlighting - just a B3 action, right on top of Get, the action will be to get the contents of the directory given.

If you B3, no highlighting - just a B3 action, right on top of 'projects', the action that will be taken will be to open a new window that shows you the contents of /home/sandgorgon/projects.  If you would have done a B3 right on top of 'z-master', the action will be... you guessed it, to open a new window that shows you the contents of /home/sandgorgon/projects/z-master.

Now, if you B3'ed on Bind on the same window, then you can essentially traverse the directory tree just by clicking on a section of the path and the window contents will essentially update itself instead of opening many windows. This is what I prefer to do when traversing directory trees.

Of course, you can also B3 the directory contents shown in the window content and you can traverse the directory tree through there. Dot-dot (..) is recognized as well since it is a valid directory entry.

