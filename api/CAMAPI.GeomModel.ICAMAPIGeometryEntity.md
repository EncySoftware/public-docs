# <a id="CAMAPI_GeomModel_ICAMAPIGeometryEntity"></a> Interface ICAMAPIGeometryEntity

Namespace: [CAMAPI.GeomModel](CAMAPI.GeomModel.md)  
Assembly: CAMAPI.GeomModel.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("F567A029-5EB5-4CE8-9C5D-EFA59F99F104")]
public interface ICAMAPIGeometryEntity
```

## Properties

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryEntity_Color"></a> Color

```csharp
int Color { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryEntity_EntityClass"></a> EntityClass

```csharp
string EntityClass { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryEntity_EntityType"></a> EntityType

```csharp
TCAMAPIGeometryEntityType EntityType { get; }
```

#### Property Value

 [TCAMAPIGeometryEntityType](CAMAPI.GeomModel.TCAMAPIGeometryEntityType.md)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryEntity_ParentColor"></a> ParentColor

```csharp
bool ParentColor { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryEntity_UpdateStamp"></a> UpdateStamp

```csharp
long UpdateStamp { get; }
```

#### Property Value

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

## Methods

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryEntity_GetBoundBox_STTypes_TST3DMatrix_CAMAPI_ResultStatus_TResultStatus__"></a> GetBoundBox\(TST3DMatrix, out TResultStatus\)

```csharp
TST3DBox GetBoundBox(TST3DMatrix LCS, out TResultStatus ret)
```

#### Parameters

`LCS` [TST3DMatrix](STTypes.TST3DMatrix.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TST3DBox](STTypes.TST3DBox.md)

