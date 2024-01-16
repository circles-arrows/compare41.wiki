# Mapping

The **Mapping** tab defines how **entities** and their **properties** are mapped between the two databases you want to compare.

## Default Keys
The **Default** Keys panel is for setting up default key fields of the node types and relationship types. 
In the given model, every node type has a **"uuid"** field, serving as the identifier. Instead of specifying keys for each node type individually, you can establish a default key field in the **Default Keys** panel.

## Exclude Labels

The **Exclude Label** panel is for ignoring labels for mapping and comparison. When a label is excluded is it not used to differentiate one entity (type) from another.
&nbsp;
> 📝 **Note:** Labels are case-sensitive.

&nbsp;
In the text field, enter the label name you wish to exclude. You can use a wildcard (*) to exclude multiple labels at once. See using [wildcards](#).

Default labels such as _Bloom_Perspective_, _FunctionalId_ and _RefractorVersion_ are set initially for **Neo4j** and **Blueprint41** and can be removed from the list if not needed.

To learn more about excluding labels, see [Excluding Labels](#).

## Entity Mapping

**Entity** panel is for mapping out node- and relationship-types between the two databases. The panel shows which **entities** are ‘Mapped’, ‘Partially mapped’ or ‘Unmapped’.

Expand the dropdown to select which entity types **(Nodes or Relationships)** to display.

Sort and filter results with the **Sort/Filter** dropdown.

Filter **entities** by status or filter by name using the **Search** text field.
