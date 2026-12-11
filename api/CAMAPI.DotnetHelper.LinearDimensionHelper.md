# <a id="CAMAPI_DotnetHelper_LinearDimensionHelper"></a> Class LinearDimensionHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiLinearDimension](CAMAPI.ViewPort.ICamApiLinearDimension.md) — a linear dimension rendered by the kernel.

```csharp
public static class LinearDimensionHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[LinearDimensionHelper](CAMAPI.DotnetHelper.LinearDimensionHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_LinearDimensionHelper_AsVisualObject_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiLinearDimension__"></a> AsVisualObject\(ComWrapper<ICamApiLinearDimension\>\)

The scene node of the dimension: its Transform places the points, Visible shows the dimension. Shares the
source's RCW - do not use past the source wrapper's lifetime.

```csharp
public static ComWrapper<ICamApiVisualObject> AsVisualObject(this ComWrapper<ICamApiLinearDimension> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLinearDimension](CAMAPI.ViewPort.ICamApiLinearDimension.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisualObject](CAMAPI.ViewPort.ICamApiVisualObject.md)\>

### <a id="CAMAPI_DotnetHelper_LinearDimensionHelper_GetColor_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiLinearDimension__"></a> GetColor\(ComWrapper<ICamApiLinearDimension\>\)

Color as a 32-bit $00BBGGRR value

```csharp
public static int GetColor(this ComWrapper<ICamApiLinearDimension> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLinearDimension](CAMAPI.ViewPort.ICamApiLinearDimension.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_LinearDimensionHelper_GetDirection_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiLinearDimension__"></a> GetDirection\(ComWrapper<ICamApiLinearDimension\>\)

Direction the distance is measured along; zero measures along the line between the points

```csharp
public static TST3DPoint GetDirection(this ComWrapper<ICamApiLinearDimension> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLinearDimension](CAMAPI.ViewPort.ICamApiLinearDimension.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_LinearDimensionHelper_GetEditable_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiLinearDimension__"></a> GetEditable\(ComWrapper<ICamApiLinearDimension\>\)

The user can click the value and type a new one

```csharp
public static bool GetEditable(this ComWrapper<ICamApiLinearDimension> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLinearDimension](CAMAPI.ViewPort.ICamApiLinearDimension.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_LinearDimensionHelper_GetEndPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiLinearDimension__"></a> GetEndPoint\(ComWrapper<ICamApiLinearDimension\>\)

Point the dimension ends at

```csharp
public static TST3DPoint GetEndPoint(this ComWrapper<ICamApiLinearDimension> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLinearDimension](CAMAPI.ViewPort.ICamApiLinearDimension.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_LinearDimensionHelper_GetOffset_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiLinearDimension__"></a> GetOffset\(ComWrapper<ICamApiLinearDimension\>\)

Distance from the points to the dimension line, in the units of the scene

```csharp
public static double GetOffset(this ComWrapper<ICamApiLinearDimension> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLinearDimension](CAMAPI.ViewPort.ICamApiLinearDimension.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_LinearDimensionHelper_GetPlaneNormal_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiLinearDimension__"></a> GetPlaneNormal\(ComWrapper<ICamApiLinearDimension\>\)

Normal of the plane the dimension is drawn in

```csharp
public static TST3DPoint GetPlaneNormal(this ComWrapper<ICamApiLinearDimension> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLinearDimension](CAMAPI.ViewPort.ICamApiLinearDimension.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_LinearDimensionHelper_GetStartPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiLinearDimension__"></a> GetStartPoint\(ComWrapper<ICamApiLinearDimension\>\)

Point the dimension starts at, in the coordinate system of the transform of its scene node

```csharp
public static TST3DPoint GetStartPoint(this ComWrapper<ICamApiLinearDimension> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLinearDimension](CAMAPI.ViewPort.ICamApiLinearDimension.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_LinearDimensionHelper_GetValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiLinearDimension__"></a> GetValue\(ComWrapper<ICamApiLinearDimension\>\)

Distance shown: between the points along the direction

```csharp
public static double GetValue(this ComWrapper<ICamApiLinearDimension> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLinearDimension](CAMAPI.ViewPort.ICamApiLinearDimension.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_LinearDimensionHelper_SetColor_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiLinearDimension__System_Int32_"></a> SetColor\(ComWrapper<ICamApiLinearDimension\>, int\)

Color as a 32-bit $00BBGGRR value

```csharp
public static void SetColor(this ComWrapper<ICamApiLinearDimension> com, int value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLinearDimension](CAMAPI.ViewPort.ICamApiLinearDimension.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_LinearDimensionHelper_SetDirection_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiLinearDimension__STTypes_TST3DPoint_"></a> SetDirection\(ComWrapper<ICamApiLinearDimension\>, TST3DPoint\)

Direction the distance is measured along; zero measures along the line between the points

```csharp
public static void SetDirection(this ComWrapper<ICamApiLinearDimension> com, TST3DPoint v)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLinearDimension](CAMAPI.ViewPort.ICamApiLinearDimension.md)\>

`v` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_LinearDimensionHelper_SetEditable_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiLinearDimension__System_Boolean_"></a> SetEditable\(ComWrapper<ICamApiLinearDimension\>, bool\)

The user can click the value and type a new one

```csharp
public static void SetEditable(this ComWrapper<ICamApiLinearDimension> com, bool value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLinearDimension](CAMAPI.ViewPort.ICamApiLinearDimension.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_LinearDimensionHelper_SetEndPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiLinearDimension__STTypes_TST3DPoint_"></a> SetEndPoint\(ComWrapper<ICamApiLinearDimension\>, TST3DPoint\)

Point the dimension ends at

```csharp
public static void SetEndPoint(this ComWrapper<ICamApiLinearDimension> com, TST3DPoint p)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLinearDimension](CAMAPI.ViewPort.ICamApiLinearDimension.md)\>

`p` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_LinearDimensionHelper_SetHandler_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiLinearDimension__CAMAPI_ViewPort_ICamApiDimensionHandler_"></a> SetHandler\(ComWrapper<ICamApiLinearDimension\>, ICamApiDimensionHandler?\)

Set the handler that receives the values the user types (null to detach)

```csharp
public static void SetHandler(this ComWrapper<ICamApiLinearDimension> com, ICamApiDimensionHandler? handler)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLinearDimension](CAMAPI.ViewPort.ICamApiLinearDimension.md)\>

`handler` [ICamApiDimensionHandler](CAMAPI.ViewPort.ICamApiDimensionHandler.md)?

### <a id="CAMAPI_DotnetHelper_LinearDimensionHelper_SetOffset_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiLinearDimension__System_Double_"></a> SetOffset\(ComWrapper<ICamApiLinearDimension\>, double\)

Distance from the points to the dimension line, in the units of the scene

```csharp
public static void SetOffset(this ComWrapper<ICamApiLinearDimension> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLinearDimension](CAMAPI.ViewPort.ICamApiLinearDimension.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_LinearDimensionHelper_SetPlaneNormal_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiLinearDimension__STTypes_TST3DPoint_"></a> SetPlaneNormal\(ComWrapper<ICamApiLinearDimension\>, TST3DPoint\)

Normal of the plane the dimension is drawn in

```csharp
public static void SetPlaneNormal(this ComWrapper<ICamApiLinearDimension> com, TST3DPoint v)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLinearDimension](CAMAPI.ViewPort.ICamApiLinearDimension.md)\>

`v` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_LinearDimensionHelper_SetStartPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiLinearDimension__STTypes_TST3DPoint_"></a> SetStartPoint\(ComWrapper<ICamApiLinearDimension\>, TST3DPoint\)

Point the dimension starts at

```csharp
public static void SetStartPoint(this ComWrapper<ICamApiLinearDimension> com, TST3DPoint p)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLinearDimension](CAMAPI.ViewPort.ICamApiLinearDimension.md)\>

`p` [TST3DPoint](STTypes.TST3DPoint.md)

