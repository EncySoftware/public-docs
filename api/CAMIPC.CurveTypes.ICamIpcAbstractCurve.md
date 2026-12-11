# <a id="CAMIPC_CurveTypes_ICamIpcAbstractCurve"></a> Interface ICamIpcAbstractCurve

Namespace: [CAMIPC.CurveTypes](CAMIPC.CurveTypes.md)  
Assembly: CAMIPC.CurveTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("53363130-EB06-4E56-A056-6627F92561A7")]
public interface ICamIpcAbstractCurve
```

## Methods

### <a id="CAMIPC_CurveTypes_ICamIpcAbstractCurve_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_CurveTypes_ICamIpcAbstractCurve_GetNurbsForm_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetNurbsForm\(ref TExecuteContext\)

```csharp
ICamIpcAbstractNurbsCurve GetNurbsForm(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcAbstractNurbsCurve](CAMIPC.CurveTypes.ICamIpcAbstractNurbsCurve.md)

