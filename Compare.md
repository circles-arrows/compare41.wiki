The **Compare** tab presents the results of comparing both databases.

## Results

The compare results are displayed on the statistics panel.

Expand the dropdown to change the entity-type (either nodes or relationships) for which you want to view the compare results.

### Adding Entities to Sync

Select the entity for which you want to sync its **items** in the database, from the **Statistics Panel**. Right-click and then select **Add to Sync**. All the items of that **entity** in the database are now added to the **Sync queue**.

In the **Add to Queue** dialog, you can select the options used during the sync.

> ℹ️ To learn more about sync options, see [Sync Options](./Sync-Options).

You can also add individual items to sync. See [Adding items to sync](#adding-items-to-sync).

## Items

The **Items** panel displays the items of the selected **entity** in the statistics panel.

### Adding Items to Sync

To add individual items in the sync queue, select them in the [Items](#) panel, right-click, and select **Add to Sync**.

Click the **Sync Preview** button to view the synchronization queue and then customize the subgraph to synchronize.

## Item Properties

The **Properties** panel displays the properties of the selected item.

Click the **`[…]`** button to show the **Property Details** dialog.

## Property Details

The **Compare Details** dialog displays the detailed **property** information of the selected property of 2 compared items in the database.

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

> ℹ️ **Note:** For information on how to save selections, see [Save Selection](./Sync#save-selection).

Select a saved selection to load. You will then automatically be taken to the **Sync** tab.

&nbsp;
<div align="center">
  <h4><a href="./Mapping">Mapping</a> : Previous
  &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp; 
  Next : <a href="./Sync">Sync</a></h4>
</div>