# <a id="CAMIPC_DotnetHelper_LibrariesHelper"></a> Class LibrariesHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcLibraries](CAMIPC.Libraries.ICamIpcLibraries.md) — the libraries of CAM

```csharp
public static class LibrariesHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[LibrariesHelper](CAMIPC.DotnetHelper.LibrariesHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_LibrariesHelper_EnumerateLibraries_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Libraries_ICamIpcLibraries__CAMAPI_Libraries_TCamApiLibraryKind_"></a> EnumerateLibraries\(ComWrapper<ICamIpcLibraries\>, TCamApiLibraryKind\)

Enumerate the libraries of the list of the kind: the libraries of the folder of the kind and the libraries the
user added from other folders. Throws on error. Each wrapper is disposed on the next step of the enumeration:
use it inside the loop, a wrapper kept after it (ToList) holds a released object

```csharp
public static IEnumerable<ComWrapper<ICamIpcLibrary>> EnumerateLibraries(this ComWrapper<ICamIpcLibraries> librariesCom, TCamApiLibraryKind kind)
```

#### Parameters

`librariesCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcLibraries](CAMIPC.Libraries.ICamIpcLibraries.md)\>

`kind` [TCamApiLibraryKind](CAMAPI.Libraries.TCamApiLibraryKind.md)

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcLibrary](CAMIPC.Libraries.ICamIpcLibrary.md)\>\>

### <a id="CAMIPC_DotnetHelper_LibrariesHelper_GetLibraries_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> GetLibraries\(ComWrapper<ICamIpcApplication\>\)

Return the libraries of CAM, the singleton extension Extension.Helper.Libraries

```csharp
public static ComWrapper<ICamIpcLibraries> GetLibraries(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcLibraries](CAMIPC.Libraries.ICamIpcLibraries.md)\>

