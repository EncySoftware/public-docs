# <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureConnectorItem"></a> Interface ICamApiFixtureConnectorItem

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[Guid("6D4EF7A8-B9C0-4123-D4E5-F6A7B8C9D0E1")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiFixtureConnectorItem
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureConnectorItem_Caption"></a> Caption

```csharp
string Caption { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureConnectorItem_Color"></a> Color

```csharp
int Color { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureConnectorItem_ConnectorIndex"></a> ConnectorIndex

```csharp
int ConnectorIndex { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureConnectorItem_DoNotUseConnectorMatrix"></a> DoNotUseConnectorMatrix

```csharp
bool DoNotUseConnectorMatrix { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureConnectorItem_GlobalMatrix"></a> GlobalMatrix

```csharp
TST3DMatrix GlobalMatrix { get; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureConnectorItem_IsTransparent"></a> IsTransparent

```csharp
bool IsTransparent { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureConnectorItem_IsVisible"></a> IsVisible

```csharp
bool IsVisible { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureConnectorItem_MultiplyCount"></a> MultiplyCount

```csharp
int MultiplyCount { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureConnectorItem_Position"></a> Position

```csharp
double Position { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureConnectorItem_SetupLCS"></a> SetupLCS

```csharp
TST3DMatrix SetupLCS { get; set; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureConnectorItem_Stock"></a> Stock

```csharp
double Stock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureConnectorItem_TransformMatrix"></a> TransformMatrix

```csharp
TST3DMatrix TransformMatrix { get; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureConnectorItem_GetComponent"></a> GetComponent\(\)

```csharp
ICamApiFixtureComponentItem GetComponent()
```

#### Returns

 [ICamApiFixtureComponentItem](CAMAPI.ModelFormerTypes.ICamApiFixtureComponentItem.md)

