You are going to need the following things all set-up and accessible from a prompt:

* JDK v1.6 or greater
* Scala v1.8.2 or greater 

# Build Process

1. Clone the ole repository (OR just download the source somehow - preserving the source code file/directory structure). Let us call the new location - $Z_ROOT.
2. Go to _$Z_ROOT/bin_
3. Run the following command: **scalac ../*.scala**
4. That's it :-), from this point on you already have a build of the z editor.

If you wanted to bundle the binaries then the next steps are needed.

5. Go to _$Z_ROOT_
6. Run the following command: **jar cmf MANIFEST.MF dist/z.jar -C bin . **
7. That's it, from this point on $Z_ROOT/dist/z.jar contains the latest binary you made.

# Notes...

The Scala jars in the _$Z_ROOT/dist_ is for Scala v1.8, replace them if you used a different version of Scala.
 