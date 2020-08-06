- **Duplication in pug and front end JS**

> Problems :- 
> - **signInPrompt** is repeated in index page _(pug and front end JS)_
> - **profileModal** is repeated in editor page
> - **save and publish** and **publish** buttons have different IDs in editor page _(only one is used depending on which story is being edited)_

> Solution :- 
> - Using **signInPrompt** in index page and using the same JS file for both
> - Moving profile modal along with sign out confirmation to its own includes
> - Using single ID for both **publish** and **save and publish** button on editor page

- **Normalising duplicate classes in CSS**
> Identified classes and tags so far with minor variations in different pages :-  
> - button 
> - author-name 
> - anchors _(should have an underline in blog page and editor)_
> - date
> - empty-message
> - meta-section _(author or commenter name, date of action, profile avatar)_

- **Creating a new model Story**
> - Defining **findPrivate** and **findPublic** methods on **Stories** which return an instance of **Story**
> - Moving **Claps**, **Tags** to and commenting actions to **Story**

- **Modifying image validation**
> moving image validation using _mimetype_ to **multer**'s **filter** method and injecting the file extension in req upfront 

- **Changing to different font-family**
> Changing to **Epilogue** font-family and using variants of it in different page

- **Migrating to cloudinary**
> Use **cloudinary** to store images instead of local fs

- **Refactoring front end JS**
> simplifying functions and removing duplication

- **Using queryBuilder**
> Using **knex** to build queries and run db operations

- **DB migration**
> Migrating to **PostgressSQL**

