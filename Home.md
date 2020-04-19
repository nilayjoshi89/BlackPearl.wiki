# About repository
This repo was created to put different basic WPF Custom-control/User-controls under same roof. These controls solve basic and frequently faced issue by developers. As of now, this repo contains one user-control **MultiSelectCombobox**. In future, I'm planning to add more.
***
# MultiSelectCombobox
WPF has ListBox control which lets user select more than one item. However, ListBox control UI doesn't have in-built support for searching/filtering. Developers have to do work around to provision one. Moreover, lot of mouse interaction is required. Yes, you may be able to do all completely using keyboard. On the other hand, Combobox has a very good UI which supports Searching and filtering. However, it doesn't support multiple selection.

What if we can combine behavior of ListBox and goodness of Combobox UI? MultiSelectCombobox exactly does the same thing. It provides functionality of searching/filtering with multiple selection. MultiSelectCombobox tries to mimic UI behavior of ComboBox.
***
## Feature
* In built support for searching and filtering
* Extensible to support custom searching and filtering for Complex type
* Ability to add item which is not part of source collection (through LookUpContract for complex types)
* Easy to use!

![](https://github.com/nilayjoshi89/BlackPearl/blob/master/Docs/0_App.png)
***



## Design
MultiSelectCombobox is composed of RichTextBox, Popup and ListBox. Text entered in RichTextBox is monitored and manipulated. If it finds suitable item from source collection, it will replace entered text selected item. Selected item is shown as TextBlock - Inline UI element. On key press, popup box will show up and display items matching search criteria. If there is no item in collection matching search criteria, it won't show up.

### Dependency Properties
Control is designed to expose minimal properties which are required to make it work. 

**1. ItemSource (IEnumerable)** - Source collection should be bound to this property. It support collection of as simple type as string to complex type/entities.

**2. SelectedItems (IList)** - This property will provide collection of items selected by user.

**3. ItemSeparator (char)** - default value is ';'. In control, items are separated with ItemSeparator char. This is important if items contain spaces. Separator should be chosen carefully. Moreover, to indicate end of item while entering or forcing control to create new item based on current entered text, this character it used. Support for creation of new item is discussed later in this document.

**4. DisplayMemberPath (string)** - If ItemSource collection is of complex type, developer may need to override ToString() method of type or else can define DisplayMemberPath property. Default value is string.Empty.

**5. SelectedItemTextBlockStyle (Style)** - SelectedItems are shown as Inline element of TextBlocks in RichTextBox document. If you want to change default style of selected item TextBlocks, you can assign new Style to this property.

**6. LookUpContract (ILookUpContract)** - This property is used to customize searching/filtering behavior of the control. Control provides default implementation which works for most users. However, in case of Complex type and/or custom behavior, user can provide implementation and change control behavior.

### Explaining LookUpContract (ILookUpContract)

Default search/filtering work on string.StartsWith & string.Equals respectively. For any given item, if DisplayMemberPath is not set, item.ToString() value is sent to filtering mechanism. If DisplayMemberPath is provided, path value is fetched through item reflection and sent to filter mechanism. This works for most of the user.

However, if user needs customize these setting/filtering mechanism, he/she can provide implementation of this interface and bind to LookUpContract property. Control will respect newly bound implementation.

**ILookUpContract.cs**

`public interface ILookUpContract`

`{`

	`/// Whether contract supports creation of new object from user entered text`
	
	`bool SupportsNewObjectCreation { get; }`
	
	`/// Method to check if item matches searchString`
            
	`bool IsItemMatchingSearchString(object sender, object item, string searchString);`
            
	`/// Checks if item matches searchString or not`
            
	`bool IsItemEqualToString(object sender, object item, string seachString);`
            
	`/// Creates object from provided string`
            
	`/// This method need to be implemented only when SupportsNewObjectCreation is set to true`
            
	`object CreateObject(object sender, string searchString);`

`}`