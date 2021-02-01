While SheetsIO is pretty handy at getting data from a cell in a Google Sheet to a file you can then use in OBS, Google Sheets in itself has a number of nice features to help aid the user experience when it actually comes to updating this data. As a user, you want to perform the minimal amount of actions to update your graphics when your stream is live; you also want to make sure when working collaboratively, that other members on the broadcast team do not mess up your carefully config'd arrangement of cells!

Google Sheets in itself has pretty decent answers to all of this, in the forms of lookups, data validation, permissions and macros.

What is covered here:

* [General advice](#general-advice)
* [Data linking](#data-linking)
* [Protecting your sheet](#protecting-your-sheet)
* [Macros](#macros)

As a quick definition I'll use from this point: "workbook" = entire Google Sheet, "worksheet" = one tab within a workbook.

## General advice
* **Clarity** - SheetsIO can only 'look' at a single worksheet per config - so it's best to keep that worksheet as uncluttered and clear as possible.
* **Separate lookup data** - I'd generally advise having any reference data on separate worksheet(s) within your Google Sheet, then have one central worksheet you pull relevant info into - all Google Sheet functionality can pull in from other worksheets within the same workbook, so there's no reason why not. If that data needs to reach your file system, you can just have a dedicated, cleanly defined area within your main worksheet to pull it into.
* **Colour coding!** I like to make my default background color for cells black, then any cells I'm using for labels white with black text, any cells that us as users should change have a light yellow colour, and any cells that use a formula to create a result (_and thus should not be touched!_) a light red background colour. This makes it super obvious to me what can and can't be touched at a glance.
* **Future-proof your formulas** - you have 4 teams now, but what if you might have up to 16? When performing lookups, give plenty of wiggle room for how your data might expand. Instead of A2:B5 for the lookup range, perhaps you should reserve the area A2:B17 and mark those cells with a background colour so that you know this area is to be used only for that purpose. This will prevent you from having to quickly try and update a bunch of formulas if your needs expand beyond what your originally imagined. Better to have too much space reserved than not enough.
* **Absolute references** are your friend on your main sheet - e.g. `$B$2` instead of `B2`. When it comes to moving data about (which macros do a lot), having absolute references helps to not confuse/change the references.

# Data linking
A simple example might be that you have teams, each with a name and a logo. It makes sense that if you're choosing a team for the "team1" slot (to occupy a `team1Name.txt` and a `team1logo.png` perhaps), you wouldn't want to _manually_ enter their name and copy/paste their logo each time, or have to select them individually - you want those two pieces of data linked.

e.g.

![Final product](https://github.com/GrandyB/SheetsIO/blob/master/.github/WIKI_IMAGES/wiki-lookup-final.png)

Google Sheets, like most other spreadsheet software, has the concept of functions - "this cell's value will be the result of THIS" and you input some kind of calculation, and as if by magic there it is. For our example, the specific function we will leverage is VLOOKUP.

Let's say we have a 'Main' worksheet (currently empty) that will serve as our SheetsIO main sheet, and we then create a 'Lookups' worksheet for data to pull in:

![A sample 'Lookups' worksheet](https://github.com/GrandyB/SheetsIO/blob/master/.github/WIKI_IMAGES/wiki-lookup-teams.png)

**A2:A5** holds all the names of our teams, and **A2:B5** is the home for our team data as a whole.
Future-proofing, as mentioned above - let's say we _could_ have up to 16 teams at any one time, so let's block that area out with a background colour:

![Teams area blocked out](https://github.com/GrandyB/SheetsIO/blob/master/.github/WIKI_IMAGES/wiki-lookup-teams-expanded.png)

Now, we could say **A2:A17** contains all the names and **A2:B17** contains all the data for teams and their logos; this gives us the space to grow without having to alter our formulas.

Back onto our main sheet - we want to create a dropdown with all the team names, and an auto-completed cell with that team's logo in it.
Let's create the dropdown first - thankfully with Google Sheets it's very easy!

Choose the cell (let's say **B2**), go to 'Data' menu > 'Data Validation' and use the name range from the Lookups worksheet:

![Data validation for names](https://github.com/GrandyB/SheetsIO/blob/master/.github/WIKI_IMAGES/wiki-lookup-data-validation.png)

This will then turn your cell into a dropdown with all the team names in it - as you add more team names in the lookup tab, it'll add them as options in the dropdown!

The cell next to this is where the real magic happens - here's a sample formula and what it means:

```=VLOOKUP($B$2,Lookups!$A$2:$B$17, 2, FALSE)```

Using the value in **B2** as the search key (the cell your dropdown is in), look in the region **A2:B17** in the 'Lookups' tab, and take the 2nd column's value for whichever row you find it on. The 'false' at the end is usually necessary, to say that the data is unsorted - I've found that Google Sheets can get a bit confused without this.

Et voila! You have a drop down for your team name, and an auto-filled cell with that team's logo in - these cells can then be used in SheetsIO as your "team1Name.txt" and "team1Logo.png" files for example.

If you want to be even fancier, why not have (if B2 is dropdown, B3 is image link) in B4 `=IMAGE($B$3)`? This will give you a preview of the image link in that cell. You don't want SheetsIO to use that cell, but it's nice as a preview for the user.

# Protecting your sheet
'Tools' > 'Protect the sheet'.
In the sidebar that appears, you're probably better off ticking 'Except certain cells' and selecting the ranges that you want others to be able to edit, then protecting it so only you can edit everything else.

# Macros
On my sheets, I have created a few buttons that act as triggers for macros, such as swapping or wiping cell contents - useful when in a hurry!

Setting this up is as simple as recording the macro (perform the actions as you would yourself) and add a 'drawing' (that looks like a button) which is used to trigger it.

Let's say you have team 1's name in B2, team 2's name in B3.
* Go to 'Tools' > 'Macros' > 'Record macro'
* Copy B2's contents
* Paste into B4
* Copy B3's contents
* Paste into B2
* Copy B4's contents
* Paste into B3
* Wipe B4, remove data validation on it
* Save the macro with a good name

Next step is to create a drawing to act as the button, 'Insert' > 'Drawing'. Double click on the shape to add text into it:

![Button drawing](https://github.com/GrandyB/SheetsIO/blob/master/.github/WIKI_IMAGES/wiki-macro-drawing.png)

Once added, click the three dots on the new drawing and assign the macro script you created:

![Button drawing](https://github.com/GrandyB/SheetsIO/blob/master/.github/WIKI_IMAGES/wiki-macro-assignment.png)

Click the button, and the two items will switch places!

Can create any manner of macro that you wish, including setting default/original values which is another I find particularly useful.