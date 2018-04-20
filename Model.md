# Description

Handles data for the application - create, read, update, and delete operations.

## Constructor

**Model(storage)**: Creates a new Model instance and hooks up the storage

Parameters

* **{object} storage**: A reference to the client side storage class

## Properties

* **storage**: Reference to the storage class instance 

## Methods

### Create

Creates a new to-do model and saves it to storage

* **Example**: create(title, callback)
* **Parameters**:
  * {string} title: Title of the new to-do
  * {function} callback: A callback that will fire once the to-do has been created and added to storage

**read(query, callback)**: Finds and returns a model in storage. If no query is given it'll simply return everything. If you pass in a string or number it'll look that up as the ID of the model to find. Lastly, you can pass it an object to match against.
* ****:
* ****:
* ****:
* ****:
* ****:
* ****: