# <a id="CAMAPI_DotnetHelper_CustomAttributesLibraryHelper"></a> Class CustomAttributesLibraryHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCustomAttributesLibrary](CAMAPI.CustomAttributes.ICamApiCustomAttributesLibrary.md)

```csharp
public static class CustomAttributesLibraryHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CustomAttributesLibraryHelper](CAMAPI.DotnetHelper.CustomAttributesLibraryHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CustomAttributesLibraryHelper_Attributes_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesLibrary__"></a> Attributes\(ComWrapper<ICamApiCustomAttributesLibrary\>\)

Attributes collection of the library.

```csharp
public static ComWrapper<ICamApiCustomAttributesCollection> Attributes(this ComWrapper<ICamApiCustomAttributesLibrary> lib)
```

#### Parameters

`lib` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesLibrary](CAMAPI.CustomAttributes.ICamApiCustomAttributesLibrary.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesCollection](CAMAPI.CustomAttributes.ICamApiCustomAttributesCollection.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesLibraryHelper_FileName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesLibrary__"></a> FileName\(ComWrapper<ICamApiCustomAttributesLibrary\>\)

The library file path.

```csharp
public static string FileName(this ComWrapper<ICamApiCustomAttributesLibrary> lib)
```

#### Parameters

`lib` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesLibrary](CAMAPI.CustomAttributes.ICamApiCustomAttributesLibrary.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CustomAttributesLibraryHelper_InFileUpdateStamp_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesLibrary__"></a> InFileUpdateStamp\(ComWrapper<ICamApiCustomAttributesLibrary\>\)

The library state stamp just after it loaded or saved to file.

```csharp
public static long InFileUpdateStamp(this ComWrapper<ICamApiCustomAttributesLibrary> lib)
```

#### Parameters

`lib` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesLibrary](CAMAPI.CustomAttributes.ICamApiCustomAttributesLibrary.md)\>

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMAPI_DotnetHelper_CustomAttributesLibraryHelper_LibraryID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesLibrary__"></a> LibraryID\(ComWrapper<ICamApiCustomAttributesLibrary\>\)

Global unique library ID.

```csharp
public static Guid LibraryID(this ComWrapper<ICamApiCustomAttributesLibrary> lib)
```

#### Parameters

`lib` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesLibrary](CAMAPI.CustomAttributes.ICamApiCustomAttributesLibrary.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_CustomAttributesLibraryHelper_LibraryVersion_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesLibrary__"></a> LibraryVersion\(ComWrapper<ICamApiCustomAttributesLibrary\>\)

Version of library file. Incremented each time the library file changed.

```csharp
public static int LibraryVersion(this ComWrapper<ICamApiCustomAttributesLibrary> lib)
```

#### Parameters

`lib` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesLibrary](CAMAPI.CustomAttributes.ICamApiCustomAttributesLibrary.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_CustomAttributesLibraryHelper_UpdateStamp_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesLibrary__"></a> UpdateStamp\(ComWrapper<ICamApiCustomAttributesLibrary\>\)

Stamp of the library state. Helps to detect changes.

```csharp
public static long UpdateStamp(this ComWrapper<ICamApiCustomAttributesLibrary> lib)
```

#### Parameters

`lib` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesLibrary](CAMAPI.CustomAttributes.ICamApiCustomAttributesLibrary.md)\>

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

