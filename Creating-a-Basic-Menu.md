# GUIDE: Creating a Basic Menu
Follow the steps below to create a simple, single-paged menu.

**Important:** _If you have not yet installed MenuMaker in your app, follow the steps on the Instructions wiki page._
## Step 1: Determine the menu's structure
The basic premise of MenuMaker is to create Pages containing menu items.  All items involved, including Pages, should have an associated unique **int** ID.  When creating a new menu, I like to start off by defining each ID so that I can visualize the menu's structure.  For this basic menu, we will create one page that will contain three items.
```java
public class SimpleMenuActivity extends MMActivity{

private static final int PAGE_MAIN = 100;
private static final int ID_ITEM1 = 101;
private static final int ID_ITEM2 = 102;
private static final int ID_ITEM3 = 103;

...

}
```
## Step 2: Create and return a M