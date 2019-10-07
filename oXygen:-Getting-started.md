# XSLT in oXygen

## Converting MARC to MARCXML

### In Marc Edit

1. Go to **MARC Tools**.
1. Under the **Function List**, choose **MARC=>MARCXML**.
1. If your MARC file is in UTF-8:
    1. Choose **UTF8** from the drop-down list.
    1. Leave both **Translate to MARC-8** and **Translate to UTF-8** unchecked.
1. If your MARC file is in MARC-8:
    1. Choose **MARC-8** from the drop-down list (if not already the default).
    1. Leave **Translate to MARC-8** blank.
    1. Check **Translate to UTF-8** unchecked.
1. Click on the File Folder icon for the **Input File**.
1. Navigate to `~/MARCXML_tutorial/MARC/MARC.mrc`.
1. Click on the File Folder icon for the **Save File**.
1. Navigate to `~/MARCXML_tutorial/XML` and name the file `MARCXML.xml`.

## Create a new project in oXygen

1. Go to **Project/New Project**.
1. In the **Project** pane, right-click on the project `.xpr` file.
1. Choose all of the folders needed for the XSLT project.

Experiment with performing these functions:
* Add/Delete/Rename Project folders
* Change folders/files externally then refresh in the project.
* Rename files

## XML Nodes

Open the XML folder then double click on `MARCXML.xml`.

Referring to the XML Navigation, let’s review the different types of nodes:
* Document node
* Processing node
* Comments node
* Elements node
* Attribute node
* Namespace node
* Text node

Remember that the you can’t see the document node. I think of it as the white background underlying all of the nodes.

Notice the first, processing instructions node.
`<?xml version="1.0" encoding="UTF-8" ?>`

Notice the second node, the root element.

`<marc:record xmlns:marc="http://www.loc.gov/MARC21/slim" xmlns:xsi=http://www.w3.org/2001/XMLSchema-instance`
    `xsi:schemaLocation="http://www.loc.gov/MARC21/slim http://www.loc.gov/standards/marcxml/schema/MARC21slim.xsd">`

In the root element, notice the attributes. These attributes are for the MARC21XML schema. The ones starting with `xmlns:` are Namespace nodes.

Notice the first child element, `<marc:leader>`. The numbers and letters inside that element are the text node.

## Analyzing MARCXML

**Field Count**

_oXygen Generate Documentation_

1. Open `field_count.xsl`.
    1. Notice the `xd:doc` element for oXygen’s Documentation Generator.
1. Go to **Tools/Generate Documentation/XSLT Stylesheet Documentation**
1. `field_count.xsl` should already be the XSL URL. 
    1. If not, then choose it from the pull down menu if it is open in the editor, or click on the folder icon to navigate to the file.
1. In the Output file, add `Field_Count_Doc/` in front of `${cfn}.html` to create a new folder for the documentation files.
1. Leave all of the other defaults.
1. Click **Generate**.
1. The documentation opens in your default browser.
1. To re-access this, open `Field_Count_Doc/field_count.html`

_Configure Transformation Scenario_

Back to the `field_count.xsl`, notice the output method is text.

1. Click on the **MARCXML.xml** tab to select the XML File.
1. Click on the **Configure Transformation Scenario** icon.
1. Click the **New** button.
1. Choose **XML transformation with XSLT**.
1. Rename the scenario Field Count.
1. Leave the XML URL as `${currentFileURL}`.
1. For XSL URL, click the down arrow for the dropdown menu and choose `field_count.xsl`.
1. For the transformer, since this is XSLT 2.0, choose **Saxon-PE 9.6.0.7**.
1. Click the **Output** tab.
1. In the **Save As** field, click on the **Insert Editor Variables** green down arrow. 
1. Choose `${cfn}`.
1. After `${cfn}`, add `_field_count.txt`.
1. Click **Open in Editor**.
1. Unclick XML under **Show in results view as**.
1. Click **Okay**.
1. Click **Apply Associated (1)**.

## Validating the File

1. Click on the **Validation** button (page icon with a red checkmark).
    1. Notice the red bars by the scroll bar and the Errors pane at the bottom.
1. Double-click on the first error message. That brings you to where the error is in the record, `<marc:datafield tag="FMT" ind1=" " ind2=" "/>`.

oXygen can get fussy when the XML is not valid, so these fields have to be deleted. All `marc:datafield`s must have `marc:subfield`s.

## Delete a Field

Sometimes just a simple find/replace will do the trick.

_Find/Replace Method 1_
1. Select the field to delete. `<marc:datafield tag="FMT" ind1=" " ind2=" "/>`
1. Press **Ctrl-F**
1. If not already pre-populated, paste the selection into the **Find** text box.
1. Enter nothing in the **Replace with** text box.
1. Click **Replace All**.
1. Save As `MARCXML_corrected.xml`

1. Keeping `MARCXML_corrected.xml` the selected document, click on the validation button again.
1. Double-click on the first error message.

