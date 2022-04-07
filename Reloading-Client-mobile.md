## Mobile Client functions

### Important functions the user sees inside of the app have been marked bold

First we open the app and look at the options we have. Currently we can choose from either:

**1. Bullet Page**

**2. Caliber Page**

**3. Manufacturer Page**

**4. Measurement Page**

Let's open Bullet Page to see what it does, as its the first page we see. Theres options to either:
1. Insert a bullet **(Insert)**
2. Getting all already created bullets **(GetAll)**
3. Getting all created bullets by their diameter **(GetAllByDiameter)**

Let's try Inserting a bullet, as it is the first option we see. inserting the bullet requires you to enter information about the bullet, such as
the name of the manufacturer of the bullet, the bullet's diameter, the bullet's mass and the actual name of the bullet.
 
After we have given the Insert function all the information it needs for example:

Manufacturer: Speer

Diameter: .308 inches

Mass: 150 grain


Now, the bullet has all it needs to create a new bullet. This bullet and its information (manufacturer, etc.) will be added to the list of bullets in the database. After that, by clicking on GetAll, you will be presented with all the bullets and their information you've inserted so far.

If we want to try another page after this, lets say caliber page, as its the next page on the list. We will be presented with a similiar UI and options like in the previous page, we can either:
1. Insert a caliber **(Insert)**
2. Getting all calibers already created calibers **(GetAll)**
3. Getting all created calibers by their diameter **(GetAllByDiameter)**

This page of the app seems to work the exact same way as the previous one, except that inserting a caliber only requires you to insert the diameter, unlike inserting a bullet, which requires a plethora of other information.

### Issues with this:
1. From a user perspective, it can seem useless to insert diameter twice on 2 diffrent pages for basically the same result.

2. The user will most likely open the Bullet Page first, as its first in the list. When users open the page, they might not yet know the contents of
the other pages, and knowing what manufacturer has to do with a bullet, might not seem obvious.

3. The number of pages could be cut down to be more compact and informative. For example, it might be better if Bullet Page has only functions for Bullet, Not for diameters or manufacturers, those should belong on their own pages and not have repetition.
 - Clarification: If Measurement Page has a option to insert a new diameter, there is no need for Caliber Page or for Bullet Page to also insert a new diameter.

4. Only a minor issue since it's a part of the functions of the app, but users cannot use any of the Get functions before they have first inserted something in the app.
