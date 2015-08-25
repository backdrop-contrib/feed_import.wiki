This is based on my initial experience of getting an existing CSV file imported into a Backdrop website in a way that makes the data available as nodes within the site. This is one specific use of Feed Import that hopefully will illustrate how to make use of the module.

Suppose you have a CSV file which is a table of data, and each row is to become a new node (entity) within your Backdrop site, each column being one field within that node. The top row will usually contain a field name which enables Feed Import to match it to your fields within Backdrop.

To start, first create a new type of content node within the site, and add to this node a field for each of the data columns to be imported. These fields within Backdrop do not have to have the same name as the columns in the CSV file because you will be defining the mapping between the data source columns and the fields in your data nodes, but the process is easier if you can easily relate one to the other

Once you have created this new type of content with all the required fields, you configure the Feed Import module with the following steps, which are explained in more detail in subsequent pages:

1. Add a new type of feed, giving it a name and specifying the type of entity it is feeding e.g. node.

2. Specify the source for the feed i.e. the CSV file location

3. Specify the fixed values for the feed ('static fields') i.e. the 'Type', which is the machine name of the new type of node to which you are importing, and the user identity (UID) which im my case I set as '1' - the administrator.

4. Specify the dynamic values for the feed ('fields') i.e. the mapping between target field in the website and the source column in the CSV file.

Now you are ready to process the feed, which may report errors or, if all is well, create the new content in your site.