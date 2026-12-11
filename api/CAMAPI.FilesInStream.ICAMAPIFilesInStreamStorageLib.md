# <a id="CAMAPI_FilesInStream_ICAMAPIFilesInStreamStorageLib"></a> Interface ICAMAPIFilesInStreamStorageLib

Namespace: [CAMAPI.FilesInStream](CAMAPI.FilesInStream.md)  
Assembly: CAMAPI.FilesInStream.dll  

```csharp
[Guid("19CAC387-0F3B-4B04-9657-CAAF617C5A77")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICAMAPIFilesInStreamStorageLib
```

## Methods

### <a id="CAMAPI_FilesInStream_ICAMAPIFilesInStreamStorageLib_CreateNewStorage"></a> CreateNewStorage\(\)

```csharp
ICAMAPIFilesInStreamStorage CreateNewStorage()
```

#### Returns

 [ICAMAPIFilesInStreamStorage](CAMAPI.FilesInStream.ICAMAPIFilesInStreamStorage.md)

### <a id="CAMAPI_FilesInStream_ICAMAPIFilesInStreamStorageLib_ExtractStorage_System_String_System_String_System_Boolean_System_Boolean_"></a> ExtractStorage\(string, string, bool, bool\)

```csharp
void ExtractStorage(string StorageFile, string DestinationPath, bool Overwrite, bool MakeMetadataFile)
```

#### Parameters

`StorageFile` [string](https://learn.microsoft.com/dotnet/api/system.string)

`DestinationPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Overwrite` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`MakeMetadataFile` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_FilesInStream_ICAMAPIFilesInStreamStorageLib_PackStorage_System_String_System_String_System_String_System_Boolean_CAMAPI_FilesInStream_TFISStorageCompressionType_"></a> PackStorage\(string, string, string, bool, TFISStorageCompressionType\)

```csharp
void PackStorage(string Path, string Mask, string StorageFile, bool Deep, TFISStorageCompressionType CompressionType)
```

#### Parameters

`Path` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Mask` [string](https://learn.microsoft.com/dotnet/api/system.string)

`StorageFile` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Deep` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`CompressionType` [TFISStorageCompressionType](CAMAPI.FilesInStream.TFISStorageCompressionType.md)

