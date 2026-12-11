# <a id="CAMIPC_GeomModel_ICamIpcPmiAssociationList"></a> Interface ICamIpcPmiAssociationList

Namespace: [CAMIPC.GeomModel](CAMIPC.GeomModel.md)  
Assembly: CAMIPC.GeomModel.dll  

```csharp
[Guid("2A273BAD-72FE-4065-BA3C-BFBE7D4D4A95")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcPmiAssociationList
```

## Properties

### <a id="CAMIPC_GeomModel_ICamIpcPmiAssociationList_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMIPC_GeomModel_ICamIpcPmiAssociationList_GetAssociation_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetAssociation\(int, ref TExecuteContext\)

```csharp
ICamIpcPmiAssociation GetAssociation(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcPmiAssociation](CAMIPC.GeomModel.ICamIpcPmiAssociation.md)

### <a id="CAMIPC_GeomModel_ICamIpcPmiAssociationList_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

