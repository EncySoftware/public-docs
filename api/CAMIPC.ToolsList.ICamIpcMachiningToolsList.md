# <a id="CAMIPC_ToolsList_ICamIpcMachiningToolsList"></a> Interface ICamIpcMachiningToolsList

Namespace: [CAMIPC.ToolsList](CAMIPC.ToolsList.md)  
Assembly: CAMIPC.ToolsList.dll  

```csharp
[Guid("0E64E645-1D06-4155-BDFE-7343AE13FC1C")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcMachiningToolsList
```

## Properties

### <a id="CAMIPC_ToolsList_ICamIpcMachiningToolsList_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ToolsList_ICamIpcMachiningToolsList_ToolInfo_System_Int32_"></a> ToolInfo\[int\]

```csharp
ICamIpcMachiningToolInfo ToolInfo[int Index] { get; }
```

#### Property Value

 [ICamIpcMachiningToolInfo](CAMIPC.ToolsList.ICamIpcMachiningToolInfo.md)

## Methods

### <a id="CAMIPC_ToolsList_ICamIpcMachiningToolsList_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

