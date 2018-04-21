# Description

Presents the data and enables users to modify it - filtering, adding, deleting, etc.

# Properties

* **template**: Instance of the template class
* **ENTER_KEY**: Integer that references the Enter key
* **ESCAPE_KEY**: Integer that references the Escape key
* **$todoList**: Element object
* **$todoItemCounter**: Element object
* **$clearCompleted**: Element object
* **$main**: Element object
* **$footer**: Element object
* **$toggleAll**: Element object
* **$newTodo**: Element object

# Constructor

**View(template)**: Creates a new View and defines required properties

Parameters

* **{object} template**: Instance of the template class

# Methods

**_removeItem(id)**: Removes a task from the list

Parameters

* **{integer} id**: Id of the item that should be removed

**_clearCompletedButton(completedCount, visible)**: Displays the "Clear completed" link in the footer if any tasks has been marked as completed.

Parameters

* **{integer} completedCount**: Amount of completed tasks
* **{boolean}**: Whether or not to display the button

**_setFilter(currentPage)**: Updates the filters in the footer, highlighting the one currently selected.

Parameters

* **{string} currentPage**: The current location hash

**_elementComplete(id, completed)**: Displays a task as completed

Parameters

* **{integer} id**: Id of the task
* **{boolean} completed**: Whether or not the task is completed