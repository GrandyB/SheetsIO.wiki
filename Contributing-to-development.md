# Creating new dev releases
Using eclipse:

1. Right click the project -> Export -> Java -> Runnable JAR file
1. Export destination as `SheetsIO\dist\dist.jar` - a 'dist.jar' in the '/dist' folder is used by the .exe packager
1. In the `/.github` folder, open up the jsmooth packager; it should have all the necessaries - just click the cog/paper 'build' button, and it'll create an .exe in the dist folder alongside the jar