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


## ItemList

### Responsibilities
* Calling the database manager to delete items
* Maintains and displays items
* Allows sorting in ascending or descending order according to Date, Make, Value, Description, and Tag
* Allows filtering according to a specified date range, description keywords, specific makes, and specific tags
* Given a barcode, find the associated item if it exists
* Calculates the total value of all items in the list
* Given a tag, finds all the items that are associated to the tag

### Collaborators
* Item
* DatabaseManager
* SortingFragment
* FilterFragment
* ScanFragment
* Tag
* TagList

# TAGS

## Tag

### Responsibilities
* Knows the name of the particular tag
* Maintains a list of items that are associated to the particular tag
* Calling the database manager to update

### Collaborators
* TagList
* ItemList
* AddTagFragment
* Database Manager

## TagList

### Responsibilities
* Calling the database manager 