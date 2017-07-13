# GUIDE: Creating a Basic Menu
Follow the steps below to create a simple, single-paged menu.

**Important:** _If you have not yet installed MenuMaker in your app, follow the steps on the [Installation Instructions](https://github.com/holtzapfel/MenuMaker/wiki/Installation-Instructions) wiki page._
## Step 1: Determine the menu's structure
The basic premise of MenuMaker is to create Pages containing menu items.  All items involved, including Pages, should have an associated unique **int** ID.  When creating a new menu, I like to start off by defining each ID so that I can visualize the menu's structure.  For this basic menu, we will create one page that will contain three items.
```java
/**
 * A very basic menu
 */
public class BasicMenuActivity extends MMActivity {

    /**
     * While creating static final int variables is not required, handling click listeners is
     * significantly easier and you will likely run into less issues
     */
    private static final int PAGE_MAIN = 100;
    private static final int ID_LINK1 = 101;
    private static final int ID_LINK2 = 102;
    private static final int ID_LINK3 = 103;

    private MMMenu mMenu;

...

}
```
## Step 2: Create and return a MMMenu object
An MMMenu object is needed to control your menu.
```java
/**
 * This is periodically called by MMActivity and MMFragment to ensure an updated MMMenu is used
 * Add a statement like this...
 *
 * if (mMenu == null){
 *     // build and store menu
 * }
 *
 * ...so that the menu can be dynamic.  If mMenu is always recreated, user inputted info will
 * likely be reverted
 *
 * NOTE: This function is not called until startMenu() is called.
 */
@Override
public MMMenu onRequestMenu() {
    if (mMenu == null){
        mMenu = buildMenu();
    }
    return mMenu;
}
```
## Step 3: Create a function that builds a MMMenu object
```java
/**
 * A function that builds and returns a new MMMenu
 */
private MMMenu buildMenu(){
    // Create a menu item
    BodyMenuItem itemLink1 = new BodyMenuItem(ID_LINK1)
            .withTitle("Link 1")
            .withDescription("This is a description for Link 1");

    // Create a Page
    MMPage pageMain = new MMPageBuilder(PAGE_MAIN)
            .withPageTitle("Basic Menu")
            .withMenuItems( // Items can be created as objects and inserted or created inline
                    itemLink1,
                    new BodyMenuItem(ID_LINK2).withTitle("Link 2").withDescription("This is a description for Link 2"),
                    new BodyMenuItem(ID_LINK3).withTitle("Link 3").withDescription("This is a description for Link 3")
            )
            .build();

    // Compile all pages into MMMenuBuilder and then build()
    // Only one page is used in this example
    return new MMMenuBuilder(BasicMenuActivity.this)
            .withFrameLayout(R.id.frame)                        // FrameLayout to display menu
            .withPages(pageMain)                                // Insert created pages
            .withInitialPageID(PAGE_MAIN)                       // Sets page to be displayed first
            .withOnMenuItemClickListener(buildClickListener())  // Insert click listener
            .build();                                           // Prepares and creates MMMenu object
}
```
I like to create separate functions for some of the MMMenuBuilder components.
### Create a function that returns a MMMenu.OnMenuItemClickListener
```java
private MMMenu.OnMenuItemClickListener buildClickListener(){
    return new MMMenu.OnMenuItemClickListener() {
        @Override
        public void onBodyItemClick(BodyMenuItem bodyMenuItem) {
            switch (bodyMenuItem.getID()){
                case ID_LINK1:
                    // TODO perform click action
                    Toast.makeText(BasicMenuActivity.this, bodyMenuItem.getTitle(), Toast.LENGTH_SHORT).show();
                    break;
                case ID_LINK2:
                    // TODO perform click action
                    Toast.makeText(BasicMenuActivity.this, bodyMenuItem.getTitle(), Toast.LENGTH_SHORT).show();
                    break;
                case ID_LINK3:
                    // TODO perform click action
                    Toast.makeText(BasicMenuActivity.this, bodyMenuItem.getTitle(), Toast.LENGTH_SHORT).show();
                    break;
            }
        }

        @Override
        public void onHeaderItemClick(HeaderMenuItem headerMenuItem) {

        }
    };
}
```
Enjoy your MM Menu!