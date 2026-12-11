# <a id="SCADIPC_Model_IScadIpcHatch"></a> Interface IScadIpcHatch

Namespace: [SCADIPC.Model](SCADIPC.Model.md)  
Assembly: SCADIPC.Model.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("B2AF343C-F644-5400-8F60-7DA460F2D1B8")]
public interface IScadIpcHatch
```

## Methods

### <a id="SCADIPC_Model_IScadIpcHatch_GetBoundaryId_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetBoundaryId\(int, ref TExecuteContext\)

```csharp
long GetBoundaryId(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_Model_IScadIpcHatch_GetInfo_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetInfo\(ref TExecuteContext\)

```csharp
TScadApiHatchInfo GetInfo(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TScadApiHatchInfo](SCADAPI.Model.TScadApiHatchInfo.md)

### <a id="SCADIPC_Model_IScadIpcHatch_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_Model_IScadIpcHatch_GetSegment_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSegment\(int, ref TExecuteContext\)

```csharp
TScadApiHatchSegment GetSegment(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TScadApiHatchSegment](SCADAPI.Model.TScadApiHatchSegment.md)

### <a id="SCADIPC_Model_IScadIpcHatch_Rebuild_CAMIPC_ExecuteContext_TExecuteContext__"></a> Rebuild\(ref TExecuteContext\)

```csharp
void Rebuild(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcHatch_SetGeometry_SCADAPI_Model_TScadApiHatchGeometry_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetGeometry\(TScadApiHatchGeometry, ref TExecuteContext\)

```csharp
void SetGeometry(TScadApiHatchGeometry Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [TScadApiHatchGeometry](SCADAPI.Model.TScadApiHatchGeometry.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

