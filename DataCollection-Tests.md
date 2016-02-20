# Adding data values returns a unique handle for each entry.
# Expands in size to accommodate requests.
# Asking for a string's handle correctly returns the right handle.
# Asking for the handle of a string that has not been added returns a -1.
# Adding an item copies data from the supplied entity without modifying it.
# Attempting to add a second entry using an already used string throws an appropriate exception.
# HasKey function correctly returns whether or not an item has been added with the supplied string.
# Asking for data with an invalid handle throws an appropriate exception.