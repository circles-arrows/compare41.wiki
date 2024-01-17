A **Label** is a name or identifier to a Node or a Relationship. Labels group similar **nodes** or **relationships** together.

# Best practices

Excluding labels will sometimes result in grouping entities together that have the same labels left (after the exclusion of one or more labels).

> 📝 **Note:** Labels are case-sensitive.

For example, we have an **entity** that has two labels **`(OS, Software)`** and another entity with only a label **`Software`**.

![image](https://github.com/circles-arrows/compare41/assets/121929116/fd873487-f7ee-4da2-9eb2-36ee404d22a4)

When we exclude the label **`OS`**, all items of the entity **`(OS, Software)`** will be grouped under the **`Software`** entity.

![image](https://github.com/circles-arrows/compare41/assets/121929116/09eda3a6-191e-4734-b72f-88d3a02d3be5)

## Using Wildcards (\*)

You can use a wildcard (\*) to exclude multiple labels at once.

### Starts With (keyword\*)

Exclude a label that starts with capital **`S`**, you can use **`S*`**.

![image34](https://github.com/circles-arrows/compare41/assets/121929116/e2ae7e11-e8c2-4ce6-b27e-02749ebb122d)

### Contains With (\*keyword\*)

Exclude a label that contains with **`ch`**, you can use **`ch*`**.

![image10](https://github.com/circles-arrows/compare41/assets/121929116/3061e72f-7010-4792-85df-f9e14b6c6e65)

### Ends With (\*keyword)

Exclude a label that ends with **`ter`**, you can use **`*ter`**.

![image79](https://github.com/circles-arrows/compare41/assets/121929116/5444716f-f3f1-43c3-a329-1f31b21206bc)

&nbsp;
<div align="center">
  <h4><a href="./Additional-Topics#keys">Keys</a> : Previous
  &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp; 
  Next : <a href="./Dynamic-&-Static-Properties">Dynamic & Static Properties</a></h4>
</div>