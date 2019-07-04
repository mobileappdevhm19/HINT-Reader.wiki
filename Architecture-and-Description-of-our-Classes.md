The following description is referred to the openGL branch, that hopefully will be integrated in the master.

![Overall architecture](https://github.com/mobileappdevhm19/HINT-Reader/blob/gh-pages/wiki/architecture1.png)
![](https://github.com/mobileappdevhm19/HINT-Reader/blob/gh-pages/wiki/architecture2.png)

### Database
Currently the database that manages the BookShelfView open a json file that is stored in the assets folder and from there it reads all the stored books. The database has only one static instance so if someone update it, then it has to be update to a new version, otherwise a smartphone that already has the instance of the database won't be updated.

### BookCard
The BookCard class produces the thumbnails for the BookShelfView; the thumbnails basically are made by a picture that shows info about the respective book and works as button (this button redirect to the BookView). Currently the BookCard receives a path as input and this path define the picture to use as cover of the book. The picture is taken from the assets folder. In future this picture should be given by the backend.

### BookView
The BookView class is simple, it is a scaffold with the body completely used by the widget produced by the backend and displayed through openGL. Here there also is another widget created by us: the progress bar (currently it doesn't really show the progress on the book, since that only one page is shown).