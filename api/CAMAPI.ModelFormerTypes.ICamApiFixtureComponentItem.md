# <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureComponentItem"></a> Interface ICamApiFixtureComponentItem

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[Guid("5C3DE6F7-A8B9-4012-C3D4-E5F6A7B8C9D0")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiFixtureComponentItem
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureComponentItem_Caption"></a> Caption

```csharp
string Caption { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureComponentItem_ClampID"></a> ClampID

```csharp
int ClampID { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureComponentItem_Color"></a> Color

```csharp
int Color { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureComponentItem_ComponentType"></a> ComponentType

```csharp
TFixtureComponentType ComponentType { get; set; }
```

#### Property Value

 [TFixtureComponentType](CAMAPI.ModelFormerTypes.TFixtureComponentType.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureComponentItem_GlobalMatrix"></a> GlobalMatrix

```csharp
TST3DMatrix GlobalMatrix { get; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureComponentItem_IsTransparent"></a> IsTransparent

```csharp
bool IsTransparent { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureComponentItem_IsUnique"></a> IsUnique

```csharp
bool IsUnique { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureComponentItem_MultiplyCount"></a> MultiplyCount

```csharp
int MultiplyCount { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureComponentItem_NodeCount"></a> NodeCount

```csharp
int NodeCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureComponentItem_SetupLCS"></a> SetupLCS

```csharp
TST3DMatrix SetupLCS { get; set; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureComponentItem_Stock"></a> Stock

```csharp
double Stock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureComponentItem_TransformMatrix"></a> TransformMatrix

```csharp
TST3DMatrix TransformMatrix { get; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiFixtureComponentItem_GetNode_System_Int32_"></a> GetNode\(int\)

```csharp
ICamApiFixtureNodeItem GetNode(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamApiFixtureNodeItem](CAMAPI.ModelFormerTypes.ICamApiFixtureNodeItem.md)

