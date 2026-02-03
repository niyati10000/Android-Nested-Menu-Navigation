# 📱 Android Nested Menus & Navigation


A comprehensive example of how to manage the **Android App Bar** (Toolbar). This project demonstrates how to create complex, hierarchical menus and how to link menu items to system functions like the Camera.

## Project Overview

Most beginner apps have a simple "Settings" button. This project goes further by implementing **Sub-menus**. It simulates an electronics store inventory where categories (Mobiles, Laptops) expand into specific product models.

Additionally, it integrates with the Android OS to launch the system camera directly from the toolbar.

##  Key Features

* **Basic Activity Structure:** Uses `CoordinatorLayout`, `FloatingActionButton` (FAB), and `NavHostFragment`.
* **Action Bar Icons:** Shows how to force an item (Camera) to appear as an icon using `app:showAsAction="ifRoom"`.
* **Nested Menus:** Demonstrates how to put a `<menu>` inside an `<item>` to create dropdown lists.
* **System Intents:** Uses `MediaStore.INTENT_ACTION_STILL_IMAGE_CAMERA_SECURE` to open the device camera.

##  Menu Hierarchy

The menu logic in `menu_main.xml` is structured like this:

* ** Camera** (Icon) -> *Opens System Camera*
* **⋮ Options (Three Dots)**
    * **Mobile** (Click to expand)
        * iPhone 10
        * iPhone 11
        * iPhone 12
    * **Laptop** (Click to expand)
        * Dell
        * Mac
        * Asus
    * **Powerbank**

### Handling the Camera Intent
This code snippet shows how to switch from your app to the phone's camera app when the user clicks the icon.

```java
@Override
public boolean onOptionsItemSelected(MenuItem item) {
    int id = item.getItemId();

    // If the Camera icon is clicked
    if (id == R.id.c1) {
        // Create an intent to capture an image
        Intent intent = new Intent(MediaStore.INTENT_ACTION_STILL_IMAGE_CAMERA_SECURE);
        return true; // Return true to indicate the click was handled
    }
    
    // ... handle other clicks
}
