# Projects

Opening **Compare41** shows the project window dialog. Any existing projects will be displayed under recent projects.

![Recent Projects](https://github.com/circles-arrows/compare41/assets/131438655/a90a7887-c21d-4cac-89a9-20be7f2ce6b0)

**New** button is used for creating a new comparison project. See [Project Settings](#project-settings).

**Load** button is used for loading an existing project that was saved, usually from another machine.

&nbsp;
## Project Settings

The **Project Settings** panel configures the connection settings for the databases you want to compare and sets the name and description of the project. For simplicity, it’s recommended to give a unique name for each project.

![Project Settings](https://github.com/circles-arrows/compare41/assets/121929116/65fc541a-c1ac-4a7c-80ab-ff8fcd85f1e6)

&nbsp;

### DBMS

You can select either **Neo4j** or **Memgraph** database.

> ❗ **Important:** 
> 
> When using **Neo4j**, you must install **APOC** plugin and apply the settings below: 
>
> `dbms.security.procedures.unrestricted=jwt.security.*,apoc.*`
> 
> When using **Memgraph**, you must edit config file **memgraph.conf** and enable the settings below: 
>
> `--storage-enable-schema-metadata=true`
>
> For larger **Memgraph** database, you must enable the settings below:
>
> `--storage-gc-cycle-sec=5`
> <br />`--query-execution-timeout-sec=600`

&nbsp;
### Routing Options

Routing Options refers to the ways in which queries and transactions can be distributed across a Neo4j cluster.

#### Routing
The Routing connection is used when the database server operates within a cluster environment. Instead of directly connecting to the server specified by the given IP, it may route to any member within the cluster.

#### Point To Point
The Point to Point connection exclusively links to the specified server IP and does not route to any other destination. All queries conducted through this protocol are directed solely to this particular machine, encompassing both read and write queries.

> :memo: **Important:** When you're synchronizing a database with triggers and it's part of a cluster, it's crucial to select the specific database that functions as the leader within the cluster. Select the "Routing" option to ensure the synchronization process operates smoothly. This step is particularly important for maintaining consistency and proper functionality in a clustered database environment with triggers.

&nbsp;

### Security Options

#### Unsecured
This option uses an unencrypted connection.

#### Secured
This option enables encryption with a full certificate check.

#### SelfSigned
This option allows encryption without performing a certificate check, catering specifically to the use of self-signed certificates.

&nbsp;
### Hostname and Port
Hostname and port number targeting the entry point to the Neo4j service.

&nbsp;
### Physical Hostnames (Optional)
Additionally, you have the option to provide a list of IP addresses for routing if the initial connection cannot be established using the provided hostname. Use a colon (“:”) to include a port number, and separate each IP address with a comma.

&nbsp;
### Username and Password
**Neo4j**/**Memgraph** server credentials.

&nbsp;
> ℹ️  For more details, see **Neo4j** documentation about [Connect to a Neo4j DBMS](https://neo4j.com/docs/browser-manual/current/operations/dbms-connection/).
>
> ℹ️ For more details, see **Memgraph** documentation about [Install Memgraph Lab and connect to a database](https://memgraph.com/docs/data-visualization/install-and-connect).

&nbsp;

## Projects Management

Manage projects by clicking on the three-dots icon besides each project.

![Manage Project](https://github.com/circles-arrows/compare41/assets/131438655/22d1d0ee-9bf8-4d67-867b-18f2e076912a)

**Edit** projects by clicking on the Edit option in the context menu. This will take you back to the [project settings](#project-settings).

**Duplicate** projects by clicking on the Duplicate option in the context menu. The duplicated project will have the “duplicate” suffix.

**Export** projects by clicking on the Export option in the context menu. Select a directory where you want to save a copy of the project, then click save.

**Delete** projects by clicking on the Delete option in the context menu. Note that deleted projects are permanently removed.

&nbsp;

## Profile Menu

To access the profile menu, click on the user icon on the bottom left.

![Profile Menu](https://github.com/circles-arrows/compare41/assets/131438655/03edc177-26f5-4398-9105-8f1cde4c3645)

&nbsp;

### License Details

To check the account license details, click on the Info option in the profile menu.

![image65](https://github.com/circles-arrows/compare41/assets/121929116/b60324c1-b8e4-4fcb-bac7-c62fe3aa52b9)

&nbsp;
> ℹ️  For more information about getting a license, see [Creating Account](./getting-started#creating-account).

&nbsp;

### Use Another License

Clicking on the Use Another License option in the profile menu displays the login window.

![image71](https://github.com/circles-arrows/compare41/assets/121929116/68bd89be-734a-4731-8a04-b41d3842fc68)

A dialog will show if the license entered is expired.

![image20](https://github.com/circles-arrows/compare41/assets/121929116/edb79339-71cc-4590-9114-118903b562c7)

&nbsp;
<div align="center">
  <h4><a href="./Glossary">Glossary</a> : Previous
  &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp; 
  Next : <a href="./Mapping">Mapping</a></h4>
</div>