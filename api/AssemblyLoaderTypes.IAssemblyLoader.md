# <a id="AssemblyLoaderTypes_IAssemblyLoader"></a> Interface IAssemblyLoader

Namespace: [AssemblyLoaderTypes](AssemblyLoaderTypes.md)  
Assembly: AssemblyLoaderTypes.dll  

```csharp
[Guid("8D1C5D7D-5BD2-4187-B575-DABC8F759810")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IAssemblyLoader
```

## Methods

### <a id="AssemblyLoaderTypes_IAssemblyLoader_CreateLoadContext_System_String_"></a> CreateLoadContext\(string\)

```csharp
IAssemblyLoadContext CreateLoadContext(string assemblyFile)
```

#### Parameters

`assemblyFile` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IAssemblyLoadContext](AssemblyLoaderTypes.IAssemblyLoadContext.md)

### <a id="AssemblyLoaderTypes_IAssemblyLoader_Load_System_String_"></a> Load\(string\)

```csharp
IAssemblyWrapper Load(string assemblyFile)
```

#### Parameters

`assemblyFile` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IAssemblyWrapper](AssemblyLoaderTypes.IAssemblyWrapper.md)

### <a id="AssemblyLoaderTypes_IAssemblyLoader_LoadFromStream_AssemblyLoaderTypes_IStream_"></a> LoadFromStream\(IStream\)

```csharp
IAssemblyWrapper LoadFromStream(IStream assembly)
```

#### Parameters

`assembly` [IStream](AssemblyLoaderTypes.IStream.md)

#### Returns

 [IAssemblyWrapper](AssemblyLoaderTypes.IAssemblyWrapper.md)

