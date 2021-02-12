# Troubleshooting
Encountering issues? Hopefully the system is providing error message(s) in the UI, if not, check the `/logs` folder!

## "Java has not been found on your computer."
First of all, make sure you have [Java](https://java.com/en/download/) installed.
If you're sure you have Java but you still get the error, ensure that you have it on your system's PATH variable - there's numerous guides out there on how to do this, but here's [one of them](https://kingluddite.com/tools/how-do-i-add-java-to-my-windows-path) - worthwhile to restart your machine afterwards too.

If neither of those things work, each release of SheetsIO contains an accompanying `.jar` file and `startJar.bat`. Run `startJar.bat` - it will open up the SheetsIO jar within that folder with the logging parameter added; if you just run the `.jar` file straight, it won't log by default.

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

# Something else?
Report any recurring bugs (with log files) in the [issues tab](https://github.com/GrandyB/SheetsIO/issues), or contact me on Discord (Grandy#0243) or [Twitter](https://twitter.com/GrandyB93).