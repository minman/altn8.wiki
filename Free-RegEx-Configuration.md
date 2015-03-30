## Simple Cases (Java) ##
I know naming conventions change, but these seem relatively standard:

|**Case No.**|**Test Case Class**|**Class Under Test**|
|:-----------|:------------------|:-------------------|
|1.|`TestWibble.java`|`Wibble.java`|
|2.|`WibbleTest.java`|`Wibble.java`|

So without further ado, here are the configurations for the above two cases:

**Case 1:**

|**Match Expression**|**Replace Expression**|
|:-------------------|:---------------------|
|`^Test(.*?)\.java$`|`$1.java`|
|`^(.*?)\.java$`|`Test$1.java`|

**Case 2:**

|**Match Expression**|**Replace Expression**|
|:-------------------|:---------------------|
|`^(.*?)Test\.java$`|`$1.java`|
|`^(.*?)\.java$`|`$1Test.java`|

The `^` binds to the start of the current filename and the `$` to the end.  It's not required, but I prefer it ;-)  You may also notice the configuration tends to be in pairs with some symmetry.  This is simply because you typically want the reversal to work as well.  This is by no means necessary so for [Rails](http://rubyonrails.org/) development you may well want to setup a chain where you go from `wibble_controller.rb -> wibble.rb -> wibble_helper.rb -> wibble_controller.rb`.

## Multiple Mappings (our DB Tests) ##
We use both [SQLUnit](http://sqlunit.sourceforge.net/) and [Marjoree](http://rubyforge.org/projects/marjoree/) for database tests.  All our new tests tend to be written in Marjoree.  On occasions we have both a SQLUnit test and a Marjoree test for a single stored procedure.  No problem.  Given the following naming conventions:

|**Stored Procedure**|**SQLUnit Test**|**Marjoree Test**|
|:-------------------|:---------------|:----------------|
|`my_stored_proc.sp`|`test_my_stored_proc.xml`|`test_my_stored_proc.rb`|

We want to be able to jump to either the Marjoree / SQLUnit tests from the sproc, and get back to the sproc from either test.  So we use the configuration:

|**Match Expression**|**Replace Expression**|
|:-------------------|:---------------------|
|`^test_(.*?)\.xml$`|`$1.sp`|
|`^(.*?)\.sp`|`test_$1.xml`|
|`^test_(.*?)\.rb$`|`$1.sp`|
|`^(.*?)\.sp`|`test_$1.rb`|

Having the same match expression map to multiple replacements isn't an issue.  If a single file is found that matches then it's opened.  If more than one file is found then you get a familiar popup (ala recent files) to select which you meant, and you can hold shift and select all the options if you wish.
