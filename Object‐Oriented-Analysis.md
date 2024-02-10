To document initial object-oriented analysis using CRC cards, focusing on the most important anticipated classes, their responsibilities, and collaborators.

| Class: Owner  ||
| ------------- | ------------- |
|Responsibilities | Collaborators|
| Contains all user details - username, list of items and list of tags| Item |
|      | ItemsDatabase|
|      | Tag           |
|      | TagsList  |
|      | Scanner       |
|      | Photographs      |
|      | TakePhoto      |


<div dir="ltr" style="margin-left:0pt;" align="left" id="docs-internal-guid-eeba5659-7fff-bec0-6b6d-8836cec85681">

Class: Item |  
-- | --
Responsibility | Collaborators
Add an item with date, brief description, make, model, serial number, estimated value, and comment | ItemDatabase
Edit the details of the item | Owner
Delete an item | Photographs
  | Scanner
  | Tag
</div>
<div dir="ltr" style="margin-left:0pt;" align="left" id="docs-internal-guid-fcba6faf-7fff-9390-dd69-8bab72cbc72c">

Class: ItemDatabase |  
-- | --
Responsibility | Collaborators
Maintain records of all the items with its details | Item
  | Owner
  | Scanner
  || Photographs
|| Tag

</div>


| Class: Tag | |
|------------|--|
|Responsibilities | Collaborators|
|Contains the description of the tag| Item |
|Connects tags and items by allowing user to label item(s) using tags |Owner|
||ItemDatabase|

| Class: TagsList | |
|-------------------|--|
|Responsibilities | Collaborators|
|Contains all the tags created| Tag |
|Allows sorting and filtering items by tags| Item |
|| ItemsList |
||Owner|

| Class: TakePhoto||
| ---------------------- |--|
| Responsibilities       | Collaborators |
| Take photo from camera | Photographs|
||Owner|


| Class: Photographs||
| ---------------------- |--|
| Responsibilities       | Collaborators |
| Attach photo/s to an item from Gallery. | TakePhoto|
| Attach photo taken from camera to an item using TakePhoto. | Items|
| Delete photo/s from an item. | Owner|
||ItemDatabase|

| Class: Scanner||
| ---------------------- |--|
| Responsibilities       | Collaborators |
| Recognize number from photo and specify serial number of item. | Items|
| Identify project barcode and display item description to User. | Owner|
||ItemDatabase|
