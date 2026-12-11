# <a id="CAMAPI_MachiningToolsImportHelper_NativeLibLoader"></a> Class NativeLibLoader

Namespace: [CAMAPI.MachiningToolsImportHelper](CAMAPI.MachiningToolsImportHelper.md)  
Assembly: STMachiningToolsImportHelper.dll  

```csharp
public static class NativeLibLoader
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[NativeLibLoader](CAMAPI.MachiningToolsImportHelper.NativeLibLoader.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_MachiningToolsImportHelper_NativeLibLoader_FreeDll_System_IntPtr_"></a> FreeDll\(nint\)

```csharp
public static void FreeDll(nint handle)
```

#### Parameters

`handle` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

### <a id="CAMAPI_MachiningToolsImportHelper_NativeLibLoader_GetProc__1_System_IntPtr_System_String_"></a> GetProc<delegateT\>\(nint, string\)

```csharp
public static delegateT GetProc<delegateT>(nint dllHandle, string procName) where delegateT : class
```

#### Parameters

`dllHandle` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

`procName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 delegateT

#### Type Parameters

`delegateT` 

### <a id="CAMAPI_MachiningToolsImportHelper_NativeLibLoader_LoadDll_System_String_"></a> LoadDll\(string\)

```csharp
public static nint LoadDll(string libName)
```

#### Parameters

`libName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

### <a id="CAMAPI_MachiningToolsImportHelper_NativeLibLoader_LoadDll_System_String_System_Int32__"></a> LoadDll\(string, out int\)

```csharp
public static nint LoadDll(string libName, out int errorCode)
```

#### Parameters

`libName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`errorCode` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

