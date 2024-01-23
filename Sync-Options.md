Compare41 provides 3 synchronization options that users can choose from. These options, if enabled, will determine the actions that will be performed by the application.

**Create** will create items in the **Target** database that only exist in the **Source**.

**Overwrite** will overwrite items in the **Target** database that exist in both with data from **Source**.

**Delete** will delete items in the **Target** database that do not exist in the **Source**.

![image](https://github.com/circles-arrows/compare41/assets/121929116/1e5e16fc-0a29-4d26-8487-1ad1bff4b7c5)

&nbsp;
## Use Cases

Below are some scenarios with configurations that can be helpful in understanding the benefits of enabling certain sync options.

| Use Case 												| Create     | Overwrite | Delete | Remarks |
| :---     												|    :----:  |  :----: 	 | :----: |:---     |
| I want to restore the column I accidentally deleted. | | | ✔| Uncheck the columns you don't want to restore. |
| I have deleted items in the backup database and I want to mirror the changes to production.| | | ✔| Select all the Nodes and Relationships to remove. |
| I have new items in the backup database that I want to copy to production without overwriting other existing items.|✔ | | | Select all the Nodes and Relationships to create. |
| I want to restore a production database using a backup.| ✔|✔ |✔ | Select all the Nodes and Relationships to backup. |
| I want to extract a sub graph to an empty database.|✔ | ✔| ✔| Add included items to sync. |

&nbsp;

## Sync Results

### Creating Items

This option will create items in the target database **(net-prod)** that are only found in the source database **(net-backup)**.

![image9](https://github.com/circles-arrows/compare41/assets/121929116/31133e0e-1533-4340-8dbb-42c557032c9e)

![image](https://github.com/circles-arrows/compare41/assets/121929116/253fb339-327a-42fa-9400-b79a1f840e3e)

After synchronization, the 200 items from the source database **(net-prod)** have been added to the target database **(net-backup)**, resulting in a total of 7800 identical items for the **`:Application:Process`** entity.

![image54](https://github.com/circles-arrows/compare41/assets/121929116/c1c631f2-9e22-439d-8c23-341ec2a27771)

### Overwriting items

This option replaces items in the target database **(movie-production)** with data from the source database **(movie-backup)** if they exist in both databases.

![image53](https://github.com/circles-arrows/compare41/assets/121929116/04e2f0cb-3771-4ee3-acc6-324c1889e3ac)

![image57](https://github.com/circles-arrows/compare41/assets/121929116/807b93b8-79b5-4b0b-b1bb-1089868e5ddd)

![image25](https://github.com/circles-arrows/compare41/assets/121929116/18bb1948-cbfd-415f-98c6-5cddfe0d891c)

After synchronization, both databases now have 40 identical items for the **Movie** entity.

### Deleting items

This option deletes items from the target database **(net-prod)** that are not present in the source database **(net-backup)**.

![image26](https://github.com/circles-arrows/compare41/assets/121929116/1ae7c7dd-8c64-42c0-a4d9-f95fb0f092a0)

When synchronizing, you may encounter issues deleting items if some of them have constraints with other items. 

![image77](https://github.com/circles-arrows/compare41/assets/121929116/31d33064-6d74-48c4-99fe-5b8f1c04112b)

You can proceed by selecting either **Force** or **Continue**. 

To check the issue, you can select **Cancel** and click the item that has an issue.

![image61](https://github.com/circles-arrows/compare41/assets/121929116/c6ddb081-c9ba-4a83-bb38-ca5f54148871)

> ℹ️ To learn more about sync issues, see  [Sync Issues](./Sync#sync-issues).

![image](https://github.com/circles-arrows/compare41/assets/121929116/12318b0d-cf36-4a0b-b73e-dff696ed13ba)

After synchronization, the 200 items have been removed from the target database **(net-prod)** because they are not present in the source database **(net-backup)**.

![image](https://github.com/circles-arrows/compare41/assets/121929116/3991b83a-d700-4d49-804d-a788c8e7a5c2)

&nbsp;
<div align="center">
  <h4><a href="./Dynamic-&-Static-Properties">Dynamic & Static Properties</a> : Previous
  &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp; 
  Next : <a href="./Troubleshooting-Tips">Troubleshooting Tips</a></h4>
</div>