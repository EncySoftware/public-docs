# <a id="CAMIPC_GeomModel_ICamIpcGeometryEntity"></a> Interface ICamIpcGeometryEntity

Namespace: [CAMIPC.GeomModel](CAMIPC.GeomModel.md)  
Assembly: CAMIPC.GeomModel.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("C4BA0DC4-FF64-4C11-9A7D-191E80DBC715")]
public interface ICamIpcGeometryEntity
```

## Properties

### <a id="CAMIPC_GeomModel_ICamIpcGeometryEntity_Color"></a> Color

```csharp
int Color { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryEntity_EntityClass"></a> EntityClass

```csharp
string EntityClass { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryEntity_EntityType"></a> EntityType

```csharp
TCAMAPIGeometryEntityType EntityType { get; }
```

#### Property Value

 [TCAMAPIGeometryEntityType](CAMAPI.GeomModel.TCAMAPIGeometryEntityType.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryEntity_ParentColor"></a> ParentColor

```csharp
bool ParentColor { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryEntity_UpdateStamp"></a> UpdateStamp

```csharp
long UpdateStamp { get; }
```

#### Property Value

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

## Methods

### <a id="CAMIPC_GeomModel_ICamIpcGeometryEntity_GetBoundBox_STTypes_TST3DMatrix_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetBoundBox\(TST3DMatrix, ref TExecuteContext\)

```csharp
TST3DBox GetBoundBox(TST3DMatrix LCS, ref TExecuteContext ExecuteContext)
```

#### Parameters

`LCS` [TST3DMatrix](STTypes.TST3DMatrix.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TST3DBox](STTypes.TST3DBox.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryEntity_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

