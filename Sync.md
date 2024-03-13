The **Sync Preview** tab manages the database synchronization process.

![SyncTab](https://github.com/circles-arrows/compare41/assets/131438655/060f6f70-aee9-44f5-ba38-98f3ae467487)

## Items to Sync

The **Items to Sync** panel displays for what **entities** (nodes & relations) which **items** and their related **items** will be synced from one database to another database. 

![image](https://github.com/circles-arrows/compare41/assets/121929116/27124532-7d89-4547-aa0e-609facf17191)

### Properties

Expand the **Properties to Include** option to select what **properties** to include in synchronization.

![image](https://github.com/circles-arrows/compare41/assets/121929116/04bef22e-249a-4776-b73a-5d8748f547d9)

### Relationships

Expand the **Relationships to Include** option to select what **relationships** to include in synchronization.

![image](https://github.com/circles-arrows/compare41/assets/121929116/b3553619-c981-4172-accf-766caf9e6cb8)

In the deep sync algorithm, items are fetched recursively and will stop at the first item considered as a duplicate. Items considered as duplicates will have strikethrough texts.

![image](https://github.com/circles-arrows/compare41/assets/121929116/b48d4031-7e57-458a-9bbe-5b30470982a7)

![image](https://github.com/circles-arrows/compare41/assets/121929116/94553338-9a62-4f17-aa4a-e618774265b5)

## Include/Exclude Subtree Recursively

To include node type relationships and its sub items, right-click the item and select **`Include Sub-tree Recursively`**.

![image](https://github.com/circles-arrows/compare41/assets/121929116/3c1ee7ee-bcd3-43f3-8577-1f2e082aace8)

To exclude, select **`Exclude Sub-tree Recursively`**.

## Save Selection

Save the selection of the items to be synced, including their selected **properties/relationship-types**.

![image](https://github.com/circles-arrows/compare41/assets/121929116/8ed17c69-8057-4eea-b7a8-a0b157fc13e6)

![image](https://github.com/circles-arrows/compare41/assets/121929116/1cf74312-080c-4815-b723-12e41102ed00)


## Load Selection

Load previously saved selection instead of adding items manually.

Click the button **Load selection**.

![image](https://github.com/circles-arrows/compare41/assets/121929116/2b2f7593-e5f1-417f-ab31-0b4a452f7a7c)

Select a saved selection to load.

![image](https://github.com/circles-arrows/compare41/assets/121929116/90805f62-c5a3-416b-8b92-d5b305abca4c)


## Generate Preview

The **Generate Preview** button checks for potential syncing issues and creates the synchronization scripts. 

The **Script Preview** panel will then appear displaying the synchronization scripts.

![Script Preview](https://github.com/circles-arrows/compare41/assets/131438655/8da8423d-ffce-4eff-a761-1dd934a91f28)

## Sync Issues

Sync issues can appear when generating scripts or during syncing.

To display information about issues, click on an item in the **Items to sync** panel with an issue indicator message. A new panel for Sync Issues will appear displaying the issue message.

![Sync Issues](https://github.com/circles-arrows/compare41/assets/131438655/b6165a92-7c82-4199-b66d-3f5b519fb664)

If issues are detected during syncing, the sync issues option dialog will prompt with options to proceed.

![image42](https://github.com/circles-arrows/compare41/assets/121929116/9313ae08-d50b-4cfd-b153-ffa5d9ec19cc)

Selecting **Continue** will resume the sync while skipping sub-trees with issues.

**Force** will push the sync forward by removing blocking constraints and using detach delete (nodes with all relationships connected to it, will be deleted).

&nbsp;
<div align="center">
  <h4><a href="./Compare">Compare</a> : Previous
  &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp; 
  Next : <a href="./Additional-Topics">Additional Topics</a></h4>
</div>