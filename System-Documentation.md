# Overview

The application is developed in a MVC (Model-View-Controller) pattern where the:

* **[Model](Model)**: Handles data storage - queries (reads) and mutations (edits).
* **View**: Presents the data and enables users to modify it - filtering, adding, deleting, etc.
* **Controller**: Handles requests coming from the View - the user interacts with the view, which will trigger an event that the Controller reacts to.

