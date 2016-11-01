# SharePoint TreeView sample
This project was created for SharePoint 2013, but can probably work in 2010 and 2016. The idea is to display a SharePoint list in a tree view using the [ASP.NET TreeView control](https://msdn.microsoft.com/en-us/library/system.web.ui.webcontrols.treeview(v=vs.110).aspx).  
The SPHierarchBase project enables you to give a SharePoint list as datasource for a standard ASP.NET TreeView control.
The datasource is read-only, so it can only be used for representation of data. "Why?", you ask. Because the datasource control inherits the 
HierarchicalDataSourceControl which in turn relies on the HierarchicalDataSourceView class which ["does not currently support Insert, Update or Delete operations"](https://msdn.microsoft.com/en-us/library/system.web.ui.hierarchicaldatasourceview(v=vs.110).aspx).  
The implementation is based on the example given in this article on MSDN:
[https://msdn.microsoft.com/en-us/library/system.web.ui.hierarchicaldatasourcecontrol(v=vs.110).aspx](https://msdn.microsoft.com/en-us/library/system.web.ui.hierarchicaldatasourcecontrol(v=vs.110).aspx)
 
I've implemented a sample web part that can be used, but I strongly suggest that you roll your own.