 / [Tutorial Examples](Tutorial-Examples) / wiki panel

-----

[<<< URI management](URI-management) - - >>>

-----

# Table of Contents

   * [Table of Contents](#Table-of-Contents)

   * [Introduction](#Introduction)

   * [Wiki MDH nodes](#Wiki-MDH-nodes)

      * [1. currentLocation](#1-currentLocation)

      * [2. docsInside](#2-docsInside)

      * [3. topDocsList](#3-topDocsList)

      * [4. structuredDocsList](#4-structuredDocsList)

      * [5. linkToWikipage](#5-linkToWikipage)

      * [6. previousAndNext](#6-previousAndNext)

-----

# Introduction

TODO: introduction

While writing this wiki in Github, I needed some of the MDH nodes 
to work a little different and created some new ones: **the wikiNodes**

Using them I could use Freeplane to organize and structure the wiki.

----

The following images are a little outdated, but shows how a Freeplane map translates into a working wiki.

### markdown document structure in the map

As you can see each markdown document node has its own content node, but it has also other markdown document nodes inside itself (marked with the red 'do not enter' icon, so they are not part of their content)

![](https://github.com/EdoFro/Freeplane_MarkdownHelper/raw/main/resources/Wiki/WikiExample%20001.png)

### Sidebar example
#### This is the sidebar markdown document. It has a special node.

![](https://github.com/EdoFro/Freeplane_MarkdownHelper/raw/main/resources/Wiki/WikiExample%20002.png)

#### It builds in the note of the node the navigation structure of the whole wiki.

![](https://github.com/EdoFro/Freeplane_MarkdownHelper/raw/main/resources/Wiki/WikiExample%20003.png)

#### this is how it looks in the github page.

![](https://github.com/EdoFro/Freeplane_MarkdownHelper/raw/main/resources/Wiki/WikiExample%20004.png)

The best part is that if you reorder the map from the first image, or you add new document nodes (or delete some), all this special nodes get automatically updated and  show the updated navigation links in it. 

### other special nodes

#### here you can see other special nodes that builds their content automatically

![](https://github.com/EdoFro/Freeplane_MarkdownHelper/raw/main/resources/Wiki/WikiExample%20007.png)

#### and here you can see how they look like in the wiki

![](https://github.com/EdoFro/Freeplane_MarkdownHelper/raw/main/resources/Wiki/WikiExample%20005.png)

![](https://github.com/EdoFro/Freeplane_MarkdownHelper/raw/main/resources/Wiki/WikiExample%20006.png)

----

In the last two images you can see 5 red circles. They are:

1.  'where are you now' in the structure
2.  previous and next page links
3.  table of content of the page
4.  list of documents '*inside*' this one (in the navigation structure, because as files they are all in the same folder, no folder structure at all)
5.  previous and next page links (again)

All these links get automatically modified if you change your map. You have just to save them again and upload them and its all fine again.

-----

# Wiki MDH nodes

-----

## 1. currentLocation

### 1.1. Description

Node that builds a **'where are you now' in the wiki** structure

You can add two childnodes to it to specify texts to go before and after the node's result. These are showed only if this node builds some content

### 1.2. Example image

image

### 1.3. Result

> ----
> 
>  / [Tutorial Examples](Tutorial-Examples) / wiki panel
> 
> ----

-----

## 2. docsInside

### 2.1. Description

list of documents **'inside' this one**
(in the wiki navigation structure, because as files they are all in the same folder, no folder structure at all)

You can add two childnodes to it to specify texts to go before and after the node's result. These are showed only if this node builds some content

### 2.2. Example image

image

### 2.3. Result

> ----
> 
>  
> 
> ----

-----

## 3. topDocsList

### 3.1. Description

It lists in the note of the node the **top most documents** of the wiki.

If you add an icon, it shows only the MDH doc nodes that have that icon too

### 3.2. Example image

image

### 3.3. Result

> ----
> 
> * [Home](Home)
> * [Tutorial Examples](Tutorial-Examples)
> 
> 
> ----

-----

## 4. structuredDocsList

### 4.1. Description

It builds in the note of the node the **navigation structure** of the whole wiki.

If you add an icon, it shows only the MDH doc nodes that have that icon too

### 4.2. Example image

image

### 4.3. Result

> ----
> 
> * [Home](Home)
>   * [Screenshots](Screenshots)
>   * [Installing and first steps](Installing-and-first-steps)
>   * [Markdown Helper Menu](Markdown-Helper-Menu)
>   * [Markdown Helper Dialog](Markdown-Helper-Dialog)
>     * [Icons panel](Icons-panel)
>     * [MDH Nodes panel](MDH-Nodes-panel)
>     * [Extras panel](Extras-panel)
>     * [Wiki Nodes panel](Wiki-Nodes-panel)
> * [Tutorial Examples](Tutorial-Examples)
>   * [Markdown document](Markdown-document)
>     * [Markdown document modifiers examples](Markdown-document-modifiers-examples)
>   * [MDH nodes](MDH-nodes)
>     * [ToC example](ToC-example)
>     * [Web Link example](Web-Link-example)
>     * [Web Image example](Web-Image-example)
>     * [Link To Local File example](Link-To-Local-File-example)
>     * [Local Image example](Local-Image-example)
>     * [Ways to assign a link](Ways-to-assign-a-link)
>     * [List example](List-example)
>     * [Plain Task List example](Plain-Task-List-example)
>     * [Nested Task List example](Nested-Task-List-example)
>     * [Table example](Table-example)
>     * [Code Block example](Code-Block-example)
>     * [Text Block example](Text-Block-example)
>     * [Comment example](Comment-example)
>   * [Extras](Extras)
>   * [URI management](URI-management)
>   * [wiki panel](wiki-panel)
> 
> 
> ----

-----

## 5. linkToWikipage

### 5.1. Description

Node that builds a link to another page in the wiki

### 5.2. Example image

image

### 5.3. Result

> ----
> 
> [wiki panel](wiki-panel)
> 
> ----

-----

## 6. previousAndNext

### 6.1. Description

**previous** and **next** page links

You can add two childnodes to it to specify texts to go before and after the node's result. These are showed only if this node builds some content

### 6.2. Example image

image

### 6.3. Result

> ----
> 
> [<<< URI management](URI-management) - - >>>
> 
> ----



----

--- No tasks found!! ---

----

-----

[<<< URI management](URI-management) - - >>>