_Find/Replace Method 2_
1. Select the field to delete. `<marc:datafield tag="OWN" ind1=" " ind2=" "/>`
1. In the **Project** pane, right-click **Find/Replace in Files**
1. Paste the selection into the **Find** text box.
1. Enter nothing in the **Replace with** text box.
1. Click **Find All** to preview what has been found.
1. Click **Replace All**.
Notice that this time, the record has been changed but isn’t “unsaved.” If you want to reverse those changes, use **Undo**.

But what about the empty space where the deleted field used to be? Sometimes you can grab the beginning of the next field as well as the field to delete, but the results of that method isn’t always consistent.

XSLT has a solution for that.

Open `delete_field.xsl`.

Notice `<xsl:strip-space elements="*"/>`. This strips the spaces in-between elements. 

After the **Generic Identity Template**, which copies all of the elements and attributes of the source document, this XSLT contains more than one template, each of which should be run separately. 

Comment out all but the first template section (after the identity template).

1. In the **Project** pane, right-click on `MARCXML.xml`.
1. Go to **Transform/Configure transformation**.
1. Create a new configuration following the same steps as above. Output the result in the XML editor but without saving.

Notice this result auto-validates. Double-click on the first error message.

Just like the `FMT` and `OWN` fields, a `TKR` field without subfields is not valid. But maybe you want to keep the other TKR fields, for example, the ones that are for only your library?

1. Go back to `delete.xsl`.
1. Comment out the first template section and uncomment the second section.
1. In the **Project** pane, right-click on `MARCXML.xml`.
1. Go to **Transform/Configure transformation**.
1. Since you have already configured the transformation, choose **Apply Transformation Scenario**.

Again the result auto-validates. Double-click on the first error message.

This time the errors are in the `<marc:leader>`. Double click on the exclamation point in the red hexagon to see the full message.

`cvc-pattern-valid: Value '01582cam a2200481Ia 45 0' is not facet-valid with respect to pattern '[\d ]{5}[\dA-Za-z ]{1}[\dA-Za-z]{1}[\dA-Za-z ]{3}(2| )(2| )[\d ]{5}[\dA-Za-z ]{3}(4500| )' for type 'leaderDataType'.` 

Does anyone know what that pattern is? That’s right, our old friend Regex!

Let’s take this apart.

`[\d ]{5}` is 5 digits
`[\dA-Za-z ]{1}` is 1 digit or letter or space*
`[\dA-Za-z]{1}` is 1 digit or letter
`[\dA-Za-z ]{3}` is 3 digits or letters or space
`(2| )` is 2 or space
`(2| )` is 2 or space
`[\d ]{5}` is 5 digits
`[\dA-Za-z ]{3}` is 3 digits or letters or space
`(4500| )` is 4500 or space

_(In most flavors of Regex, space is designated by `\s`. In this error message, a space is designated by ` `.)_

Note that the last four digits of the leader is `45 0`, not 4500.

Let’s just do a simple Find/Replace.

1. Click on the red line in the scroll bar to find the next error.
1. We know that a question mark is not a valid value for any attributes in MARCXML, so `"?"`
1. Will be enough to **Find/replace** with `" "`.

No errors!
**Save As** MARCXML_validated.xml.

So, let’s go back to those TKR fields. Let’s say we will be migrating to another system that doesn’t recognize alpha tags, but we still need to retain this information and flip it to a different field.

1. Comment out the second template section and uncomment the third.
1. In the **Project** pane, right-click on `MARCXML_validated.xml`.
1. Go to **Transform/Configure transformation**.
1. Double click to open the **Delete Fields** scenario.
1. Go to the **Output** tab.
1. Save the result as `${cfn}__no-tkr-but-ours.xml`.

Now it is just a simple Find/replace `“TKR”` with `“590”`.

Save the file.

Now that we’ve deleted all the fields that were invalid and keep the information in the `TKR` fields, let’s delete the rest of the fields with alpha tags.

1. Comment out the third template section and uncomment the fourth.
1. In the **Project** pane, right-click on `MARCXML_validated_ no-tkr-but-ours.xml`.
1. Go to **Transform/Configure transformation**.
1. Double click to open the **Delete Fields** scenario.
1. Go to the **Output** tab.
1. Save the result as `${cfn}_no-alpha.xml`.

If it bothers you that the 590 fields formerly known as TKR fields are not in the right order, there’s an XSLT for that.

1. Open `sort-by-attribute.xsl`.
1. Create a new transformation scenario for that.
1. Save the result as `MARCXML_corrected.xml`.

## Add a Field

1. Open `add_field.xsl`.
1. In the **Project** pane, right-click on `MARCXML_corrected.xml`.
1. Go to **Transform/Configure transformation**.
1. Create a new transformation scenario for **Add Field**.
1. In the **Output** tab, leave **Save as** blank and check **Open Editor**.

Comment and uncomment templates sections then run the different transformations.

## Edit a Field

1. Open `edit_field.xsl`.
1. In the **Project** pane, right-click on `MARCXML_corrected.xml`.
1. Go to **Transform/Configure transformation**.
1. Create a new transformation scenario for **Add Field**.
1. Go to the **Output** tab
1. Save the result as `${cfn}_edit1.xml`.

Comment and uncomment templates sections then run the different transformations, renaming the output as _edit1.xml, edit2.xml, etc.