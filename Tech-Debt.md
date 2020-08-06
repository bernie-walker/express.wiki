- **Duplication in pug and front end JS**

> Problems :- 
> - **_signInPrompt_** is repeated in index page (pug and front end JS)
> - **_profileModal_** is repeated in editor page
> - **save and publish** and **publish** buttons have different IDs in editor page

> Solution :- 
> - Using **_signInPrompt_** in index page and using the same JS file for both
> - Moving profile modal along with sign out confirmation to its own includes
> - Using single ID for both **publish** and **save and publish** button on editor page

- **Normalising duplicate classes in CSS**
> Identified classes and tags so far with minor variations in different pages :-  
> - button 
> - author-name 
> - anchors(should have an underline in blog page and editor)
> - date
> - empty-message
> - meta-section(author or commenter name, date of action, profile avatar)

- **Creating a new model _Story_**
> - Defining **_findPrivate_** and **_findPublic_** methods on _**Stories**_ which return an instance of _**Story**_
> - Moving _**Claps**_, _**Tags**_ to and commenting actions to _**Story**_

- **Modifying image validation**
> moving image validation using _mimetype_ to _**multer**_'s _**filter**_ method and injecting the file extension in req upfront 

- **Changing to different font-family**
> Changing to **Epilogue** font-family and using variants of it in different page

- **Migrating to cloudinary**
> Use cloudinary to store images instead of local fs

- **Refactoring front end JS**
> simplifying functions and removing duplication

- **Using queryBuilder**
> Using _**knex**_ to build queries and run db operations

- **DB migration**
> Migrating to _**PostgressSQL**_

