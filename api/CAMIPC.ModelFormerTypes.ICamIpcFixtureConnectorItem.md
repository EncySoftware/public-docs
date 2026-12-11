# <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureConnectorItem"></a> Interface ICamIpcFixtureConnectorItem

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[Guid("C9D0E1F2-A3B4-4567-2389-0ABCDEF01234")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcFixtureConnectorItem
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureConnectorItem_Caption"></a> Caption

```csharp
string Caption { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureConnectorItem_Color"></a> Color

```csharp
int Color { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureConnectorItem_ConnectorIndex"></a> ConnectorIndex

```csharp
int ConnectorIndex { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureConnectorItem_DoNotUseConnectorMatrix"></a> DoNotUseConnectorMatrix

```csharp
bool DoNotUseConnectorMatrix { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureConnectorItem_GlobalMatrix"></a> GlobalMatrix

```csharp
TST3DMatrix GlobalMatrix { get; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureConnectorItem_IsTransparent"></a> IsTransparent

```csharp
bool IsTransparent { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureConnectorItem_IsVisible"></a> IsVisible

```csharp
bool IsVisible { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureConnectorItem_MultiplyCount"></a> MultiplyCount

```csharp
int MultiplyCount { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureConnectorItem_Position"></a> Position

```csharp
double Position { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureConnectorItem_SetupLCS"></a> SetupLCS

```csharp
TST3DMatrix SetupLCS { get; set; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureConnectorItem_TransformMatrix"></a> TransformMatrix

```csharp
TST3DMatrix TransformMatrix { get; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureConnectorItem_GetComponent"></a> GetComponent\(\)

```csharp
ICamIpcFixtureComponentItem GetComponent()
```

#### Returns

 [ICamIpcFixtureComponentItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureComponentItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFixtureConnectorItem_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

