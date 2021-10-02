 / [Tutorial Examples](Tutorial-Examples) / Extras

-----

[<<< Comment example](Comment-example) - [URI management >>>](URI-management)

 

# Table of Contents

-----

   * [Table of Contents](#Table-of-Contents)

   * [Help](#Help)

   * [Export as node](#Export-as-node)

   * [Jump to Markdown Document and back](#Jump-to-Markdown-Document-and-back)

   * [Save as File](#Save-as-File)

   * [Define base folder path](#Define-base-folder-path)

   * [textBlock parameter](#textBlock-parameter)

   * [Insert 'to be linked' node](#Insert-to-be-linked-node)

   * [Show / hide wiki buttons panel](#Show-/-hide-wiki-buttons-panel)

   * [Patch attributes](#Patch-attributes)

# Help

-----

![FP Icon 019.png](../raw/main/resources/icons/FP%20Icon%20019.png)

* To be used on
   * any MDH node
* Description
   * It displays help information about the desired MDH node type<br>(Not implemented yet)

# Export as node

-----

![FP Icon 018.png](../raw/main/resources/icons/FP%20Icon%20018.png)

* To be used on
   * any MDH node
* Description
   * Creates a sibling node with the **note** information of the selected node but now **as text**, not as formula
* Example: exporting a MDH list
   * ![Extras-ExportToNode.gif](../raw/main/resources/Examples/Extras-ExportToNode.gif)
* Example: exporting a MDH Doc
   * ![Extras-ExportToNode02.gif](../raw/main/resources/Examples/Extras-ExportToNode02.gif)

# Jump to Markdown Document and back

-----

![FP Icon 015.png](../raw/main/resources/icons/FP%20Icon%20015.png)

* To be used on
   * any node
* Description
   * **Jumps** to the **Markdown document.md** node.<br>If clicked again it **jumps back** to the starting node.
* Example
   * ![Extras-Back.gif](../raw/main/resources/Examples/Extras-Back.gif)

# Save as File

-----

![FP Icon 016.png](../raw/main/resources/icons/FP%20Icon%20016.png)

* To be used on
   * a Markdown document node
* Description
   * It saves the note in the node as a Markdown document file in the drive
* Example
   * ![Extras-save.gif](../raw/main/resources/Examples/Extras-save.gif)

# Define base folder path

-----

![FP Icon 017.png](../raw/main/resources/icons/FP%20Icon%20017.png)

* To be used on
   * a MarkdownDocument node or a node in its path to root
* Description
   * It adds some attributes to the selected node where the user can specify a common base folder path so it can calculate relative paths between folders
   * This is useful when working locally on your drive but you know you want to upload the final document to an internet server
   * If there are going to be several MArkdown documents in the same folder, then it's better to use this command on a common parent node in their path to the root node.<br>This way you have to define the common folder just once.
   * When using this command, it will propose a common directory for this branch. This can be edited by the user if needed.
   * The logic of this command to propose a directory can be seen **<br>----<br>--- No wiki page found!! ---<br>----**.
* = edofro.MarkDownHelper.MDH.nestedTaskList(node)

# textBlock parameter

-----

![FP Icon 021.png](../raw/main/resources/icons/FP%20Icon%20021.png)

* To be used on
   * notepanel
* Description
   * This button transforms the **selected text in the notepanel** into a childnode to be used as **parameter** with **textBlocks**
* Example
   * In the following animation you can see how you can use the dialog **button**<br>to **transform the selected text** in the note into a **textBlock parameter**
   * ![textBlockParameterExample.gif](../raw/main/resources/Examples/textBlockParameterExample.gif)

# Insert 'to be linked' node

-----

![FP Icon 020.png](../raw/main/resources/icons/FP%20Icon%20020.png)

* To be used on
   * web link<br>web Image<br>link to local file<br>local image<br>linkToWikipage
* Description
   * Adds a node that can be linked to another node that has an actual link to a file, image or webpage<br>It 'does' nothing, just helps to mantain a visible organization of the map
   * They doesn't add any functionality, but they show in their text the text of the linked node, helping to have a better overview in the map.
   * If,  when inserting a new 'to be linked' node,  a node was selected that is linked (directly or indirectly) with a file or webpage, then the new node gets automatically linked to it.
* Example
   * Please look at the following animation for better understanding.
   * The nodes texts update themself
      * ![Links-toBeLinkedNode.gif](../raw/main/resources/Examples/Links-toBeLinkedNode.gif)

# Show / hide wiki buttons panel

-----

![FP Icon 023.png](../raw/main/resources/icons/FP%20Icon%20023.png)

* Description
   * it shows and hides the bottom panel of the dialog containing the wiki nodes buttons
* Example:
   * ![showHideWikiButtons.gif](../raw/main/resources/Examples/showHideWikiButtons.gif)

# Patch attributes

-----

![FP Icon 022.png](../raw/main/resources/icons/FP%20Icon%20022.png)

* To be used on
   * **Markdown document.md** nodes
   * **ToC** nodes
* Description
   * Adds missing attributes to nodes inserted with previous versions of the MDH add-on
   * Important: this button is visible only if you use the **"rebuild dialog"** command from the menu
* Example
   * ![Patch01.gif](../raw/main/resources/Examples/Patch01.gif)

-----

[<<< Comment example](Comment-example) - [URI management >>>](URI-management)

