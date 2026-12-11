# <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureNodeItem"></a> Interface ICamIpcFixtureNodeItem

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[Guid("A7B8C9D0-E1F2-4345-0167-890ABCDEF012")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcFixtureNodeItem
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureNodeItem_AxisID"></a> AxisID

```csharp
string AxisID { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureNodeItem_AxisType"></a> AxisType

```csharp
TFixtureAxisType AxisType { get; set; }
```

#### Property Value

 [TFixtureAxisType](CAMAPI.ModelFormerTypes.TFixtureAxisType.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureNodeItem_Caption"></a> Caption

```csharp
string Caption { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureNodeItem_ClampID"></a> ClampID

```csharp
int ClampID { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureNodeItem_ClampMax"></a> ClampMax

```csharp
double ClampMax { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureNodeItem_ClampMin"></a> ClampMin

```csharp
double ClampMin { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureNodeItem_Color"></a> Color

```csharp
int Color { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureNodeItem_FaceCount"></a> FaceCount

```csharp
int FaceCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureNodeItem_GlobalMatrix"></a> GlobalMatrix

```csharp
TST3DMatrix GlobalMatrix { get; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureNodeItem_IsTransparent"></a> IsTransparent

```csharp
bool IsTransparent { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureNodeItem_Max"></a> Max

```csharp
double Max { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureNodeItem_Min"></a> Min

```csharp
double Min { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureNodeItem_MultiplyCount"></a> MultiplyCount

```csharp
int MultiplyCount { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureNodeItem_N"></a> N

```csharp
TST3DPoint N { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureNodeItem_NodeCount"></a> NodeCount

```csharp
int NodeCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureNodeItem_P"></a> P

```csharp
TST3DPoint P { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureNodeItem_Position"></a> Position

```csharp
double Position { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureNodeItem_SetupLCS"></a> SetupLCS

```csharp
TST3DMatrix SetupLCS { get; set; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureNodeItem_TransformMatrix"></a> TransformMatrix

```csharp
TST3DMatrix TransformMatrix { get; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureNodeItem_ZeroPosition"></a> ZeroPosition

```csharp
double ZeroPosition { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureNodeItem_AddFacesSelected"></a> AddFacesSelected\(\)

```csharp
ICamIpcListModelItem AddFacesSelected()
```

#### Returns

 [ICamIpcListModelItem](CAMIPC.ModelFormerTypes.ICamIpcListModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureNodeItem_AddNode"></a> AddNode\(\)

```csharp
ICamIpcFixtureNodeItem AddNode()
```

#### Returns

 [ICamIpcFixtureNodeItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureNodeItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureNodeItem_GetFaceItem_System_Int32_"></a> GetFaceItem\(int\)

```csharp
ICamIpcModelItem GetFaceItem(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureNodeItem_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureNodeItem_GetNode_System_Int32_"></a> GetNode\(int\)

```csharp
ICamIpcFixtureNodeItem GetNode(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamIpcFixtureNodeItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureNodeItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureNodeItem_RemoveFaceItem_System_Int32_"></a> RemoveFaceItem\(int\)

```csharp
void RemoveFaceItem(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

