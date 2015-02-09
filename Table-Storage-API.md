The GoHaveAzureStorage Table Storage API is very similar, to the one found in Microsoft's Table Storage REST API documentation. There is a few exception like, I have introduced the method call QueryEntity. In Microsoft's API documentation, you can query several ways with the Query Entities call, but as Go don't support method overloading, I have splitter the functionality in 2 methods, QueryEntity for querying a specific entity, and QueryEntities for querying multiple entities.  

# Table functions

## Create a table
func (tableStorage *TableStorage) CreateTable(tableName string) (httpStatusCode int)

## Delete a table
func (tableStorage *TableStorage) DeleteTable(tableName string) (httpStatusCode int)

## Query a table
func (tableStorage *TableStorage) QueryTables() (body []byte, httpStatusCode int)