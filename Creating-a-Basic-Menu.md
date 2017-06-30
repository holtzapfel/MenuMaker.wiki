# GUIDE: Creating a Basic Menu
Follow the steps below to create a simple, single-paged menu.

**Important:** _If you have not yet installed MenuMaker in your app, follow the steps on the [Installation Instructions](https://github.com/holtzapfel/MenuMaker/wiki/Installation-Instructions) wiki page._
## Step 1: Determine the menu's structure
The basic premise of MenuMaker is to create Pages containing menu items.  All items involved, including Pages, should have an associated unique **int** ID.  When creating a new menu, I like to start off by defining each ID so that I can visualize the menu's structure.  For this basic menu, we will create one page that will contain three items.
```java
public class BasicMenuActivity extends MMActivity {

    // Unique IDs to associate with pages and menu items
    private static final int PAGE_MAIN = 100;
    private static final int ID_LINK1 = 101;
    private static final int ID_LINK2 = 102;
    private static final int ID_LINK3 = 103;

...

}
```
## Step 2: Create and return a MMMenu object
```java
@Override
public MMMenu onRequestMenu() {
    // Your MMMenu object is requested periodically during the activity
    // If you wish for your menu to be dynamic, only allow it to be create once!
    if (mMenu == null){
        mMenu = buildMenu();
    }
    return mMenu;
}
```
## Step 3: Create a function that builds a MMMenu object
```java
private MMMenu buildMenu(){
    // Create a menu item
    BodyMenuItem itemLink1 = new BodyMenuItem(ID_LINK1)
            .withTitle("Link 1")
            .withDescription("This is a description for Link 1");

    // Create a Page
    MMPage pageMain = new MMPageBuilder(PAGE_MAIN)
            .withPageTitle("My Links")
            .withMenuItems( // Items can be created as objects and inserted or created inline
                    itemLink1,
                    new BodyMenuItem(ID_LINK2).withTitle("Link 2").withDescription("This is a description for Link 2"),
                    new BodyMenuItem(ID_LINK3).withTitle("Link 3").withDescription("This is a description for Link 3")
            )
            .build();

    // Compile all pages into MMMenuBuilder and then build()
    // Only one page is used in this example
    return new MMMenuBuilder(this, R.id.basic_menu_frame)   // Layout ID must reference to a FrameLayout
            .withPages(pageMain)                            // Include created pages
            .withInitialPageID(PAGE_MAIN)                   // Needed more for menus with multiple pages
            .build();                                       // build() prepares and creates MMMenu object
}
```
## Step 4: Determine actions when an item is clicked
```java
@Override
public void onBodyItemClick(BodyMenuItem bodyItem) {
    // Determine which item was clicked by filtering by ID
    switch (bodyItem.getID()){
        case ID_LINK1:
            // TODO perform click action
            Toast.makeText(this, bodyItem.getTitle(), Toast.LENGTH_SHORT).show();
            break;
        case ID_LINK2:
            // TODO perform click action
            Toast.makeText(this, bodyItem.getTitle(), Toast.LENGTH_SHORT).show();
            break;
        case ID_LINK3:
            // TODO perform click action
            Toast.makeText(this, bodyItem.getTitle(), Toast.LENGTH_SHORT).show();
            break;
    }
}
```
Congratulations!  You have successfully created a basic MM Menu!