 / [Tutorial Examples](Tutorial-Examples) / [Markdown document](Markdown-document) / Markdown document modifiers examples

-----

[<<< Markdown document](Markdown-document) - [MDH nodes >>>](MDH-nodes)

 

Modifiers are icons or attributes that change the logic the Markdown Document node uses to build the markdown document in the node's note.

# Table of contents

-----

   * [Table of contents](#Table-of-contents)

   * [Icons](#Icons)

      * [1. 'Leaf' icon](#1-Leaf-icon)

      * [2. 'no entry' icon](#2-no-entry-icon)

      * [3. 'see-no-evil monkey' icon](#3-see-no-evil-monkey-icon)

   * [Attributes](#Attributes)

      * [1. headersToUnderline](#1-headersToUnderline)

      * [2. lineOverHeader](#2-lineOverHeader)

      * [3. hideFolded](#3-hideFolded)

      * [4. Headers numbering](#4-Headers-numbering)

         * [4.1. headerNumbering](#41-headerNumbering)

         * [4.2. topHeadersNumbered](#42-topHeadersNumbered)

         * [4.3. topHeaderStartingNumber](#43-topHeaderStartingNumber)

         * [4.4. example](#44-example)

      * [5. fileLinksRelative](#5-fileLinksRelative)

      * [6. ignoreHeaderDetails](#6-ignoreHeaderDetails)

      * [7. ignoreHeaderNotes](#7-ignoreHeaderNotes)

      * [8. ignoreLeafDetails](#8-ignoreLeafDetails)

      * [9. ignoreHeaderImageObjects](#9-ignoreHeaderImageObjects)

-----

# Icons

-----

Following icons can be used in the nodes of the branch to indicate to the Markdown Document node that those node must be interpreted in an special way.

## 1. 'Leaf' icon

-----

![FP Icon 004.png](../raw/main/resources/icons/FP%20Icon%20004.png)

This 'leaf' icon indicates that the node must be treaten as a leaf node by the Markdown Document node. That means that its children won't be considered: they are invisible for the logic when building the markdown document.
This way you can add extra information in any branch that is useful to you but won't be shown in the document.
You can have a node that use a formula to get some result from its descendants and show only this result, but have the posibility to have the information you used to get this result right there and modify it if needed. The Freeplane mindmapping way.

![MDDoc 02.gif](../raw/main/resources/Examples/MDDoc%2002.gif)

## 2. 'no entry' icon

-----

![FP Icon 005.png](../raw/main/resources/icons/FP%20Icon%20005.png)

The 'no entry' icon indicates that the node and all its desendants must be totally ignored by the Markdown Document node. They are invisible when building the markdown document.
This way you can add extra information that you don't need to be shown in the document.

![MDDoc 03.gif](../raw/main/resources/Examples/MDDoc%2003.gif)

## 3. 'see-no-evil monkey' icon

-----

![FP Icon 006.png](../raw/main/resources/icons/FP%20Icon%20006.png)

The 'see-no-evil monkey' icon indicates that the content of the node must be ignored by the Markdown Document node, but only this node, not its descendants. They stay visible for the Markdown Document node when building the markdown document.
This may help when you want to create some groups in the nodes tree, but you don't want that this affects the document structure.

![MDDoc 04.gif](../raw/main/resources/Examples/MDDoc%2004.gif)

----

# Attributes

-----

The **"Markdown Document.md" node** has the following attributes that can be used to get different results when building the markdown document in the node's note.

![markdownDocument example 003.png](../raw/main/resources/Examples/markdownDocument%20example%20003.png)

It is good to know that if you have a markdown document inside another one, the logic uses the attributes values from the parent.

## 1. headersToUnderline

-----

This Attribute indicates if the builder must add an extra line under the headers. The value indicates how many header's levels must be underlined. 0 indicates no underlining.

![MDDoc 05.gif](../raw/main/resources/Examples/MDDoc%2005.gif)

## 2. lineOverHeader

-----

If 'true' the extra line goes over the Headers, not under them

![lineOverHeader.gif](../raw/main/resources/Examples/lineOverHeader.gif)

## 3. hideFolded

-----

This attribute indicates if nodes that are folded must be ignored by the Markdown document builder or not.
This works the same way as adding the 'no entry' icon to those nodes.

![MDDoc 06.gif](../raw/main/resources/Examples/MDDoc%2006.gif)

## 4. Headers numbering

-----

### 4.1. headerNumbering

This attribute indicates if the headers must be numbered or not

### 4.2. topHeadersNumbered

This attribute indicates if the top header level must be included in the headers numbering or not.

### 4.3. topHeaderStartingNumber

This attribute indicates the starting number for the headers numbering.
This can be useful if you have separate documents for each chapter of a bigger book, for example.

### 4.4. example

![MDDoc 07.gif](../raw/main/resources/Examples/MDDoc%2007.gif)

## 5. fileLinksRelative

-----

This attribute indicates if the ***links MDH nodes'** must translate the URIs as relative or absolute ones.
This is helpful to view the images or link the files if working in your own computer, but be able to export it to web location or other computer and continue working.

= edofro.MarkDownHelper.MDH.plainTaskList(node)

!

----

--- No file found!! ---

----

## 6. ignoreHeaderDetails

-----

Indicates if the Markdown document should ignore the details text from headers. If 'true' you can use them to add your own notes that won't appear in the markdown document

* Ignoring the headers details
   * ![ignoreHeaderDetails 001.png](../raw/main/resources/Examples/ignoreHeaderDetails%20001.png)
* Including the headers details
   * ![ignoreHeaderDetails 002.png](../raw/main/resources/Examples/ignoreHeaderDetails%20002.png)

## 7. ignoreHeaderNotes

-----

Indicates if the Markdown document should ignore the text in the Notes from header nodes. If 'true' you can use them to add your own notes that won't appear in the markdown document

* Ignoring the headers notes
   * ![ignoreHeaderNotes 001.png](../raw/main/resources/Examples/ignoreHeaderNotes%20001.png)
* Including the headers notes
   * ![ignoreHeaderNotes 002.png](../raw/main/resources/Examples/ignoreHeaderNotes%20002.png)

## 8. ignoreLeafDetails

-----

Indicates if the Markdown document should ignore the details text from leaf nodes. If 'true' you can use them to add your own notes in the deatils that won't appear in the markdown document

* Ignoring the leafs details
   * ![ignoreLeafDetails 002.png](../raw/main/resources/Examples/ignoreLeafDetails%20002.png)
* Including the leafs details
   * ![ignoreLeafDetails 001.png](../raw/main/resources/Examples/ignoreLeafDetails%20001.png)

## 9. ignoreHeaderImageObjects

-----

Indicates if the Markdown document should ignore the images embeded in header nodes. If 'true' they won't appear in the markdown document directly. You should use the 'local image' node for the image to be included in the document then.

* Ignore header images
   * ![ignoreHeaderImageObjects true.png](../raw/main/resources/Examples/ignoreHeaderImageObjects%20true.png)
* Include header images
   * ![ignoreHeaderImageObjects false.png](../raw/main/resources/Examples/ignoreHeaderImageObjects%20false.png)

-----

[<<< Markdown document](Markdown-document) - [MDH nodes >>>](MDH-nodes)

