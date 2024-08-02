_``Essentials.Core.Databases`` namespace is needed for this._  
  
Databases allows you to organize and manage all of your scriptable objects in one place.
<img width="843" alt="Screenshot 2024-08-02 at 13 36 08" src="https://github.com/user-attachments/assets/3971a5e9-f140-4231-bc53-88dd1b15ff56">

## Creating a Database Item
Before creating a database, we first need to create a database item that will be used to populate the database itself. Creating a database item is like creating a scriptable object, but it derives from the ``DatabaseItem`` class instead of the ``ScriptableObject`` one. In this example, we are creating a database item with two properties: name and description.

```cs
using Essentials.Core.Databases;

public class MyItem : DatabaseItem
{
    public string name;
    public string description;
}
```
_Every database item has an ID property created by default. This ID property is to help you uniquely identify a database item._

## Creating a Database
Now that we have a database item created and ready to go, we can move on to creating the database itself. To create a database, we need to create an empty class that derives from ``DatabaseObject`` along with the ``Database`` attribute that accepts the type of the database item that we want to have in our database. We also need to be able to create it from the asset menu and that's where the [``CreateAssetMenu``](https://docs.unity3d.com/ScriptReference/CreateAssetMenuAttribute.html) attribute comes in.

```cs
using UnityEngine;
using Essentials.Core.Databases;

[Database(typeof(MyItem))]
[CreateAssetMenu(fileName = "My Database", menuName = "Databases/My Database", order = 1)]
public class MyDatabase : DatabaseObject { }
```

Now we should be able to see and create the database in our Project window.  
  
<img width="398" alt="image" src="https://github.com/user-attachments/assets/367d2f8f-a6df-45a1-9e26-6af39a8b9257">

## Working with the Database
Now that we have the database created, it's time to go and open it. We can do so by double clicking on the database or by clicking on the **Open Database** button in the inspector when the database is selected. Upon opening the database for the first time, it will look something like this. A blank database that has got nothing in it. And that's because we need to create an item.  
<img width="843" alt="image" src="https://github.com/user-attachments/assets/be701fe0-e183-4a37-ba01-24c19123074d">

## Creating an Item in the Database
To create an item in the database, click on the **New Item** button _(by default)_ in the upper right corner of the database.  
<img width="843" alt="Untitled" src="https://github.com/user-attachments/assets/1a2b6a4c-96e5-476e-ab57-dcc94d079ada">  
Upon doing so, a new window will appear, asking for the item's name. Choose whatever name suits your newly created item best and hit **Create**.  
<img width="412" alt="Screenshot 2024-08-02 at 14 03 37" src="https://github.com/user-attachments/assets/326e1073-8e12-486e-a884-b98760367788">  
The item now appears in the database and when clicking on it, it will display all of its properties that we have defined earlier. Notice that we have not defined an **ID** property and that's because the ID property is added by default to every database item. It's also automatically generated and filled out from the item's name.  
<img width="843" alt="image" src="https://github.com/user-attachments/assets/7b148749-0573-4e69-bccc-c31eee4a95f6">

## Renaming an Item in the Database
Renaming an item in the database can be done by right clicking on an item and choosing **Rename \<Item Name\>**. Upon doing so, a new window will appear asking for a new name.  
<img width="262" alt="image" src="https://github.com/user-attachments/assets/e422dbda-e745-4e8e-9411-6a1c23e812cb">

## Deleting an Item in the Database
Deleting an item can be done by selecting an item and clicking on the **Delete Item** button in the upper right corner of the database. It can also be done by right clicking an item and choosing **Delete \<Item Name\>**.  
<img width="843" alt="Untitled" src="https://github.com/user-attachments/assets/00a54e10-23f4-4f08-a1df-48d75935e36d">
