The **Mapping** tab defines how **entities** and their **properties** are mapped between the two databases you want to compare.

## Default Keys
The **Default** Keys panel is for setting up default key fields of the node types and relationship types.

In the given model, every node type has a **`"uuid"`** field, serving as the identifier. Instead of specifying keys for each node type individually, you can establish a default key field in the **Default Keys** panel.

## Exclude Labels

The **Exclude Label** panel is for ignoring labels for mapping and comparison. When a label is excluded is it not used to differentiate one entity (type) from another.
&nbsp;

> 📝 **Note:** Labels are case-sensitive.

In the text field, enter the label name you wish to exclude. You can use a wildcard (*) to exclude multiple labels at once. See using [wildcards](./Labels#using-wildcards-).

Default labels such as _Bloom_Perspective_, _FunctionalId_ and _RefractorVersion_ are set initially for **Neo4j** and **Blueprint41** and can be removed from the list if not needed.

To learn more about excluding labels, see [Labels](./Labels).

## Entity Mapping

**Entity** panel is for mapping out node- and relationship-types between the two databases. The panel shows which **entities** are **`Mapped`**, **`Partially mapped`** or **`Unmapped`**.

Expand the dropdown to select which entity types **(Nodes or Relationships)** to display.

Sort and filter results with the **Sort/Filter** dropdown.

Filter **entities** by status or filter by name using the **Search** text field.

### Key Missing

An icon of a key might show up next to the status of an **entity**. This is common when first-time setting up the mapping of **entities**.

This means that a unique identifier for that entity is missing. This can be fixed by adding keys for those entities manually.

> 📝 **Note:** To learn about adding keys, see [Keys](./Additional-Topics#Keys).

If keys are set properly for all **entities** that are in scope of your compare, there should no longer be missing key icons visible.

### Entity Status

#### Mapped Entities

Mapped Entities are the **entities** that have identical **labels** and **properties** detected in both databases.

Unmap an **entity** by right clicking and selecting **Unmap**.

Unmapping a Mapped **entity** will result in two Unmapped **entities** in the left- and right-side of the entity-panel.

You can also unmap each [property](#entity-properties) of an **entity** individually and it will result in the **entity** being [Partially Mapped](#partially-mapped-entities).

#### Unmapped Entities

Unmapped Entities are entities that have no **label-** and/or **property-** matches and only exist on the left or right-side of the entity panel.

To show only the unmapped **entities**, in the entity panel, click the **Sort/Filter** dropdown and uncheck both the **Mapped** and **Partially Mapped** items.

To map an unmapped item, simply right-click on the item and choose the **Map** option from the menu.

In the mapping dialog, choose the **entities** you wish to map from the dropdown menu, and then click the **Map** button.

The entity will now be marked as either [Mapped](#mapped-entities) or [Partially Mapped](#partially-mapped-entities).
You can also press **Enter** after selecting two Unmapped **entities** to automatically map them without showing the dialog.

#### Partially Mapped Entities

An item is Partially Mapped if one or more of its **properties** is unmapped.

To view only the Partially Mapped items, in the entity panel, click the **Sort/Filter** dropdown and uncheck the **Mapped** and **Unmapped** items.

A place holder will display on the other side of the property if it is unmapped to another.

To map a Partially Mapped **entity**, first click on it in the entity panel. Then in the [property-panel](#entity-properties), simply right-click on an unmapped property and choose the **Map** option from the menu.

In the mapping dialog, choose the **properties** you wish to map from the dropdown menu, and then click the **Map** button.

If the properties share the same **type** and **name**, they will be **Mapped**. Otherwise, they will be **Partially Mapped** as shown in the example below.
Also, the **entity** selected in the Entity panel will now be **Mapped** if none of its **properties** remain unmapped.

The **Compare** button starts the compare process and will open the compare tab to show the comparison results.

## Entity Properties

The **Properties** panel shows the properties of the selected **entity** (node-type or relationship-type) in the entity panel.

You can also set keys on the property panel by right clicking on the **property** and clicking on **Set as Key**.

Filter the results using the filter dropdown.

Find a specific **entity** by entering its name in the **Search** field.

Click the gear icon if you wish to change the default **Property Mode**.

> ℹ️ To learn more about property mode, see [Dynamic/Static Properties](./Dynamic-&-Static-Properties).

&nbsp;

<div align="center">
  <h4><a href="./user-manual#Projects">Projects</a> : Previous
  &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp; 
  Next : <a href="./Compare">Compare</a></h4>
</div>
