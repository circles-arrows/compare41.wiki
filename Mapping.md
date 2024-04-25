The **Mapping** tab defines how **entities** and their **properties** are mapped between the two databases you want to compare.

![Mapping Tab](https://github.com/circles-arrows/compare41/assets/131438655/0bd67c52-303c-4f0a-99c4-694d3fef0b74)

## Default Keys

The **Default** Keys panel is for setting up default key fields of the node types and relationship types.

In the given model, every node type has a **`uuid`** field, serving as the identifier. Instead of specifying keys for each node type individually, you can establish a default key field in the **Default Keys** panel.

![image30](https://github.com/circles-arrows/compare41/assets/121929116/6af4eb82-3f24-4c59-b2ba-d513991312c0)

> [!Important]
> Keys are case-sensitive.

Expand the dropdown. Choose either the Node- or Relationship-entities type you want to define a **default key** field for.

![Keys Nodes/Relationship](https://github.com/circles-arrows/compare41/assets/131438655/e5aaf91f-827f-4e23-bed8-32d4161b8a2d)

In the text field, enter the **default key** name.

![Key EnterName](https://github.com/circles-arrows/compare41/assets/131438655/7cc8b0ef-c375-4440-bf99-18f1b7a5b5e2)

You can also combine two or more **properties** as a key (=composite key), for example: **`name+born`**. To define such a composite key, separate the properties by either the plus (`+`) sign, comma (`,`), colon (`:`), or semicolon (`;`).

![image](https://github.com/circles-arrows/compare41/assets/121929116/c2240c7b-3439-426a-bcc0-c1026f234977)

Keys in the default-key list are assigned to Entities from top to bottom.

An example given below shows that in the **`Movie`** entity, the **`title`** property is being used as a key and the **`released`** property is not. This is because even though the **`released`** property is defined in a composite key within the list, there is an entry of the **`title`** property that exists higher to it.

![image](https://github.com/circles-arrows/compare41/assets/121929116/8f979b48-9104-4065-9c6a-6723111e3748)

> [!NOTE]
> By including surrogate keys, like a **`uuID`** across your entities (nodes & relationships) in your database and setting those as default-keys in Compare41, you can avoid the need to set keys per entity manually. When setting default keys, you can prioritize them (rank from top to bottom in the list).
>
> ℹ️ To learn more about how to set up keys, see [Keys](./Additional-Topics#Keys).

&nbsp;

## Exclude Labels

The **Exclude Label** panel is for ignoring labels for mapping and comparison. When a label is excluded is it not used to differentiate one entity (type) from another.
&nbsp;

> [!Important]
> Labels are case-sensitive.

In the text field, enter the label name you wish to exclude. You can use a wildcard (*) to exclude multiple labels at once. See using [wildcards](./Labels#using-wildcards-).

![Labels Text](https://github.com/circles-arrows/compare41/assets/131438655/7067dc34-4650-4001-96c5-a72d1dd560a9)

Default labels such as **`_Bloom_Perspective_`**, **`FunctionalId`** and **`RefactorVersion`** are set initially for **Neo4j** and **Blueprint41** and can be removed from the list if not needed.

> [!Note]
> To learn more about excluding labels, see [Labels](./Labels).

&nbsp;

## Entity Mapping

**Entity** panel is for mapping out node- and relationship-types between the two databases. The panel shows which **entities** are **`Mapped`**, **`Partially mapped`** or **`Unmapped`**.

Expand the dropdown to select which entity types **(Nodes or Relationships)** to display.

![image](https://github.com/circles-arrows/compare41/assets/121929116/480fcbf4-5c76-4ee1-ae41-13df127ca62d)

Sort and filter results with the **Sort/Filter** dropdown.

![image](https://github.com/circles-arrows/compare41/assets/121929116/edb567fe-71d4-40e8-b200-3ba1e2bb9827)

Filter **entities** by status or filter by name using the **Search** text field.

### Key Missing

An icon of a key might show up next to the status of an **entity**. This is common when first-time setting up the mapping of **entities**.

![image67](https://github.com/circles-arrows/compare41/assets/121929116/979e94f3-1158-45fe-86c4-e6ff971fb7d2)

This means that a unique identifier for that entity is missing. This can be fixed by adding keys for those entities manually.

> [!Note]
> To learn about adding keys, see [Keys](./Additional-Topics#Keys).

If keys are set properly for all **entities** that are in scope of your compare, there should no longer be missing key icons visible.

![image50](https://github.com/circles-arrows/compare41/assets/121929116/a8204095-c0ae-4213-9055-6862bfc48bfa)

&nbsp;
### Entity Status

### Mapped Entities

Mapped Entities are the **entities** that have identical **labels** and **properties** detected in both databases.

![image](https://github.com/circles-arrows/compare41/assets/121929116/6560a540-c029-4e84-87a1-7f896537e7c7)

Unmap an **entity** by right clicking and selecting **Unmap**.

![image](https://github.com/circles-arrows/compare41/assets/121929116/fbe7e5b5-740b-4b43-bb76-d2a218115ea4)

Unmapping a Mapped **entity** will result in two Unmapped **entities** in the left- and right-side of the entity-panel.

![image15](https://github.com/circles-arrows/compare41/assets/121929116/e0036102-94c0-4ca1-94bc-592b13d6d343)

You can also unmap each [property](#entity-properties) of an **entity** individually and it will result in the **entity** being [Partially Mapped](#partially-mapped-entities).

### Unmapped Entities

Unmapped Entities are entities that have no **label-** and/or **property-** matches and only exist on the left or right-side of the entity panel.

To show only the unmapped **entities**, in the entity panel, click the **Sort/Filter** dropdown and uncheck both the **Mapped** and **Partially Mapped** items.

![image](https://github.com/circles-arrows/compare41/assets/121929116/c910ee91-2f86-40ff-b5b5-c03dff3d0769)

To map an unmapped item, simply right-click on the item and choose the **Map** option from the menu.

![image](https://github.com/circles-arrows/compare41/assets/121929116/c4374f35-dbea-4ca1-92ab-c0b9a895651c)

In the mapping dialog, choose the **entities** you wish to map from the dropdown menu, and then click the **Map** button.

![image](https://github.com/circles-arrows/compare41/assets/121929116/30599577-1564-4126-a5a9-1ea79732c134)

The entity will now be marked as either [Mapped](#mapped-entities) or [Partially Mapped](#partially-mapped-entities).
You can also press **Enter** after selecting two Unmapped **entities** to automatically map them without showing the dialog.

### Partially Mapped Entities

An item is Partially Mapped if one or more of its **properties** is unmapped.

To view only the Partially Mapped items, in the entity panel, click the **Sort/Filter** dropdown and uncheck the **Mapped** and **Unmapped** items.

![image](https://github.com/circles-arrows/compare41/assets/121929116/d935d891-6c4d-4af4-a7e1-8ca0bb969060)

A place holder will display on the other side of the property if it is unmapped to another.

![image](https://github.com/circles-arrows/compare41/assets/121929116/bb2ebd7d-5e00-4867-ae22-a04824db62dc)

To map a Partially Mapped **entity**, first click on it in the entity panel. Then in the [property-panel](#entity-properties), simply right-click on an unmapped property and choose the **Map** option from the menu.

![image](https://github.com/circles-arrows/compare41/assets/121929116/1a8e8d66-198a-474d-a4ee-b6474478bc96)

In the mapping dialog, choose the **properties** you wish to map from the dropdown menu, and then click the **Map** button.

![image](https://github.com/circles-arrows/compare41/assets/121929116/1ecfd54c-dc6c-4545-973c-fb43341a2292)

If the properties share the same **type** and **name**, they will be **Mapped**. Otherwise, they will be **Partially Mapped** as shown in the example below.

Also, the **entity** selected in the Entity panel will now be **Mapped** if none of its **properties** remain unmapped.

![image](https://github.com/circles-arrows/compare41/assets/121929116/8eb583cf-a6f6-4759-a4e2-b88cd7831bcd)

The **Compare** button starts the compare process and will open the compare tab to show the comparison results.

![image](https://github.com/circles-arrows/compare41/assets/121929116/0a8672ac-61b0-4bfb-a8b6-868b91847f20)

&nbsp;
## Entity Properties

The **Properties** panel shows the properties of the selected **entity** (node-type or relationship-type) in the entity panel.

![image](https://github.com/circles-arrows/compare41/assets/121929116/6fe531cd-cf0d-4d65-9b86-c7cca2098b2e)

You can also set keys on the property panel by right clicking on the **property** and clicking on **Set as Key**.

![image36](https://github.com/circles-arrows/compare41/assets/121929116/6d45f88d-57f5-4eab-9744-c92349ed05d2)

Filter the results using the filter dropdown.

![image](https://github.com/circles-arrows/compare41/assets/121929116/1616274d-7ef5-42eb-a219-e3ae7531c74f)

Find a specific **entity** by entering its name in the **Search** field.

Click the ⚙️ icon if you wish to change the default **Property Mode**.

![image](https://github.com/circles-arrows/compare41/assets/121929116/1dc9be1c-9304-49a4-a481-a92c66da7ffd)

> [!Note]
> To learn more about property mode, see [Dynamic/Static Properties](./Dynamic-&-Static-Properties).

&nbsp;

<div align="center">
  <h4><a href="./user-manual#Projects">Projects</a> : Previous
  &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp; 
  Next : <a href="./Compare">Compare</a></h4>
</div>

