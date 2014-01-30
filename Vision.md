The vision folder is where code lives that processes what Seawolf sees and returns useful information.

# Running Code
Testing the vision code is a two step process.  First, the server needs to be running in the background.  Then you can run the necessary tests.
### Start the server
Start the program:

`$ cd [path to seawolf5]`

`$ python run.py`

On the right side of the screen, select the option Communication -> "SVR".  Click the button at the bottom center of the screen labeled "Run".  Do the same for the option Debugging -> "SVR Watch".
### Running the test
Verify that the file "seafolf5/vision/entities/__init__.py" contains the file you want to run.  At the top of the file you should see the import statement for the file you are trying to test.  Near the bottom you should see a line that says, "entities_classes = { ....".  Entries are oragnized using the format:

"name_to_call_entity" : EntityClassName

Look for the EntityClassName you are interested in testing.  Now run your test with the following code:

`$ cd seawolf5/vision`

`$ python run.py [name_to_call_entity] forward -c forward [path to video to test with]`