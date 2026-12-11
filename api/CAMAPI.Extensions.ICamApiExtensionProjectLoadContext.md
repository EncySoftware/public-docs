# <a id="CAMAPI_Extensions_ICamApiExtensionProjectLoadContext"></a> Interface ICamApiExtensionProjectLoadContext

Namespace: [CAMAPI.Extensions](CAMAPI.Extensions.md)  
Assembly: CAMAPI.Extensions.dll  

```csharp
[Guid("B7E26482-EDC1-4964-A4CA-792321842E4B")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiExtensionProjectLoadContext
```

## Properties

### <a id="CAMAPI_Extensions_ICamApiExtensionProjectLoadContext_ProjectDocumentId"></a> ProjectDocumentId

```csharp
string ProjectDocumentId { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_ICamApiExtensionProjectLoadContext_ProjectInstance"></a> ProjectInstance

```csharp
ICamApiProject ProjectInstance { get; }
```

#### Property Value

 [ICamApiProject](CAMAPI.Project.ICamApiProject.md)

### <a id="CAMAPI_Extensions_ICamApiExtensionProjectLoadContext_ProjectInstanceId"></a> ProjectInstanceId

```csharp
ulong ProjectInstanceId { get; }
```

#### Property Value

 [ulong](https://learn.microsoft.com/dotnet/api/system.uint64)

## Methods

### <a id="CAMAPI_Extensions_ICamApiExtensionProjectLoadContext_GetFileNameInSnapshot_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetFileNameInSnapshot\(string, out TResultStatus\)

```csharp
string GetFileNameInSnapshot(string Purpose, out TResultStatus ResultStatus)
```

#### Parameters

`Purpose` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_ICamApiExtensionProjectLoadContext_GetFileReadStream_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetFileReadStream\(string, out TResultStatus\)

```csharp
IStream GetFileReadStream(string FileName, out TResultStatus ResultStatus)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IStream](CAMAPI.Extensions.IStream.md)

