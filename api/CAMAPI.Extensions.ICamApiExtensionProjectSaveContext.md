# <a id="CAMAPI_Extensions_ICamApiExtensionProjectSaveContext"></a> Interface ICamApiExtensionProjectSaveContext

Namespace: [CAMAPI.Extensions](CAMAPI.Extensions.md)  
Assembly: CAMAPI.Extensions.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("78D3E267-275A-4288-AE1A-57E4D823F025")]
public interface ICamApiExtensionProjectSaveContext
```

## Properties

### <a id="CAMAPI_Extensions_ICamApiExtensionProjectSaveContext_IsNewPlacement"></a> IsNewPlacement

```csharp
bool IsNewPlacement { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Extensions_ICamApiExtensionProjectSaveContext_ProjectDocumentId"></a> ProjectDocumentId

```csharp
string ProjectDocumentId { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_ICamApiExtensionProjectSaveContext_ProjectInstance"></a> ProjectInstance

```csharp
ICamApiProject ProjectInstance { get; }
```

#### Property Value

 [ICamApiProject](CAMAPI.Project.ICamApiProject.md)

### <a id="CAMAPI_Extensions_ICamApiExtensionProjectSaveContext_ProjectInstanceId"></a> ProjectInstanceId

```csharp
ulong ProjectInstanceId { get; }
```

#### Property Value

 [ulong](https://learn.microsoft.com/dotnet/api/system.uint64)

### <a id="CAMAPI_Extensions_ICamApiExtensionProjectSaveContext_SaveMode"></a> SaveMode

```csharp
string SaveMode { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMAPI_Extensions_ICamApiExtensionProjectSaveContext_GetFileNameInSnapshot_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetFileNameInSnapshot\(string, out TResultStatus\)

```csharp
string GetFileNameInSnapshot(string Purpose, out TResultStatus ResultStatus)
```

#### Parameters

`Purpose` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_ICamApiExtensionProjectSaveContext_GetFileWriteStream_System_String_System_String_CAMAPI_Extensions_TExtensionFileCompression_System_String__CAMAPI_ResultStatus_TResultStatus__"></a> GetFileWriteStream\(string, string, TExtensionFileCompression, out string, out TResultStatus\)

```csharp
IStream GetFileWriteStream(string DesiredInnerFileName, string Purpose, TExtensionFileCompression Compression, out string ActualFileName, out TResultStatus ResultStatus)
```

#### Parameters

`DesiredInnerFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Purpose` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Compression` [TExtensionFileCompression](CAMAPI.Extensions.TExtensionFileCompression.md)

`ActualFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IStream](CAMAPI.Extensions.IStream.md)

### <a id="CAMAPI_Extensions_ICamApiExtensionProjectSaveContext_IncludeFileToSnapshot_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> IncludeFileToSnapshot\(string, out TResultStatus\)

```csharp
void IncludeFileToSnapshot(string FileName, out TResultStatus ResultStatus)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

