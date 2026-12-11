# <a id="CAMAPI_DotnetHelper_ExtensionProjectContextHelper"></a> Class ExtensionProjectContextHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

```csharp
public static class ExtensionProjectContextHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionProjectContextHelper](CAMAPI.DotnetHelper.ExtensionProjectContextHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ExtensionProjectContextHelper_GetFileNameInSnapshot_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionProjectSaveContext__System_String_"></a> GetFileNameInSnapshot\(ComWrapper<ICamApiExtensionProjectSaveContext\>, string\)

```csharp
public static string GetFileNameInSnapshot(this ComWrapper<ICamApiExtensionProjectSaveContext> context, string purpose)
```

#### Parameters

`context` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionProjectSaveContext](CAMAPI.Extensions.ICamApiExtensionProjectSaveContext.md)\>

`purpose` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionProjectContextHelper_GetFileNameInSnapshot_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionProjectLoadContext__System_String_"></a> GetFileNameInSnapshot\(ComWrapper<ICamApiExtensionProjectLoadContext\>, string\)

```csharp
public static string GetFileNameInSnapshot(this ComWrapper<ICamApiExtensionProjectLoadContext> context, string purpose)
```

#### Parameters

`context` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionProjectLoadContext](CAMAPI.Extensions.ICamApiExtensionProjectLoadContext.md)\>

`purpose` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionProjectContextHelper_GetFileReadStream_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionProjectLoadContext__System_String_"></a> GetFileReadStream\(ComWrapper<ICamApiExtensionProjectLoadContext\>, string\)

```csharp
public static Stream GetFileReadStream(this ComWrapper<ICamApiExtensionProjectLoadContext> context, string fileName)
```

#### Parameters

`context` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionProjectLoadContext](CAMAPI.Extensions.ICamApiExtensionProjectLoadContext.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [Stream](https://learn.microsoft.com/dotnet/api/system.io.stream)

### <a id="CAMAPI_DotnetHelper_ExtensionProjectContextHelper_GetFileWriteStream_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionProjectSaveContext__System_String_System_String_"></a> GetFileWriteStream\(ComWrapper<ICamApiExtensionProjectSaveContext\>, string, string\)

```csharp
public static (Stream Stream, string ActualFileName) GetFileWriteStream(this ComWrapper<ICamApiExtensionProjectSaveContext> context, string desiredInnerFileName, string purpose)
```

#### Parameters

`context` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionProjectSaveContext](CAMAPI.Extensions.ICamApiExtensionProjectSaveContext.md)\>

`desiredInnerFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`purpose` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 \([Stream](https://learn.microsoft.com/dotnet/api/system.io.stream) [Stream](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.io.stream,system.string\-.stream), [string](https://learn.microsoft.com/dotnet/api/system.string) [ActualFileName](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.io.stream,system.string\-.actualfilename)\)

### <a id="CAMAPI_DotnetHelper_ExtensionProjectContextHelper_GetFileWriteStream_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionProjectSaveContext__System_String_System_String_CAMAPI_Extensions_TExtensionFileCompression_"></a> GetFileWriteStream\(ComWrapper<ICamApiExtensionProjectSaveContext\>, string, string, TExtensionFileCompression\)

```csharp
public static (Stream Stream, string ActualFileName) GetFileWriteStream(this ComWrapper<ICamApiExtensionProjectSaveContext> context, string desiredInnerFileName, string purpose, TExtensionFileCompression compression)
```

#### Parameters

`context` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionProjectSaveContext](CAMAPI.Extensions.ICamApiExtensionProjectSaveContext.md)\>

`desiredInnerFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`purpose` [string](https://learn.microsoft.com/dotnet/api/system.string)

`compression` [TExtensionFileCompression](CAMAPI.Extensions.TExtensionFileCompression.md)

#### Returns

 \([Stream](https://learn.microsoft.com/dotnet/api/system.io.stream) [Stream](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.io.stream,system.string\-.stream), [string](https://learn.microsoft.com/dotnet/api/system.string) [ActualFileName](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.io.stream,system.string\-.actualfilename)\)

### <a id="CAMAPI_DotnetHelper_ExtensionProjectContextHelper_IncludeFileToSnapshot_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionProjectSaveContext__System_String_"></a> IncludeFileToSnapshot\(ComWrapper<ICamApiExtensionProjectSaveContext\>, string\)

```csharp
public static void IncludeFileToSnapshot(this ComWrapper<ICamApiExtensionProjectSaveContext> context, string fileName)
```

#### Parameters

`context` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionProjectSaveContext](CAMAPI.Extensions.ICamApiExtensionProjectSaveContext.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionProjectContextHelper_IsAutosave_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionProjectSaveContext__"></a> IsAutosave\(ComWrapper<ICamApiExtensionProjectSaveContext\>\)

```csharp
public static bool IsAutosave(this ComWrapper<ICamApiExtensionProjectSaveContext> context)
```

#### Parameters

`context` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionProjectSaveContext](CAMAPI.Extensions.ICamApiExtensionProjectSaveContext.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ExtensionProjectContextHelper_IsNewPlacement_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionProjectSaveContext__"></a> IsNewPlacement\(ComWrapper<ICamApiExtensionProjectSaveContext\>\)

```csharp
public static bool IsNewPlacement(this ComWrapper<ICamApiExtensionProjectSaveContext> context)
```

#### Parameters

`context` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionProjectSaveContext](CAMAPI.Extensions.ICamApiExtensionProjectSaveContext.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ExtensionProjectContextHelper_IsUsualProjectSave_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionProjectSaveContext__"></a> IsUsualProjectSave\(ComWrapper<ICamApiExtensionProjectSaveContext\>\)

```csharp
public static bool IsUsualProjectSave(this ComWrapper<ICamApiExtensionProjectSaveContext> context)
```

#### Parameters

`context` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionProjectSaveContext](CAMAPI.Extensions.ICamApiExtensionProjectSaveContext.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ExtensionProjectContextHelper_ProjectDocumentId_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionProjectInitializationContext__"></a> ProjectDocumentId\(ComWrapper<ICamApiExtensionProjectInitializationContext\>\)

```csharp
public static string ProjectDocumentId(this ComWrapper<ICamApiExtensionProjectInitializationContext> context)
```

#### Parameters

`context` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionProjectInitializationContext](CAMAPI.Extensions.ICamApiExtensionProjectInitializationContext.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionProjectContextHelper_ProjectDocumentId_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionProjectFinalizationContext__"></a> ProjectDocumentId\(ComWrapper<ICamApiExtensionProjectFinalizationContext\>\)

```csharp
public static string ProjectDocumentId(this ComWrapper<ICamApiExtensionProjectFinalizationContext> context)
```

#### Parameters

`context` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionProjectFinalizationContext](CAMAPI.Extensions.ICamApiExtensionProjectFinalizationContext.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionProjectContextHelper_ProjectDocumentId_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionProjectSaveContext__"></a> ProjectDocumentId\(ComWrapper<ICamApiExtensionProjectSaveContext\>\)

```csharp
public static string ProjectDocumentId(this ComWrapper<ICamApiExtensionProjectSaveContext> context)
```

#### Parameters

`context` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionProjectSaveContext](CAMAPI.Extensions.ICamApiExtensionProjectSaveContext.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionProjectContextHelper_ProjectDocumentId_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionProjectLoadContext__"></a> ProjectDocumentId\(ComWrapper<ICamApiExtensionProjectLoadContext\>\)

```csharp
public static string ProjectDocumentId(this ComWrapper<ICamApiExtensionProjectLoadContext> context)
```

#### Parameters

`context` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionProjectLoadContext](CAMAPI.Extensions.ICamApiExtensionProjectLoadContext.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionProjectContextHelper_ProjectInstance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionProjectInitializationContext__"></a> ProjectInstance\(ComWrapper<ICamApiExtensionProjectInitializationContext\>\)

```csharp
public static ComWrapper<ICamApiProject> ProjectInstance(this ComWrapper<ICamApiExtensionProjectInitializationContext> context)
```

#### Parameters

`context` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionProjectInitializationContext](CAMAPI.Extensions.ICamApiExtensionProjectInitializationContext.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProject](CAMAPI.Project.ICamApiProject.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionProjectContextHelper_ProjectInstance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionProjectFinalizationContext__"></a> ProjectInstance\(ComWrapper<ICamApiExtensionProjectFinalizationContext\>\)

```csharp
public static ComWrapper<ICamApiProject> ProjectInstance(this ComWrapper<ICamApiExtensionProjectFinalizationContext> context)
```

#### Parameters

`context` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionProjectFinalizationContext](CAMAPI.Extensions.ICamApiExtensionProjectFinalizationContext.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProject](CAMAPI.Project.ICamApiProject.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionProjectContextHelper_ProjectInstance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionProjectSaveContext__"></a> ProjectInstance\(ComWrapper<ICamApiExtensionProjectSaveContext\>\)

```csharp
public static ComWrapper<ICamApiProject> ProjectInstance(this ComWrapper<ICamApiExtensionProjectSaveContext> context)
```

#### Parameters

`context` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionProjectSaveContext](CAMAPI.Extensions.ICamApiExtensionProjectSaveContext.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProject](CAMAPI.Project.ICamApiProject.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionProjectContextHelper_ProjectInstance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionProjectLoadContext__"></a> ProjectInstance\(ComWrapper<ICamApiExtensionProjectLoadContext\>\)

```csharp
public static ComWrapper<ICamApiProject> ProjectInstance(this ComWrapper<ICamApiExtensionProjectLoadContext> context)
```

#### Parameters

`context` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionProjectLoadContext](CAMAPI.Extensions.ICamApiExtensionProjectLoadContext.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProject](CAMAPI.Project.ICamApiProject.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionProjectContextHelper_ProjectInstanceId_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionProjectInitializationContext__"></a> ProjectInstanceId\(ComWrapper<ICamApiExtensionProjectInitializationContext\>\)

```csharp
public static ulong ProjectInstanceId(this ComWrapper<ICamApiExtensionProjectInitializationContext> context)
```

#### Parameters

`context` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionProjectInitializationContext](CAMAPI.Extensions.ICamApiExtensionProjectInitializationContext.md)\>

#### Returns

 [ulong](https://learn.microsoft.com/dotnet/api/system.uint64)

### <a id="CAMAPI_DotnetHelper_ExtensionProjectContextHelper_ProjectInstanceId_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionProjectFinalizationContext__"></a> ProjectInstanceId\(ComWrapper<ICamApiExtensionProjectFinalizationContext\>\)

```csharp
public static ulong ProjectInstanceId(this ComWrapper<ICamApiExtensionProjectFinalizationContext> context)
```

#### Parameters

`context` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionProjectFinalizationContext](CAMAPI.Extensions.ICamApiExtensionProjectFinalizationContext.md)\>

#### Returns

 [ulong](https://learn.microsoft.com/dotnet/api/system.uint64)

### <a id="CAMAPI_DotnetHelper_ExtensionProjectContextHelper_ProjectInstanceId_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionProjectSaveContext__"></a> ProjectInstanceId\(ComWrapper<ICamApiExtensionProjectSaveContext\>\)

```csharp
public static ulong ProjectInstanceId(this ComWrapper<ICamApiExtensionProjectSaveContext> context)
```

#### Parameters

`context` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionProjectSaveContext](CAMAPI.Extensions.ICamApiExtensionProjectSaveContext.md)\>

#### Returns

 [ulong](https://learn.microsoft.com/dotnet/api/system.uint64)

### <a id="CAMAPI_DotnetHelper_ExtensionProjectContextHelper_ProjectInstanceId_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionProjectLoadContext__"></a> ProjectInstanceId\(ComWrapper<ICamApiExtensionProjectLoadContext\>\)

```csharp
public static ulong ProjectInstanceId(this ComWrapper<ICamApiExtensionProjectLoadContext> context)
```

#### Parameters

`context` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionProjectLoadContext](CAMAPI.Extensions.ICamApiExtensionProjectLoadContext.md)\>

#### Returns

 [ulong](https://learn.microsoft.com/dotnet/api/system.uint64)

### <a id="CAMAPI_DotnetHelper_ExtensionProjectContextHelper_SaveMode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionProjectSaveContext__"></a> SaveMode\(ComWrapper<ICamApiExtensionProjectSaveContext\>\)

```csharp
public static string SaveMode(this ComWrapper<ICamApiExtensionProjectSaveContext> context)
```

#### Parameters

`context` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionProjectSaveContext](CAMAPI.Extensions.ICamApiExtensionProjectSaveContext.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionProjectContextHelper_TryGetFileNameInSnapshot_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionProjectSaveContext__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFileNameInSnapshot\(ComWrapper<ICamApiExtensionProjectSaveContext\>, string, out TResultStatus\)

```csharp
public static string TryGetFileNameInSnapshot(this ComWrapper<ICamApiExtensionProjectSaveContext> context, string purpose, out TResultStatus status)
```

#### Parameters

`context` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionProjectSaveContext](CAMAPI.Extensions.ICamApiExtensionProjectSaveContext.md)\>

`purpose` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionProjectContextHelper_TryGetFileNameInSnapshot_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionProjectLoadContext__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFileNameInSnapshot\(ComWrapper<ICamApiExtensionProjectLoadContext\>, string, out TResultStatus\)

```csharp
public static string TryGetFileNameInSnapshot(this ComWrapper<ICamApiExtensionProjectLoadContext> context, string purpose, out TResultStatus status)
```

#### Parameters

`context` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionProjectLoadContext](CAMAPI.Extensions.ICamApiExtensionProjectLoadContext.md)\>

`purpose` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionProjectContextHelper_TryGetFileReadStream_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionProjectLoadContext__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFileReadStream\(ComWrapper<ICamApiExtensionProjectLoadContext\>, string, out TResultStatus\)

```csharp
public static Stream? TryGetFileReadStream(this ComWrapper<ICamApiExtensionProjectLoadContext> context, string fileName, out TResultStatus status)
```

#### Parameters

`context` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionProjectLoadContext](CAMAPI.Extensions.ICamApiExtensionProjectLoadContext.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [Stream](https://learn.microsoft.com/dotnet/api/system.io.stream)?

### <a id="CAMAPI_DotnetHelper_ExtensionProjectContextHelper_TryGetFileWriteStream_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionProjectSaveContext__System_String_System_String_System_String__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFileWriteStream\(ComWrapper<ICamApiExtensionProjectSaveContext\>, string, string, out string, out TResultStatus\)

```csharp
public static Stream? TryGetFileWriteStream(this ComWrapper<ICamApiExtensionProjectSaveContext> context, string desiredInnerFileName, string purpose, out string actualFileName, out TResultStatus status)
```

#### Parameters

`context` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionProjectSaveContext](CAMAPI.Extensions.ICamApiExtensionProjectSaveContext.md)\>

`desiredInnerFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`purpose` [string](https://learn.microsoft.com/dotnet/api/system.string)

`actualFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [Stream](https://learn.microsoft.com/dotnet/api/system.io.stream)?

### <a id="CAMAPI_DotnetHelper_ExtensionProjectContextHelper_TryGetFileWriteStream_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionProjectSaveContext__System_String_System_String_CAMAPI_Extensions_TExtensionFileCompression_System_String__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFileWriteStream\(ComWrapper<ICamApiExtensionProjectSaveContext\>, string, string, TExtensionFileCompression, out string, out TResultStatus\)

```csharp
public static Stream? TryGetFileWriteStream(this ComWrapper<ICamApiExtensionProjectSaveContext> context, string desiredInnerFileName, string purpose, TExtensionFileCompression compression, out string actualFileName, out TResultStatus status)
```

#### Parameters

`context` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionProjectSaveContext](CAMAPI.Extensions.ICamApiExtensionProjectSaveContext.md)\>

`desiredInnerFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`purpose` [string](https://learn.microsoft.com/dotnet/api/system.string)

`compression` [TExtensionFileCompression](CAMAPI.Extensions.TExtensionFileCompression.md)

`actualFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [Stream](https://learn.microsoft.com/dotnet/api/system.io.stream)?

### <a id="CAMAPI_DotnetHelper_ExtensionProjectContextHelper_TryIncludeFileToSnapshot_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionProjectSaveContext__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TryIncludeFileToSnapshot\(ComWrapper<ICamApiExtensionProjectSaveContext\>, string, out TResultStatus\)

```csharp
public static void TryIncludeFileToSnapshot(this ComWrapper<ICamApiExtensionProjectSaveContext> context, string fileName, out TResultStatus status)
```

#### Parameters

`context` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionProjectSaveContext](CAMAPI.Extensions.ICamApiExtensionProjectSaveContext.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

