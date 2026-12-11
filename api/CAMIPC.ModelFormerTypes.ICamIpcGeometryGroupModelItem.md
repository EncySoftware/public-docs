# <a id="CAMIPC_ModelFormerTypes_ICamIpcGeometryGroupModelItem"></a> Interface ICamIpcGeometryGroupModelItem

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("F9C205B9-6068-4062-858E-13EB67260F20")]
public interface ICamIpcGeometryGroupModelItem
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcGeometryGroupModelItem_SubItemCount"></a> SubItemCount

```csharp
int SubItemCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcGeometryGroupModelItem_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcGeometryGroupModelItem_GetSubItem_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSubItem\(int, ref TExecuteContext\)

```csharp
ICamIpcModelItem GetSubItem(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcGeometryGroupModelItem_RemoveSubItem_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> RemoveSubItem\(int, ref TExecuteContext\)

```csharp
void RemoveSubItem(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

