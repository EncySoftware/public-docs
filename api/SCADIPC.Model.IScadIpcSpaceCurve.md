# <a id="SCADIPC_Model_IScadIpcSpaceCurve"></a> Interface IScadIpcSpaceCurve

Namespace: [SCADIPC.Model](SCADIPC.Model.md)  
Assembly: SCADIPC.Model.dll  

```csharp
[Guid("47E4CAC5-3D91-501E-B9ED-41FA2ED9DC0E")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IScadIpcSpaceCurve
```

## Methods

### <a id="SCADIPC_Model_IScadIpcSpaceCurve_GetInfo_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetInfo\(ref TExecuteContext\)

```csharp
TScadApiSpaceCurveInfo GetInfo(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TScadApiSpaceCurveInfo](SCADAPI.Model.TScadApiSpaceCurveInfo.md)

### <a id="SCADIPC_Model_IScadIpcSpaceCurve_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_Model_IScadIpcSpaceCurve_GetNode_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetNode\(int, ref TExecuteContext\)

```csharp
TScadApiSpaceCurveNode GetNode(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TScadApiSpaceCurveNode](SCADAPI.Model.TScadApiSpaceCurveNode.md)

### <a id="SCADIPC_Model_IScadIpcSpaceCurve_GetPoint_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetPoint\(int, ref TExecuteContext\)

```csharp
TST3DPoint GetPoint(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="SCADIPC_Model_IScadIpcSpaceCurve_GetSource_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSource\(int, ref TExecuteContext\)

```csharp
TScadApiSpaceCurveSource GetSource(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TScadApiSpaceCurveSource](SCADAPI.Model.TScadApiSpaceCurveSource.md)

