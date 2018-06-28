## Quick XML Upload Tricks

I don’t know about other users, but Nortridge was my first real introduction to working with XML, SQL, and VB Script. I sort of fell into managing a lot of the back end development, and have had to learn along the way, particularly through the bulk change and addition of fields when we switched our systems over to NLS. As such, here is my trick to quickly editing fields in a single upload.

### Programs: Microsoft Excel, Notepad++

Note: For those of you that don’t know, Notepad++ is a free program that works like notepad with many more features, including the ability to save and write in multiple programming languages, tabbed sheets, and a very strong search and replace feature that I will show in this.

**Step 1:** Extract a report to excel from NLS. This will need, at minimum, the CIF Number and/or Loan Number of the loans you are updating.

![](https://discourse-cdn-sjc2.com/standard11/uploads/nortridgesoftware/original/1X/5319f10c14d49293158e66e41fae0ad2cf43e5b0.JPG)

**Step 2:** Depending on the number of loans, the amount of data, or the kind of data, you may want another spreadsheet with the data you are merging, and some common element between the two sheets to splice them together. Loan Number, VIN#, SSN, for example.

![](https://discourse-cdn-sjc2.com/standard11/uploads/nortridgesoftware/optimized/1X/58fa3bb23610e7ace4350558928384f549828a9e_1_690x264.JPG)

**Step 3:** Write your XML in the excel sheet by adding columns and fill down

![](https://discourse-cdn-sjc2.com/standard11/uploads/nortridgesoftware/original/1X/a58256160d7a37f3763624722230927d043cb093.JPG)

![](https://discourse-cdn-sjc2.com/standard11/uploads/nortridgesoftware/optimized/1X/6afb59a28b13ce71a365fd0491e766adadcd12e3_1_690x148.JPG)

![](https://discourse-cdn-sjc2.com/standard11/uploads/nortridgesoftware/optimized/1X/1e47e5ed3e968dbeaa39224dd619dc82903338b1_1_690x54.JPG)

**Step 4:** I take the written lines of code and move them to Notepad++ with a simple copy and paste.

![](https://discourse-cdn-sjc2.com/standard11/uploads/nortridgesoftware/optimized/1X/8c96a3226a85c11bd798e0bbd5210e7692fd5e3f_1_690x96.JPG)

**Step 5:** Ctrl+F brings up the search and replace functions. With this I remove all spaces. Some of the spaces may get brought in as tabs. I will replace those with nothing forcing it into a single line of code.

![](https://discourse-cdn-sjc2.com/standard11/uploads/nortridgesoftware/optimized/1X/caf46d9f81b182532e27ee990e35961d615302ba_1_690x333.JPG)

**Step 6:** Now comes the organizational part. If you notice in the last screen shot search mode has an extended option with several \letters in parenthesis. \n forces the replace onto a new line. \t tabs it in once. \t\t tabs in twice. So the following replace function will lead to some nice results

![](https://discourse-cdn-sjc2.com/standard11/uploads/nortridgesoftware/original/1X/859b22fc7debae645331309e690da9011a42d195.JPG)

![](https://discourse-cdn-sjc2.com/standard11/uploads/nortridgesoftware/original/1X/ee741f4dfd2aae1797e8250dff4125b23f7b887e.JPG)

Several search and replaces later I have this. Don’t forget to Add your NLS tags to the ends and xml version at the top!

![](https://discourse-cdn-sjc2.com/standard11/uploads/nortridgesoftware/optimized/1X/7ed8f8f07c1984edaf5a14e9fa369b5bd0dfd4f8_1_255x500.JPG)

**Step 7:** This is crucial. Save as an xml file. Seems obvious, but this changes the way Notepad++ looks at the file and activates a useful feature.

![](https://discourse-cdn-sjc2.com/standard11/uploads/nortridgesoftware/original/1X/107d83b55625c0af5df3ae4a42358a072d80929d.JPG)

Upon Saving as an XML file, the colors of the text will change, and a red line will form on the left hand side that wasn’t there before with collapsing boxes.

![](https://discourse-cdn-sjc2.com/standard11/uploads/nortridgesoftware/original/1X/0fa667b9f9601e2afb3b18635b576b9d559cac96.JPG)

**Step 8:** Review for breaks in the Code! As seen in the screenshot below, I removed a <LOAN tag from the code. As such, selecting the top NLS tag does not connect the red line to the bottom tag, and where the tag is missing, the following lines are in white with nothing to connect to.

![](https://discourse-cdn-sjc2.com/standard11/uploads/nortridgesoftware/optimized/1X/fd82e494ca10850fdb398c49b79e0d87b88e48cf_1_312x500.JPG)

It’s not perfect, but this is a great way to learn the xml for a beginner and to minimize mistakes. I hope this helps!