# <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithTurnWorkpiece"></a> Interface ICamIpcModelFormerWithTurnWorkpiece

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("5C2AD71F-9E08-4B6D-83A4-2C7E5B91F0A6")]
public interface ICamIpcModelFormerWithTurnWorkpiece
```

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithTurnWorkpiece_AddTurnWorkpiece_CAMAPI_ModelFormerTypes_TCylinderAxisType_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddTurnWorkpiece\(TCylinderAxisType, bool, ref TExecuteContext\)

```csharp
ICamIpcTurnWorkpieceModelItem AddTurnWorkpiece(TCylinderAxisType Axis, bool CenterIsCenterOfBox, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Axis` [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

`CenterIsCenterOfBox` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcTurnWorkpieceModelItem](CAMIPC.ModelFormerTypes.ICamIpcTurnWorkpieceModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithTurnWorkpiece_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

