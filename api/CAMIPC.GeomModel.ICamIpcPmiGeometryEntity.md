# <a id="CAMIPC_GeomModel_ICamIpcPmiGeometryEntity"></a> Interface ICamIpcPmiGeometryEntity

Namespace: [CAMIPC.GeomModel](CAMIPC.GeomModel.md)  
Assembly: CAMIPC.GeomModel.dll  

```csharp
[Guid("E6FC0CBB-67CC-47E6-8CA7-82F67DFC4509")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcPmiGeometryEntity
```

## Properties

### <a id="CAMIPC_GeomModel_ICamIpcPmiGeometryEntity_CurveCount"></a> CurveCount

```csharp
int CurveCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_GeomModel_ICamIpcPmiGeometryEntity_PlaneMatrix"></a> PlaneMatrix

```csharp
TST3DMatrix PlaneMatrix { get; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_GeomModel_ICamIpcPmiGeometryEntity_Pmi"></a> Pmi

```csharp
ICamIpcPmi Pmi { get; }
```

#### Property Value

 [ICamIpcPmi](CAMIPC.Pmi.ICamIpcPmi.md)

### <a id="CAMIPC_GeomModel_ICamIpcPmiGeometryEntity_TextCount"></a> TextCount

```csharp
int TextCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMIPC_GeomModel_ICamIpcPmiGeometryEntity_GetAssociations_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetAssociations\(ref TExecuteContext\)

```csharp
ICamIpcPmiAssociationList GetAssociations(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcPmiAssociationList](CAMIPC.GeomModel.ICamIpcPmiAssociationList.md)

### <a id="CAMIPC_GeomModel_ICamIpcPmiGeometryEntity_GetCurve_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCurve\(int, ref TExecuteContext\)

```csharp
ICamIpcCurve GetCurve(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcCurve](CAMIPC.CurveTypes.ICamIpcCurve.md)

### <a id="CAMIPC_GeomModel_ICamIpcPmiGeometryEntity_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_GeomModel_ICamIpcPmiGeometryEntity_GetText_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetText\(int, ref TExecuteContext\)

```csharp
ICamIpcPmiDrawnText GetText(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcPmiDrawnText](CAMIPC.GeomModel.ICamIpcPmiDrawnText.md)

