# <a id="CAMAPI_ViewPort_ICamApiLinearDimension"></a> Interface ICamApiLinearDimension

Namespace: [CAMAPI.ViewPort](CAMAPI.ViewPort.md)  
Assembly: CAMAPI.ViewPort.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("9AD9957B-26BA-41FF-B040-9C59A8E500CF")]
public interface ICamApiLinearDimension
```

## Properties

### <a id="CAMAPI_ViewPort_ICamApiLinearDimension_Color"></a> Color

```csharp
int Color { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ViewPort_ICamApiLinearDimension_Direction"></a> Direction

```csharp
TST3DPoint Direction { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ViewPort_ICamApiLinearDimension_Editable"></a> Editable

```csharp
bool Editable { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ViewPort_ICamApiLinearDimension_EndPoint"></a> EndPoint

```csharp
TST3DPoint EndPoint { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ViewPort_ICamApiLinearDimension_Offset"></a> Offset

```csharp
double Offset { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ViewPort_ICamApiLinearDimension_PlaneNormal"></a> PlaneNormal

```csharp
TST3DPoint PlaneNormal { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ViewPort_ICamApiLinearDimension_StartPoint"></a> StartPoint

```csharp
TST3DPoint StartPoint { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ViewPort_ICamApiLinearDimension_Value"></a> Value

```csharp
double Value { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMAPI_ViewPort_ICamApiLinearDimension_SetHandler_CAMAPI_ViewPort_ICamApiDimensionHandler_"></a> SetHandler\(ICamApiDimensionHandler\)

```csharp
void SetHandler(ICamApiDimensionHandler Handler)
```

#### Parameters

`Handler` [ICamApiDimensionHandler](CAMAPI.ViewPort.ICamApiDimensionHandler.md)

