# <a id="AssemblyLoaderTypes_IAssemblyLoadContext"></a> Interface IAssemblyLoadContext

Namespace: [AssemblyLoaderTypes](AssemblyLoaderTypes.md)  
Assembly: AssemblyLoaderTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("54149C13-D5BD-4FB4-83FD-092592AC0F68")]
public interface IAssemblyLoadContext
```

## Methods

### <a id="AssemblyLoaderTypes_IAssemblyLoadContext_Load"></a> Load\(\)

```csharp
IAssemblyWrapper Load()
```

#### Returns

 [IAssemblyWrapper](AssemblyLoaderTypes.IAssemblyWrapper.md)

### <a id="AssemblyLoaderTypes_IAssemblyLoadContext_LoadFromStream_AssemblyLoaderTypes_IStream_"></a> LoadFromStream\(IStream\)

```csharp
IAssemblyWrapper LoadFromStream(IStream assembly)
```

#### Parameters

`assembly` [IStream](AssemblyLoaderTypes.IStream.md)

#### Returns

 [IAssemblyWrapper](AssemblyLoaderTypes.IAssemblyWrapper.md)

### <a id="AssemblyLoaderTypes_IAssemblyLoadContext_Unload"></a> Unload\(\)

```csharp
void Unload()
```

