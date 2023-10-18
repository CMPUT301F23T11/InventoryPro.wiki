# ITEMS

## Item

### Responsibilities
* Maintains name, value, date, make, model, serial number, description, and comment of a particular item
* Maintains images of the item
* Maintains a list of tags associated with an item
* Validates values for all item fields
* Calling the database manager to update

### Collaborators
* ItemList
* AddItemFragment
* ViewItemFragment
* DatabaseManager
* ScanFragment


## ItemList

### Responsibilities
* Calling the database manager to delete items
* Maintains and displays items
* Allows sorting in ascending or descending order according to Date, Make, Value, Description, and Tag
* Allows filtering according to a specified date range, description keywords, specific makes, and specific tags
* Given a barcode, find the associated item if it exists
* Calculates the total value of all items in the list

### Collaborators
* Item
* DatabaseManager
* SortingFragment
* FilterFragment
* ScanFragment