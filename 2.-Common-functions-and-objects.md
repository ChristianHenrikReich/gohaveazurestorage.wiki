
#Operations

func (tableStorage *TableStorage) GetTableACL(tableName string) (signedIdentifiers *gohaveazurestoragecommon.SignedIdentifiers, httpStatusCode int)

func (tableStorage *TableStorage) SetTableACL(tableName string, signedIdentifiers *gohaveazurestoragecommon.SignedIdentifiers) (httpStatusCode int)

func (tableStorage *TableStorage) GetTableServiceProperties() (storageServiceProperties *gohaveazurestoragecommon.StorageServiceProperties, httpStatusCode int)

func (tableStorage *TableStorage) SetTableServiceProperties(storageServiceProperties *gohaveazurestoragecommon.StorageServiceProperties) (httpStatusCode int)

func (tableStorage *TableStorage) GetTableServiceStats() (storageServiceStats *gohaveazurestoragecommon.StorageServiceStats, httpStatusCode int)
