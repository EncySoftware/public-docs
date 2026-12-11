# <a id="CAMIPC_ToolAssemblies_ICamIpcToolComponentList"></a> Interface ICamIpcToolComponentList

Namespace: [CAMIPC.ToolAssemblies](CAMIPC.ToolAssemblies.md)  
Assembly: CAMIPC.ToolAssemblies.dll  

```csharp
[Guid("EE905D93-74E5-4B26-864B-9468AFF58938")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcToolComponentList
```

## Properties

### <a id="CAMIPC_ToolAssemblies_ICamIpcToolComponentList_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ToolAssemblies_ICamIpcToolComponentList_Item_System_Int32_"></a> Item\[int\]

```csharp
ICamIpcToolComponent Item[int Index] { get; }
```

#### Property Value

 [ICamIpcToolComponent](CAMIPC.ToolAssemblies.ICamIpcToolComponent.md)

## Methods

### <a id="CAMIPC_ToolAssemblies_ICamIpcToolComponentList_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

