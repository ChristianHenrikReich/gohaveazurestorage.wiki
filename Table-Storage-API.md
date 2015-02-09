The GoHaveAzureStorage Table Storage API is very similar, to the one found in Microsoft's Table Storage REST API documentation. There is a few exception like, I have introduced the method call QueryEntity. In Microsoft's API documentation, you can query several ways with the Query Entities call, but as Go don't support method overloading, I have splitter the functionality in 2 methods, QueryEntity for querying a specific entity, and QueryEntities for querying multiple entities.  

# How-to?

```Go

package main

import (
	"fmt"
	"gohaveazurestorage"
)

//Either the primary or the secondary key found on Azure Portal
var key = "PrimaryOrSecondaryKey"

//Storage account name
var account = "Account"

func main() {
	// Create an instance of the lib
	goHaveAzureStorage := gohaveazurestorage.New(account, key)

	// From the lib instace, we can create multiple client instances
	tableStorage := goHaveAzureStorage.NewTableStorage()

	//Creating a table
	httpStatusCode := tableStorage.CreateTable("Table")
	if httpStatusCode != 201 {
		fmt.Println("Create table error")
	}
}

```

# Table functions

### Create a table
func (tableStorage *TableStorage) CreateTable(tableName string) (httpStatusCode int)

### Delete a table
func (tableStorage *TableStorage) DeleteTable(tableName string) (httpStatusCode int)

### Query a table
func (tableStorage *TableStorage) QueryTables() (body []byte, httpStatusCode int)

# Entity functions

func (tableStorage *TableStorage) QueryEntity(tableName string, partitionKey string, rowKey string, selects string) (body []byte, httpStatusCode int)

func (tableStorage *TableStorage) QueryEntities(tableName string, selects string, filter string, top string) (body []byte, httpStatusCode int)

func (tableStorage *TableStorage) InsertEntity(tableName string, json []byte) (httpStatusCode int)

func (tableStorage *TableStorage) DeleteEntity(tableName string, partitionKey string, rowKey string) (httpStatusCode int)

func (tableStorage *TableStorage) UpdateEntity(tableName string, partitionKey string, rowKey string, json []byte) (httpStatusCode int)

func (tableStorage *TableStorage) MergeEntity(tableName string, partitionKey string, rowKey string, json []byte) (httpStatusCode int)

func (tableStorage *TableStorage) InsertOrMergeEntity(tableName string, partitionKey string, rowKey string, json []byte) (httpStatusCode int)

func (tableStorage *TableStorage) InsertOrReplaceEntity(tableName string, partitionKey string, rowKey string, json []byte) (httpStatusCode int)

#Operations

func (tableStorage *TableStorage) GetTableACL(tableName string) (signedIdentifiers *gohaveazurestoragecommon.SignedIdentifiers, httpStatusCode int)

func (tableStorage *TableStorage) SetTableACL(tableName string, signedIdentifiers *gohaveazurestoragecommon.SignedIdentifiers) (httpStatusCode int)

func (tableStorage *TableStorage) GetTableServiceProperties() (storageServiceProperties *gohaveazurestoragecommon.StorageServiceProperties, httpStatusCode int)

func (tableStorage *TableStorage) SetTableServiceProperties(storageServiceProperties *gohaveazurestoragecommon.StorageServiceProperties) (httpStatusCode int)

func (tableStorage *TableStorage) GetTableServiceStats() (storageServiceStats *gohaveazurestoragecommon.StorageServiceStats, httpStatusCode int)

