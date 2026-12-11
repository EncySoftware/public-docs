# <a id="AssemblyLoaderTypes_IMethodInfo"></a> Interface IMethodInfo

Namespace: [AssemblyLoaderTypes](AssemblyLoaderTypes.md)  
Assembly: AssemblyLoaderTypes.dll  

```csharp
[Guid("3B2A423A-6DF4-4360-A9BF-C1B45AD18556")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IMethodInfo
```

## Properties

### <a id="AssemblyLoaderTypes_IMethodInfo_ReturnType"></a> ReturnType

```csharp
string ReturnType { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="AssemblyLoaderTypes_IMethodInfo_Invoke_AssemblyLoaderTypes_IDotNetObjectWrapper_AssemblyLoaderTypes_IDotNetObjectWrapper_"></a> Invoke\(IDotNetObjectWrapper, IDotNetObjectWrapper\)

```csharp
IDotNetObjectWrapper Invoke(IDotNetObjectWrapper obj, IDotNetObjectWrapper param)
```

#### Parameters

`obj` [IDotNetObjectWrapper](AssemblyLoaderTypes.IDotNetObjectWrapper.md)

`param` [IDotNetObjectWrapper](AssemblyLoaderTypes.IDotNetObjectWrapper.md)

#### Returns

 [IDotNetObjectWrapper](AssemblyLoaderTypes.IDotNetObjectWrapper.md)

