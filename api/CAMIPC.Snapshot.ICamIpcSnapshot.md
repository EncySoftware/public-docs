# <a id="CAMIPC_Snapshot_ICamIpcSnapshot"></a> Interface ICamIpcSnapshot

Namespace: [CAMIPC.Snapshot](CAMIPC.Snapshot.md)  
Assembly: CAMIPC.Snapshot.dll  

```csharp
[Guid("32305339-B5F3-4F1F-88ED-87153041B2E0")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcSnapshot
```

## Methods

### <a id="CAMIPC_Snapshot_ICamIpcSnapshot_GetCreationTime_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCreationTime\(ref TExecuteContext\)

```csharp
_FILETIME GetCreationTime(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [\_FILETIME](CAMIPC.Snapshot.\_FILETIME.md)

### <a id="CAMIPC_Snapshot_ICamIpcSnapshot_GetIsAuto_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetIsAuto\(ref TExecuteContext\)

```csharp
bool GetIsAuto(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

