# HINT Reader Design

_"Don't make me remember the state, let me see the state."_

## Book View
* Scale text content to Viewport size
* Increase and decrease font size
* Respond to device orientation changes
* Swipe to move between pages (reading orientation left to right)
* Current position in document is displayed in a horizontal scroll bar at the page bottom. Calculated page numbers (depending on screen size, font size, etc) are displayed for reference
* When opening a document, automatically open the last viewed page (paragraph). If the document has not been opened before, open the first page
* Ability to add sticky notes to a scrollable list in the margin. Sticky notes attach to a paragraph and can have a unique colour and text label
* Dark Mode (white-on-black) for night-time reading
* Zooming with fingers?
* Tappable ToC with links?
* "See fig. A" as tappable PopOver?

## Bookshelf View
* CollectionView of thumbnail images, title and other, one per document
* Thumbnail displays the last page opened
* Most recently opened books in the first row of the CollectionView
* The complete list of books (thumbnails) sorted alphabetically starting in the second row of the CollectionView
* Ability to add books into piles
* Ability to filter by category
* Ability to load books files from the file system

## Backend Requests
* Paragraphs need to have a unique identifier so we can attach sticky notes to them and remember which paragraph was last viewed.