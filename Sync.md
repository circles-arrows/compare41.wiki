The **Sync Preview** tab manages the database synchronization process.

![image81](https://github.com/circles-arrows/compare41/assets/121929116/afa3ce7c-a0c2-48d3-87b9-fdcc5ab00832)

## Items to Sync

The **Items to Sync** panel displays for what **entities** (nodes & relations) which **items** and their related **items** will be synced from one database to another database. 

![image](https://github.com/circles-arrows/compare41/assets/121929116/56e0ddaf-01de-4cda-a2ec-9667c4f7f841)

### Properties

Expand the **Properties to Include** option to select what **properties** to include in synchronization.

![image](https://github.com/circles-arrows/compare41/assets/121929116/e18e0c55-693d-4649-9bb2-e6189fb696b6)

### Relationships

Expand the **Relationships to Include** option to select what **relationships** to include in synchronization.

![image](https://github.com/circles-arrows/compare41/assets/121929116/bd01f2ad-dfae-4764-bde1-1c3086e2595e)

In the deep sync algorithm, items are fetched recursively and will stop at the first item considered as a duplicate. Items considered as duplicates will have strikethrough texts.

![image](https://github.com/circles-arrows/compare41/assets/121929116/b48d4031-7e57-458a-9bbe-5b30470982a7)

![image](https://github.com/circles-arrows/compare41/assets/121929116/94553338-9a62-4f17-aa4a-e618774265b5)

## Save Selection

Save the selection of the items to be synced, including their selected **properties/relationship-types**.

![image](https://github.com/circles-arrows/compare41/assets/121929116/2b40f665-2519-449e-b564-3c6335992d26)

## Generate Preview

The **Generate Preview** button checks for potential syncing issues and creates the synchronization scripts. 

The **Script Preview** panel will then appear displaying the synchronization scripts.

![image84](https://github.com/circles-arrows/compare41/assets/121929116/f2c941a2-6a23-4796-a4ad-6f9bb8b9fdc6)

## Sync Issues

Sync issues can appear when generating scripts or during syncing.

To display information about issues, click on an item in the **Items to sync** panel with an issue indicator message. A new panel for Sync Issues will appear displaying the issue message.

![image49](https://github.com/circles-arrows/compare41/assets/121929116/f89a515c-3561-4e22-82db-f49c42262bb6)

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