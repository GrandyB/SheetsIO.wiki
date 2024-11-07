# Troubleshooting
Encountering issues? Hopefully the system is providing error message(s) in the UI, if not, check the `/logs` folder!

## "Java has not been found on your computer."
First of all, make sure you have [Java](https://java.com/en/download/) installed, and if at any point it asks if you want Java on your system PATH, agree to it!
If you're sure you have Java but you still get the error, ensure that you have it on your system's PATH variable, or one of JAVA_HOME/JRE_PATH/JDK_PATH environment variables are set, as this is what the SheetsIO.exe looks for when launching. There's numerous guides out there on how add variables to your path, but here's [one of them](https://kingluddite.com/tools/how-do-i-add-java-to-my-windows-path) - worthwhile to restart your machine afterwards too. If you want to find out where you currently have Java installed, easiest way is to search for Java in your start menu/programs, and right click -> properties on one of the Java results to see where it is stored. 

One other thing to try would be using the accompanying `.jar` file rather than the `.exe`. Each release of SheetsIO contains an accompanying `.jar` file and `startJar.bat`. Run `startJar.bat` - it will open up the SheetsIO jar within that folder with the logging parameter added; if you just run the `.jar` file straight, it won't log by default.

## "Unable to find application.Main"
This seems to be an issue with the way SheetsIO releases are packaged.
The latest versions of Java do not package JavaFX by default, and SheetsIO is not packaging that currently.
Changes will be made to do this in the future but requires further tweaks before releasing.

For the moment, you can get a repackaged jar for 0.7.2 here, which you can easily run using the .bat file that has been in the folder with all recent releases:
https://drive.google.com/file/d/1Yi6Mh03Vx3jUu7GjOFg36e42PkP66lES/view?usp=sharing

## JsonSyntaxException / MalformedJsonException 
e.g. **com.google.gson.JsonSyntaxException: com.google.gson.stream.MalformedJsonException: Unterminated array at line 14 column 4 path $.cells[7]**

This one is pretty descriptive! Your json file is invalid - even tells you where the issue lies - line number, column number, which array value it's at!
If you still have issues, try running your config through a service like [JSONLint](https://jsonlint.com/).

## 403 - PERMISSION_DENIED - "API has not been used in project before or is disabled"
This means that the key you're using is "correct", but isn't enabled on your project in Google.
Refer to the [api key section](#google-sheets-api-key) (specifically step #5) to fix.

## 403 - PERMISSION_DENIED - "The caller does not have permission"
Ensure that your Google Spreadsheet has been shared so that 'anyone with the link can view'.

## 'no protocol' error message
If you're using a fileExtension (e.g. using images, videos) and the cell you specify in the config does _not_ contain a link to media of an applicable type on the sheet, this error message may appear.

e.g. if your config is `{ "cell": "A1", "name": "anImage", "fileExtension": "png" }`" and the actual contents of A1 is 'thisisnotanimage', you'd get the error `no protocol: thisisnotanimage`, because it is attempting to connect to (what it expects to be) a hyperlink and failing.

`no protocol: #N/A` is a common one, as `#N/A` is sheets' common lookup error that it puts in the cell. In Google Sheets, you can add error handling to cases like these, e.g. `=IFNA(VLOOKUP_HERE,)` - this way, if the lookup returns nothing, it uses the second parameter (and leaves the cell empty instead of putting `#N/A` in there).

## "Unable to parse response from Google - expected json but received the following"

This error suggests that our call to the Google API has gone awry. This suggests your config has an invalid value. Check that:

- Your `spreadsheetId` is one complete string, with no superfluous parts (see [Readme](https://github.com/GrandyB/SheetsIO#spreadsheetid) for guidance)
- Your `worksheetName` has no forward slashes (issue [#45](https://github.com/GrandyB/SheetsIO/issues/45))

# `application.models.json.GoogleSheetsResponse.getMutatedRowColumnData(GoogleSheetsResponse.java:48)`

This error suggests the Google Sheets API was happy with the request and provided a response, but was lacking any values.
This may suggest that there is something wrong with what spreadsheet range it thought we were asking for.
In the case this was found, the tab name resembled a cell reference which confused the API, so if your tab sheet name is e.g. `P1` - change it to something else.

# Something else?
Report any recurring bugs (with log files) in the [issues tab](https://github.com/GrandyB/SheetsIO/issues), or contact me on Discord (Grandy#0243) or [Twitter](https://twitter.com/GrandyB93).