# ITEMS

## Item

### Responsibilities
* Maintains name, value, date, make, model, serial number, description, and comment of a particular item
* Maintains images of the item
* Maintains a list of tags associated with an item
* Validates values for all item fields
* Calling the database manager to update
* Checks if an item is associated with a particular tag

### Collaborators
* ItemList
* AddItemFragment
* ViewItemFragment
* DatabaseManager
* ScanFragment
* TagList
* Tag
* AddTags


## ItemList

### Responsibilities
* Calling the database manager to delete items
* Maintains and displays items
* Allows sorting in ascending or descending order according to Date, Make, Value, Description, and Tag
* Allows filtering according to a specified date range, description keywords, specific makes, and specific tags
* Given a barcode, find the associated item if it exists
* Calculates the total value of all items in the list
* Given a tag, finds all the items that are associated to the tag
* Given a range of selected items (list of indexes) and an list of Tags, apply the tags to the items.

### Collaborators
* Item
* DatabaseManager
* SortingFragment
* FilterFragment
* ScanFragment
* Tag
* AddTags

## AddItem

### Responsibilities
* Takes user input for name, value, date, make, model, description and comment of a particular item.
* Takes image as an input as well.
* Allows user to select tags and associate them to the particular item.
* Automatically gets the serial number after scanning the barcode
* Validates input for name, value and date.
* Allows user to edit the information of an existing item.
* Updates changes made to the database

### Collaborators
* Item
* ItemList
* TagList
* AddTags
* ScanFragment
* DatabaseManager

## ViewItemFragment

### Responsibilities
* Displays name, image, value, date, make, model, description and comment of a particular item.
* Allows user to view tags associated to the item when clicked on the tag button.
* Redirects to the AddItemFragment when clicked on the edit button.

### Collaborators
* AddItemFragment
* Item
* TagList
* AddTags
* DatabaseManager

# TAGS

## Tag

### Responsibilities
* Knows the name of the particular tag
* Calling the database manager to update

### Collaborators
* TagList
* ItemList
* AddTagFragment
* DatabaseManager

## TagList

### Responsibilities
* Calling the database manager to add/edit tags
* Calling the database manager to delete tags.

### Collaborators
* Tag
* DatabaseManager
* Item

## AddTags

### Responsibilities
* Extends TagList Class
* Calling the database manager to add tags
* Calling the database manager to delete a particular tag from all the items' TagLists.

### Collaborators
* TagList
* ItemList
* Tag
* DatabaseManager

# SCANNING

## ScanFragment

### Responsibilities
* Detects a barcode
* Converts the detected barcode into the serial number.

### Collaborators
* AddItemFragment
* ItemList
* Item

# SORTING/FILTERING

## SortFragment

### Responsibilities
* Sorts item list by Date in ascending/descending order
* Sorts item list by Make in ascending/descending order
* Sorts item list by Value in ascending/descending order
* Sorts item list by Description in ascending/descending order
* Sorts item list by Tag in ascending/descending order
* Select whether they want to sort the items in ascending or descending order

### Collaborators
* ItemList
* AddTags
* Item

## FilterFragment

### Responsibilities
* Filters item list by Date
* Filters item list by Make
* Filters item list by Value
* Filters item list by keywords for Description
* Filters item list by Tags

### Collaborators
* ItemList
* AddTags
* Item

# DATABASE

## DatabaseManager

### Responsibilities
* Establish a connection to firestore using the users unique Google id (as a key to access document).
* Maintain item, tag, make objects from the firestore document.
* Add, modify, delete items in firestore.
* Add, modify, delete 'tags' in firestore (including propagating these changes to relevant items).
* Add, modify, delete 'makes' in firestore (including propagating these changes to relevant items).

### Collaborators
* ItemList
* TagsList

# Google Authentication

## SignInActivity

### Responsibilities
* Allows user to automatically sign in to the app using their google account.
* Creates a unique user ID when a user signs in for the first time.
* User will not have to sign in again after the first time.
* After signing in, the user's listview of items appears.

### Collaborators
* UserPreferences
* MainActivity