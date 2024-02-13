The **Compare** tab presents the results of comparing both databases.
 
![CompareTab](https://github.com/circles-arrows/compare41/assets/131438655/98214eff-6fb6-4e78-9312-0d027b25e32e)

## Results

The compare results are displayed on the statistics panel.

![Results](https://github.com/circles-arrows/compare41/assets/121929116/0c10c51a-7792-4e5d-b1cf-0c54ce4d73d0)

Expand the dropdown to change the entity-type (either nodes or relationships) for which you want to view the compare results.

### Adding Entities to Sync

Select the entity for which you want to sync its **items** in the database, from the **Statistics Panel**. Right-click and then select **Add to Sync**. All the items of that **entity** in the database are now added to the **Sync queue**.

![Adding Entities to Sync](https://github.com/circles-arrows/compare41/assets/121929116/39a4cb44-c339-4d84-a4c4-3ca0b102eebd)

In the **Add to Queue** dialog, you can select the options used during the sync.

![AddToSync](https://github.com/circles-arrows/compare41/assets/131438655/06d4ea40-59fe-435b-894a-47d6d08d272d)

> ℹ️ To learn more about sync options, see [Sync Options](./Sync-Options).

You can also add individual items to sync. See [Adding items to sync](#adding-items-to-sync).

## Items

The **Items** panel displays the items of the selected **entity** in the statistics panel.

![Items](https://github.com/circles-arrows/compare41/assets/131438655/fd7eb9dd-c588-4d73-a48c-7d10381155c7)

### Adding Items to Sync

To add individual items in the sync queue, select them in the Items panel, right-click, and select **Add to Sync**.

![AddToSyncFromItems](https://github.com/circles-arrows/compare41/assets/131438655/6bce6c3b-0ced-4146-8c09-4ef368ed4a21)

Click the **Sync Preview** button to view the synchronization queue and then customize the subgraph to synchronize.

## Item Properties

The **Properties** panel displays the properties of the selected item.

![ItemsProperty](https://github.com/circles-arrows/compare41/assets/131438655/abc219b9-08fe-4fdf-bcc8-356b42d682fb)

Click the ![image](https://github.com/circles-arrows/compare41/assets/121929116/db3bfe42-386c-4262-964f-23aeac4350eb) button to show the **Property Details** dialog.

![PropertyDetailsButton](https://github.com/circles-arrows/compare41/assets/131438655/023c6475-9338-4819-be6f-a791241acb95)

## Property Details

The **Compare Details** dialog displays the detailed **property** information of the selected property of 2 compared items in the database.

![image58](https://github.com/circles-arrows/compare41/assets/121929116/23b32313-c02a-4c17-a1eb-eecd156896d6)

**Name** displays the name of the **property**.

**Type** displays the type of the **property**.

The **View As** dropdown menu is used to select a perspective or interpretation of the data.

&nbsp;

**Data Types with multiple interpretations**
 
<table>
    <thead>
        <tr>
            <th>Property Type</th>
            <th>Can be Viewed As</th>
            <th>Remarks</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=3 align="center">Long</td>
            <td align="center">String *</td>
            <td></td>
        </tr>
        <tr></tr>
        <tr>
            <td align="center">DateTime</td>
            <td align="center">Milliseconds elapsed since 1970</td>
        </tr> 
        <tr></tr>       
        <tr>
            <td rowspan=5 align="center">String</td>
            <td align="center">String *</td>
            <td></td>
        </tr>
        <tr></tr>
        <tr>
            <td align="center">Json</td>
            <td align="center">Adds Json formatting and indentation</td>           
        </tr>
        <tr></tr>
        <tr>
            <td align="center">Base64</td>
            <td align="center">ByteArray after Base64 decode</td>            
        </tr>
        <tr></tr>
        <tr>
            <td rowspan=3 align="center">Map</td>
            <td align="center">Json *</td>
            <td></td>
        </tr>
        <tr></tr>
        <tr>
            <td align="center">String *</td>
            <td></td>
        </tr>
        <tr></tr>
        <tr>
            <td rowspan=11 align="center">ByteArray</td>
            <td align="center">HexDump *</td>
            <td></td>
        </tr>
        <tr></tr>
        <tr>
            <td align="center">ASCII</td>
            <td align="center">String after encoding was applied</td>            
        </tr>
        <tr></tr>
        <tr>
            <td align="center">UTF8</td>
            <td align="center">String after encoding was applied</td>           
        </tr>
        <tr></tr>
        <tr>
            <td align="center">UTF16</td>
            <td align="center">String after encoding was applied</td>           
        </tr>
        <tr></tr>
        <tr>
            <td align="center">UTF32</td>
            <td align="center">String after encoding was applied</td>           
        </tr>
        <tr></tr>
        <tr>
            <td align="center">Compressed</td>
            <td align="center">String after zlib decompression</td>           
        </tr>
    </tbody>
</table>



_Default view type *_

## Load Saved Selection

Load previously saved selection instead of adding items manually.

Click the dropdown button beside the **Sync Preview** button, and click **Load saved selection**.

> ℹ️ For information on how to save selections, see [Save Selection](./Sync#save-selection).

![image](https://github.com/circles-arrows/compare41/assets/121929116/b2107b2f-71a4-405d-8fd4-44859670171f)

![image](https://github.com/circles-arrows/compare41/assets/121929116/91c60666-e221-4938-bbd0-5d629c6e16fb)

Select a saved selection to load. You will then automatically be taken to the **Sync** tab.

![image](https://github.com/circles-arrows/compare41/assets/121929116/90805f62-c5a3-416b-8b92-d5b305abca4c)


&nbsp;
<div align="center">
  <h4><a href="./Mapping">Mapping</a> : Previous
  &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp; 
  Next : <a href="./Sync">Sync</a></h4>
</div>