# <a id="CAMAPI_FilesInStream_ICAMAPIFilesInStreamStorage"></a> Interface ICAMAPIFilesInStreamStorage

Namespace: [CAMAPI.FilesInStream](CAMAPI.FilesInStream.md)  
Assembly: CAMAPI.FilesInStream.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("A914DBB6-BDAA-4E26-BD04-D349F0D850F4")]
public interface ICAMAPIFilesInStreamStorage
```

## Properties

### <a id="CAMAPI_FilesInStream_ICAMAPIFilesInStreamStorage_ItemChildIndex_System_Int32_"></a> ItemChildIndex\[int\]

```csharp
int ItemChildIndex[int Index] { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_FilesInStream_ICAMAPIFilesInStreamStorage_ItemCount"></a> ItemCount

```csharp
int ItemCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_FilesInStream_ICAMAPIFilesInStreamStorage_ItemFullName_System_Int32_"></a> ItemFullName\[int\]

```csharp
string ItemFullName[int Index] { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_FilesInStream_ICAMAPIFilesInStreamStorage_ItemName_System_Int32_"></a> ItemName\[int\]

```csharp
string ItemName[int Index] { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_FilesInStream_ICAMAPIFilesInStreamStorage_ItemParentIndex_System_Int32_"></a> ItemParentIndex\[int\]

```csharp
int ItemParentIndex[int Index] { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_FilesInStream_ICAMAPIFilesInStreamStorage_ItemSiblingIndex_System_Int32_"></a> ItemSiblingIndex\[int\]

```csharp
int ItemSiblingIndex[int Index] { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_FilesInStream_ICAMAPIFilesInStreamStorage_ItemType_System_Int32_"></a> ItemType\[int\]

```csharp
TFISStorageItemType ItemType[int Index] { get; }
```

#### Property Value

 [TFISStorageItemType](CAMAPI.FilesInStream.TFISStorageItemType.md)

### <a id="CAMAPI_FilesInStream_ICAMAPIFilesInStreamStorage_ItemUnCompressedSize_System_Int32_"></a> ItemUnCompressedSize\[int\]

```csharp
ulong ItemUnCompressedSize[int Index] { get; }
```

#### Property Value

 [ulong](https://learn.microsoft.com/dotnet/api/system.uint64)

### <a id="CAMAPI_FilesInStream_ICAMAPIFilesInStreamStorage_OpenMode"></a> OpenMode

```csharp
TFISStorageOpenMode OpenMode { get; }
```

#### Property Value

 [TFISStorageOpenMode](CAMAPI.FilesInStream.TFISStorageOpenMode.md)

### <a id="CAMAPI_FilesInStream_ICAMAPIFilesInStreamStorage_StorageFileName"></a> StorageFileName

```csharp
string StorageFileName { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMAPI_FilesInStream_ICAMAPIFilesInStreamStorage_Close_System_Boolean_"></a> Close\(bool\)

```csharp
void Close(bool Squash)
```

#### Parameters

`Squash` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_FilesInStream_ICAMAPIFilesInStreamStorage_ExtractFile_System_Int32_System_String_System_Boolean_"></a> ExtractFile\(int, string, bool\)

```csharp
void ExtractFile(int AFile, string DestinationPath, bool Overwrite)
```

#### Parameters

`AFile` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`DestinationPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Overwrite` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_FilesInStream_ICAMAPIFilesInStreamStorage_GetFileReadStream_System_Int32_"></a> GetFileReadStream\(int\)

```csharp
IStream GetFileReadStream(int AFileIndex)
```

#### Parameters

`AFileIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [IStream](CAMAPI.FilesInStream.IStream.md)

### <a id="CAMAPI_FilesInStream_ICAMAPIFilesInStreamStorage_GetFileSize_System_String_System_UInt64__"></a> GetFileSize\(string, out ulong\)

```csharp
TResultStatus GetFileSize(string FilePath, out ulong Size)
```

#### Parameters

`FilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Size` [ulong](https://learn.microsoft.com/dotnet/api/system.uint64)

#### Returns

 [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_FilesInStream_ICAMAPIFilesInStreamStorage_GetLastWriteTime_System_String_System_Double__"></a> GetLastWriteTime\(string, out double\)

```csharp
TResultStatus GetLastWriteTime(string FilePath, out double Time)
```

#### Parameters

`FilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Time` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_FilesInStream_ICAMAPIFilesInStreamStorage_IndexOfFullName_System_String_System_Int32_"></a> IndexOfFullName\(string, int\)

```csharp
int IndexOfFullName(string FullName, int AParent)
```

#### Parameters

`FullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`AParent` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_FilesInStream_ICAMAPIFilesInStreamStorage_IsFileExists_System_String_System_Boolean__"></a> IsFileExists\(string, out bool\)

```csharp
TResultStatus IsFileExists(string FilePath, out bool Exists)
```

#### Parameters

`FilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Exists` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_FilesInStream_ICAMAPIFilesInStreamStorage_Open_System_String_CAMAPI_FilesInStream_TFISStorageOpenMode_"></a> Open\(string, TFISStorageOpenMode\)

```csharp
TResultStatus Open(string StorageFileName, TFISStorageOpenMode OpenMode)
```

#### Parameters

`StorageFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`OpenMode` [TFISStorageOpenMode](CAMAPI.FilesInStream.TFISStorageOpenMode.md)

#### Returns

 [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_FilesInStream_ICAMAPIFilesInStreamStorage_OpenFileReadStream_System_String_CAMAPI_FilesInStream_IStream__"></a> OpenFileReadStream\(string, out IStream\)

```csharp
TResultStatus OpenFileReadStream(string FilePath, out IStream Stream)
```

#### Parameters

`FilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Stream` [IStream](CAMAPI.FilesInStream.IStream.md)

#### Returns

 [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_FilesInStream_ICAMAPIFilesInStreamStorage_OpenFileWriteStream_System_String_System_Boolean_CAMAPI_FilesInStream_TFISStorageCompressionType_System_Boolean_CAMAPI_FilesInStream_IStream__"></a> OpenFileWriteStream\(string, bool, TFISStorageCompressionType, bool, out IStream\)

```csharp
TResultStatus OpenFileWriteStream(string FilePath, bool CreateIfNotExists, TFISStorageCompressionType CompressionType, bool Overwrite, out IStream Stream)
```

#### Parameters

`FilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`CreateIfNotExists` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`CompressionType` [TFISStorageCompressionType](CAMAPI.FilesInStream.TFISStorageCompressionType.md)

`Overwrite` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`Stream` [IStream](CAMAPI.FilesInStream.IStream.md)

#### Returns

 [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_FilesInStream_ICAMAPIFilesInStreamStorage_ReadAllTextOfFile_System_Int32_System_String_System_String__"></a> ReadAllTextOfFile\(int, string, out string\)

```csharp
TResultStatus ReadAllTextOfFile(int AFileIndex, string EncodingName, out string resStr)
```

#### Parameters

`AFileIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`EncodingName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`resStr` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

