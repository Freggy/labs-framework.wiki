This article is about using the InventoryMenuLibrary. In this tutorial we want to create this inventory.

![](https://i.imgur.com/zJImanQ.png) 

But with the addition that the glass panes change color every second.

JSON File
--------

```JSON
{
  "class": "de.bergwerklabs.myplugin.MyController ",
  "version": 1,
  "title": "Rüstungen",
  "size": 27,
  "item-row-spans": [
    {
      "start-slot": 0,
      "end-slot": 8,
      "item": {
        "update": "update",
        "on-click": "onClick"
      }
    }
  ]
}
```

In order to create a controller class, the class which should function as the controller has to implement `LabsController`.

```JAVA
public MyController extends LabsController 
```

The `LabsController` should contain all methods that are used in the JSON file. Utilities should not be contained in the class. Now we can add a method which gets called when a certain item is clicked on:


```JAVA
public MyController extends LabsController { 
  public void onItemClick(List<Object> params) {  
    e.getWhoClicked().sendMessage("You clicked on an item!");  
  } 
}
```

As you can see the parameter is `List<Object` which contains
* `List<String>` (list index 0)
* `InventoryItem` (list index 1)
* `InventoryClickEvent` (list index 2)

**Note**: All methods referenced in the JSON file have to be `public`, otherwise an exception is thrown. Let's add the update method (NOTE: The update method has to return an `ItemStack` object.)

```JAVA
public MyController extends LabsController { 
  private int counter = 0;
 
  public void onItemClick(List<Object> params) {  
    e.getWhoClicked().sendMessage("You clicked on an item!");  
  }
 
  public ItemStack update() {        
    counter ++;        
    if (counter % 2 == 0) {   
      counter = 0;            
      return new ItemStackBuilder(Material.STAINED_GLASS_PANE).setData((byte)5).create();        
    } else {   
      return new ItemStackBuilder(Material.STAINED_GLASS_PANE).setData((byte)6).create();  
    }
  }
} 
```
That's it. This is all you have to do to create an inventory like this.



