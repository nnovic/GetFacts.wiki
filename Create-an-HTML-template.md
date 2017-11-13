# Foreword 
This page is a tutorial for creating a basic HTML template. The goal of that template is to extract data from [https://github.com/explore](https://github.com/explore) in order to display these news in GetFacts.

# Open the editor

###### Desktop version
A "Template editor" shortcut has been added to your Startup Menu, in the "GetFacts" folder.

###### Portable version
Start the "TemplatesApp.exe" program.

# Create a new template

### Create a template file
![(Image: steps to create a new, empty template)](https://github.com/nnovic/GetFacts/blob/master/docs/click_on_create_new_template.png)
1. Click on the "Create new" button, located at the bottom of the "Select template file" tab. A file selection dialog will pop-up.
2. Type the name of the new template file. In this tutorial, the new template file will be called "getfacts_tutorial_1". The ".json" extension will be added automatically, it is not necessary to type it. Changing the directory is discouraged, for now.
3. Click on the "Save" button.

### Select the template to edit
![(Image: steps to select the newly created template)](https://github.com/nnovic/GetFacts/blob/master/docs/click_on_select_template.png)

The template file created in the previous section is now listed in the left side of the "Select template file" tab. It can be selected for edition. When selected, the right side of the tab shows a preview of its content. At this point, the new template is empty. 

1. Click on the "Select" button. The template file is now selected for edition.
2. The "Explore source code" tab becomes available. The Template Editor should automatically display open it.

# Download data

### Url & Parser
![(Image: steps to select the newly created template)](https://github.com/nnovic/GetFacts/blob/master/docs/click_on_browse_url.png)

In this tutorial, the data to analyze is an HTML page. 
1. Make sure that "HtmlParser" is selected.
2. Paste the URL of the targetted page (https://github.com/explore) in the dedicated textbox.
3. Click on the "Browse..." button.

### Layout
![(Image: layout of the "Explore source code" tab)](https://github.com/nnovic/GetFacts/blob/master/docs/source_explorer_screenshot.png)

The block of text on the left is the HTML code downloaded from https://github.com/explore. The structure on the right is the same code displayed as a tree.

Below are two textboxes that will be used to test XPath queries. XPath is the most important of the two "languages" that are used to extract data from the code (and the second is: Regular expressions).

# Analyze data

### Tip
At this point, it can be useful to open the same page in the web browser. Popular web browsers, such as Firefox, have "developer tools" that can be activated to help with the analysis of the HTML code.

### Trial and error
The creation of the template will involve a lot of "trial and error". It implies switching from the "Explore source code" tab to the "Edit template" tab, back and forth, until the desired data is displayed properly.

# Page data
![(Image: parts of the page in the web browser)](https://github.com/nnovic/GetFacts/blob/master/docs/github_explore.png)

From GetFacts' perspective, the "page" is the very HTML page that has been downloaded in the previous sections of the tutorial. It contains one or more "sections", each "section" containing "articles". The finality of GetFacts is to display thoses articles.

The "page" in GetFacts is made of:
* a title
* a short description/caption/catch-phrase
* an image and/or a video

### Locate the elements of the Page in the HTML code

###### Page title
![(Image: locate web page title)](https://github.com/nnovic/GetFacts/blob/master/docs/find_html_title.png)

![(Image: inspect xpath expression for title)](https://github.com/nnovic/GetFacts/blob/master/docs/found_html_title.png)

In HTML, the page title will usually be the text between the "<title>" and "</title>" tags.
1. Click on the magnifier icon, 
2. Type "<title>" in the search box and hit "Enter" to locate the text of the title
3. Click on the text of the title (hyperlink)
4. See how the corresponding node is selected in the tree
5. Inspect the suggested XPath Expression for the selection

###### Page icon
![(Image: inspect xpath expression for favicon)](https://github.com/nnovic/GetFacts/blob/master/docs/find_html_favicon.png)

In HTML, the page will usually have a "favicon" defined inside the "\<head\>" section. This is the small picture that is displayed in the tab of the web browser, next to the title of the page.

1. Click on the magnifier icon, type "favicon" in the search box and hit "Enter" to locate the URL of the picture.
2. Click on the link of the "href" attribute and inspect the resulting XPath expression
3. The XPath expression can be modified and tested. In this example, it can be simplified like this:
> /html/head/link[@rel="icon"]/@href

### Edit and test the template
![(Image: preview of the page template)](https://github.com/nnovic/GetFacts/blob/master/docs/preview_page_template.png)

# Section data
A section is a portion of a web page that contains articles related to a topic. This tutorial will be focused on the "Collections" section of GitHub's Explore page.

### Locate the elements of the Section in the HTML code

Let's get back to the "Explore source code" tab:
1. Click on the magnifier icon, 
2. Type "Collections" in the search box and hit "Enter" to locate this text in the web page
3. Click on the text of the title (hyperlink)
4. See how the corresponding node is selected in the tree
5. Inspect the suggested XPath Expression for the selection



# References

###### frequently used xpath expressions
* /html/head/title
* /html/head/meta[@name=\"description\"]/@content
* /html/head/link[@rel=\"shortcut icon\"]/@href
* /html/head/link[@rel="icon"]/@href

###### HTML

###### XPath
* https://en.wikipedia.org/wiki/XPath
* https://www.w3schools.com/xml/xpath_intro.asp
* https://msdn.microsoft.com/en-us/library/ms256471%28v=vs.110%29.aspx

###### Regular expressions
* https://en.wikipedia.org/wiki/Regular_expression
* https://msdn.microsoft.com/fr-fr/library/hs600312%28v=vs.110%29.aspx