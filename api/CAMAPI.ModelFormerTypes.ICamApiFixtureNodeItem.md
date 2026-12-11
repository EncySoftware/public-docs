# <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureNodeItem"></a> Interface ICamApiFixtureNodeItem

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[Guid("4B2CD5E6-F7A8-4901-B2C3-D4E5F6A7B8C9")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiFixtureNodeItem
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureNodeItem_AxisID"></a> AxisID

```csharp
string AxisID { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureNodeItem_AxisType"></a> AxisType

```csharp
TFixtureAxisType AxisType { get; set; }
```

#### Property Value

 [TFixtureAxisType](CAMAPI.ModelFormerTypes.TFixtureAxisType.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureNodeItem_Caption"></a> Caption

```csharp
string Caption { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureNodeItem_ClampID"></a> ClampID

```csharp
int ClampID { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureNodeItem_ClampMax"></a> ClampMax

```csharp
double ClampMax { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureNodeItem_ClampMin"></a> ClampMin

```csharp
double ClampMin { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureNodeItem_CollisionDetection"></a> CollisionDetection

```csharp
TFixtureCollisionDetectionMode CollisionDetection { get; set; }
```

#### Property Value

 [TFixtureCollisionDetectionMode](CAMAPI.ModelFormerTypes.TFixtureCollisionDetectionMode.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureNodeItem_Color"></a> Color

```csharp
int Color { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureNodeItem_FaceCount"></a> FaceCount

```csharp
int FaceCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureNodeItem_GlobalMatrix"></a> GlobalMatrix

```csharp
TST3DMatrix GlobalMatrix { get; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureNodeItem_IsTransparent"></a> IsTransparent

```csharp
bool IsTransparent { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureNodeItem_Max"></a> Max

```csharp
double Max { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureNodeItem_Min"></a> Min

```csharp
double Min { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureNodeItem_MultiplyCount"></a> MultiplyCount

```csharp
int MultiplyCount { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureNodeItem_N"></a> N

```csharp
TST3DPoint N { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureNodeItem_NodeCount"></a> NodeCount

```csharp
int NodeCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureNodeItem_P"></a> P

```csharp
TST3DPoint P { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureNodeItem_Position"></a> Position

```csharp
double Position { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureNodeItem_SetupLCS"></a> SetupLCS

```csharp
TST3DMatrix SetupLCS { get; set; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureNodeItem_Stock"></a> Stock

```csharp
double Stock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureNodeItem_TransformMatrix"></a> TransformMatrix

```csharp
TST3DMatrix TransformMatrix { get; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureNodeItem_ZeroPosition"></a> ZeroPosition

```csharp
double ZeroPosition { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureNodeItem_AddFacesSelected"></a> AddFacesSelected\(\)

```csharp
ICamApiListModelItem AddFacesSelected()
```

#### Returns

 [ICamApiListModelItem](CAMAPI.ModelFormerTypes.ICamApiListModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureNodeItem_AddNode"></a> AddNode\(\)

```csharp
ICamApiFixtureNodeItem AddNode()
```

#### Returns

 [ICamApiFixtureNodeItem](CAMAPI.ModelFormerTypes.ICamApiFixtureNodeItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureNodeItem_ClearFaces_CAMAPI_ResultStatus_TResultStatus__"></a> ClearFaces\(out TResultStatus\)

```csharp
void ClearFaces(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureNodeItem_GetFaceItem_System_Int32_"></a> GetFaceItem\(int\)

```csharp
ICamApiModelItem GetFaceItem(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureNodeItem_GetNode_System_Int32_"></a> GetNode\(int\)

```csharp
ICamApiFixtureNodeItem GetNode(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamApiFixtureNodeItem](CAMAPI.ModelFormerTypes.ICamApiFixtureNodeItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureNodeItem_RemoveFaceItem_System_Int32_"></a> RemoveFaceItem\(int\)

```csharp
void RemoveFaceItem(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

