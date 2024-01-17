## Keys

A Key is a unique identifier for an **Entity**, that can be either a **Node Type** or a Relationship Type.


> 📝 **Note:** Keys are case-sensitive.

### Natural Keys
Natural keys are meaningful values in your actual data that uniquely identify a record, such as a person's name or social security number.

> 📝 **Note:** Natural keys are not auto-generated and often are composed of multiple fields. Field names are usually not shared between entity types, although this is not always the case.


### Surrogate Keys
A surrogate key is an added attribute that does not exist in the real world to uniquely identify a record.

> 📝 **Note:** Surrogate keys are auto-generated values like guid or typically auto-incremented id (functional keys) and often use the same field name for all entity types (e.g. guid, id, uuid).


### Composite Keys

Composite keys are combinations of properties that can uniquely identify a record. Usually, natural keys are used to define composite keys.

For example: **name+born**

You can define composite keys by separating them with the plus (+) sign, comma (,), colon (:), or semicolon (;).

### Best Practices

In some cases, certain node- or relationship-types may not have keys defined, it's necessary to manually set them within the Compare41 application.

If the key's property name is the same for all node types or relationship types, you can efficiently establish default keys for them in the [Default Keys](./Mapping#default-keys) panel. This way, you won't need to individually set each key for every node or relationship type through the [Properties](./Mapping#entity-properties) panel.

You have the flexibility to mix both keys defined in the Default Keys panel and those set in the Properties panel.

### Keys not working

If you are wondering why some keys are not applied as **default keys** on **entities**, it’s because the default Keys will be applied based on the first keys found for an **entity** on the **Default Keys** list.

For example, we want to have **default keys** for **entities** that have the 2 properties: **`‘title’`** and **`‘released’`** both set as 2 separate **default keys**. When we add the composite key **`‘title+released’`** as an additional, 3rd **default key**, it has no effect because there is already a **`‘title’`** default key in the default key-list higher in ranking of the list.

By removing the **`‘title’`** from the **Default Keys** list, the composite **`‘title+released’`** default key will take effect.

## Labels

A **Label** is a name or identifier to a Node or a Relationship. Labels group similar **nodes** or **relationships** together.

### Best practices

Excluding labels will sometimes result in grouping entities together that have the same labels left (after the exclusion of one or more labels).

> 📝 **Note:** Labels are case-sensitive.

For example, we have an **entity** that has two labels **`(OS, Software)`** and another entity with only a label **`Software`**.

When we exclude the label **`OS`**, all items of the entity **`(OS, Software)`** will be grouped under the **`Software`** entity.

#### Using Wildcards (\*)

You can use a wildcard (\*) to exclude multiple labels at once.

##### Starts With (keyword\*)

Exclude a label that starts with capital **`S`**, you can use **`S*`**.

##### Contains With (\*keyword\*)

Exclude a label that contains with **`ch`**, you can use **`ch*`**.

##### Ends With (\*keyword)

Exclude a label that ends with **`ter`**, you can use **`*ter`**.

## Dynamic/Static Properties

Entity may occasionally include ad-hoc properties added for specific purposes. To simplify, consider consolidating these ad-hoc properties into a single property. This makes it easier to exclude them when mapping and comparing.
 
**Dynamic properties** are used to combine **properties** and set as one **property**.

To make a property dynamic, right click on the property and select **Mark as dynamic**.

When marking properties as dynamic, a new panel will appear showing a list of dynamic properties. Also, making properties dynamic will mark the node as [Partially Mapped](./Mapping#partially-mapped-entities).

To revert properties to static status, go to the **Dynamic Properties** panel, select the properties, and right-click to choose **Set as static**.

> 📝 **Note:** The properties converted from dynamic to static will not be mapped. See [Mapped Entities](./Mapping#mapped-entities).

By setting the default Property Mode to Dynamic for an entity, any newly added properties for that entity will also be Dynamic, and vice versa.

To set the default **Property Mode** for each entity, choose the entity in the entity panel, click the gear icon in the properties panel, and switch the **Property Mode**.

You can also set the default **Property Mode** from the entity panel by right-clicking the selected entities and selecting the **Mark as dynamic** menu.

An icon appears when the entity's dynamic property mode is turned on.

## Sync Options

Compare41 provides 3 synchronization options that users can choose from. These options, if enabled, will determine the actions that will be performed by the application.

**Create** will create items in the **Target** database that only exist in the **Source**.

**Overwrite** will overwrite items in the **Target** database that exist in both with data from **Source**.

**Delete** will delete items in the **Target** database that do not exist in the **Source**.

### Use Cases

Below are some scenarios with configurations that can be helpful in understanding the benefits of enabling certain sync options.

### Sync Results

#### Creating Items

This option will create items in the target database **(net-prod)** that are only found in the source database **(net-backup)**.

After synchronization, the 200 items from the source database **(net-prod)** have been added to the target database **(net-backup)**, resulting in a total of 7800 identical items for the **`:Application:Process`** entity.

#### Overwriting items

This option replaces items in the target database **(movie-production)** with data from the source database **(movie-backup)** if they exist in both databases.

After synchronization, both databases now have 40 identical items for the **Movie** entity.

#### Deleting items

This option deletes items from the target database **(net-prod)** that are not present in the source database **(net-backup)**.

When synchronizing, you may encounter issues deleting items if some of them have constraints with other items. 

You can proceed by selecting either **Force** or **Continue**. 

To check the issue, you can select **Cancel** and click the item that has an issue.

To learn more about sync issues, see  [Sync Issues](./Sync#sync-issues).

After synchronization, the 200 items have been removed from the target database **(net-prod)** because they are not present in the source database **(net-backup)**.

&nbsp;
<div align="center">
  <h4><a href="./Sync">Sync</a> : Previous
</div>
