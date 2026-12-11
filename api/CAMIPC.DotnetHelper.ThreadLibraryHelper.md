# <a id="CAMIPC_DotnetHelper_ThreadLibraryHelper"></a> Class ThreadLibraryHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcThreadLibrary](CAMIPC.Libraries.ICamIpcThreadLibrary.md)

```csharp
public static class ThreadLibraryHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ThreadLibraryHelper](CAMIPC.DotnetHelper.ThreadLibraryHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ThreadLibraryHelper_AsThreadLibrary_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Libraries_ICamIpcLibrary__"></a> AsThreadLibrary\(ComWrapper<ICamIpcLibrary\>\)

Thread library of a library of kind clkThreads; null for a library of another kind

```csharp
public static ComWrapper<ICamIpcThreadLibrary> AsThreadLibrary(this ComWrapper<ICamIpcLibrary> libraryCom)
```

#### Parameters

`libraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcLibrary](CAMIPC.Libraries.ICamIpcLibrary.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcThreadLibrary](CAMIPC.Libraries.ICamIpcThreadLibrary.md)\>

### <a id="CAMIPC_DotnetHelper_ThreadLibraryHelper_EnumerateThreads_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Libraries_ICamIpcThreadLibrary__"></a> EnumerateThreads\(ComWrapper<ICamIpcThreadLibrary\>\)

Enumerate the threads of the library in the order of the file, as CAM keeps the library in memory: with the
unsaved edits of the thread library window. Throws on error. Each wrapper is disposed on the next step of the
enumeration: use it inside the loop, a wrapper kept after it (ToList) holds a released object

```csharp
public static IEnumerable<ComWrapper<ICamIpcThread>> EnumerateThreads(this ComWrapper<ICamIpcThreadLibrary> libraryCom)
```

#### Parameters

`libraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcThreadLibrary](CAMIPC.Libraries.ICamIpcThreadLibrary.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcThread](CAMIPC.Libraries.ICamIpcThread.md)\>\>

