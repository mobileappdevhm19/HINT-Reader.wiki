## PRIO 1

### bool setResolution(float dpi)
* **dpi** = resolution of device in dots per inch
* **returns** true if it run successfully
* We will always call this method, when the device resolution changes, e. g. the device rotates, the screensize changes (multitasking)

### bool openFile(HINTfile f)
* **f** = path to HINT file to open
* **returns** true if file opened successfully
* tells the backend to open a HINT file for all following operations (askForPage, getNextPage, et al.)
* will be called when opening a book in the frontend

### bool closeFile()
* **returns** true if file closed successfully
* tells the backend to close the HINT file currently operating on
* will be called when closing a book in the frontend (by going back to the bookshelf view)

### png getPage(int height, int width)
* **height** and **width** of viewport
* **returns** an image (png) of the asked page corresponding to starting point
* called every time we need to display a page

### bool mvFirstPage()
* **returns** true if backend-internal currentPage is successfully set to the first page of the currently open HINT file
* called when opening a HINT file in the front end for the first time, before displaying the page

### bool mvNextPage()
* **returns** true if backend-internal currentPage is successfully set to the following page of the currently open HINT file
* called when swiping to the next page in the frontend

### bool mvPreviousPage()
* **returns** true if backend-internal currentPage is successfully set to the previous page of the currently open HINT file
* called when swiping to the previous page in the frontend

***

## PRIO 2

### uint64_t getCurrentId()
* **returns** ID of the top left element on the current page
* Will be called when we close a book to save our current position.

### uint currentPosition()
* **returns** current position in stream
* Will be called to calculate position in document in lieu of page number.

### uint lastPosition()
* **returns** last position of stream
* Will be called to calculate position in document in lieu of page number (e.g. progression percentage).