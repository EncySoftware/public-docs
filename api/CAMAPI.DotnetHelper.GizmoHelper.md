# <a id="CAMAPI_DotnetHelper_GizmoHelper"></a> Class GizmoHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiGizmo](CAMAPI.ViewPort.ICamApiGizmo.md).

```csharp
public static class GizmoHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[GizmoHelper](CAMAPI.DotnetHelper.GizmoHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_GizmoHelper_GetMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiGizmo__"></a> GetMatrix\(ComWrapper<ICamApiGizmo\>\)

Gizmo placement.

```csharp
public static TST3DMatrix GetMatrix(this ComWrapper<ICamApiGizmo> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGizmo](CAMAPI.ViewPort.ICamApiGizmo.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_GizmoHelper_SetEnabledHandles_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiGizmo__System_Boolean_System_Boolean_System_Boolean_System_Boolean_System_Boolean_System_Boolean_"></a> SetEnabledHandles\(ComWrapper<ICamApiGizmo\>, bool, bool, bool, bool, bool, bool\)

Choose which handles are active in one call.

```csharp
public static void SetEnabledHandles(this ComWrapper<ICamApiGizmo> com, bool moveX, bool moveY, bool moveZ, bool rotateX, bool rotateY, bool rotateZ)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGizmo](CAMAPI.ViewPort.ICamApiGizmo.md)\>

`moveX` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`moveY` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`moveZ` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`rotateX` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`rotateY` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`rotateZ` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_GizmoHelper_SetHandler_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiGizmo__CAMAPI_ViewPort_ICamApiGizmoHandler_"></a> SetHandler\(ComWrapper<ICamApiGizmo\>, ICamApiGizmoHandler\)

Set the handler that receives transform-change events (null to detach).

```csharp
public static void SetHandler(this ComWrapper<ICamApiGizmo> com, ICamApiGizmoHandler handler)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGizmo](CAMAPI.ViewPort.ICamApiGizmo.md)\>

`handler` [ICamApiGizmoHandler](CAMAPI.ViewPort.ICamApiGizmoHandler.md)

### <a id="CAMAPI_DotnetHelper_GizmoHelper_SetMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiGizmo__STTypes_TST3DMatrix_"></a> SetMatrix\(ComWrapper<ICamApiGizmo\>, TST3DMatrix\)

Gizmo placement.

```csharp
public static void SetMatrix(this ComWrapper<ICamApiGizmo> com, TST3DMatrix m)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGizmo](CAMAPI.ViewPort.ICamApiGizmo.md)\>

`m` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_GizmoHelper_SetMoveX_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiGizmo__System_Boolean_"></a> SetMoveX\(ComWrapper<ICamApiGizmo\>, bool\)

Show/enable the translate-along-X handle.

```csharp
public static void SetMoveX(this ComWrapper<ICamApiGizmo> com, bool v)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGizmo](CAMAPI.ViewPort.ICamApiGizmo.md)\>

`v` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_GizmoHelper_SetMoveY_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiGizmo__System_Boolean_"></a> SetMoveY\(ComWrapper<ICamApiGizmo\>, bool\)

Show/enable the translate-along-Y handle.

```csharp
public static void SetMoveY(this ComWrapper<ICamApiGizmo> com, bool v)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGizmo](CAMAPI.ViewPort.ICamApiGizmo.md)\>

`v` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_GizmoHelper_SetMoveZ_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiGizmo__System_Boolean_"></a> SetMoveZ\(ComWrapper<ICamApiGizmo\>, bool\)

Show/enable the translate-along-Z handle.

```csharp
public static void SetMoveZ(this ComWrapper<ICamApiGizmo> com, bool v)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGizmo](CAMAPI.ViewPort.ICamApiGizmo.md)\>

`v` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_GizmoHelper_SetRotateX_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiGizmo__System_Boolean_"></a> SetRotateX\(ComWrapper<ICamApiGizmo\>, bool\)

Show/enable the rotate-about-X handle.

```csharp
public static void SetRotateX(this ComWrapper<ICamApiGizmo> com, bool v)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGizmo](CAMAPI.ViewPort.ICamApiGizmo.md)\>

`v` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_GizmoHelper_SetRotateY_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiGizmo__System_Boolean_"></a> SetRotateY\(ComWrapper<ICamApiGizmo\>, bool\)

Show/enable the rotate-about-Y handle.

```csharp
public static void SetRotateY(this ComWrapper<ICamApiGizmo> com, bool v)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGizmo](CAMAPI.ViewPort.ICamApiGizmo.md)\>

`v` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_GizmoHelper_SetRotateZ_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiGizmo__System_Boolean_"></a> SetRotateZ\(ComWrapper<ICamApiGizmo\>, bool\)

Show/enable the rotate-about-Z handle.

```csharp
public static void SetRotateZ(this ComWrapper<ICamApiGizmo> com, bool v)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGizmo](CAMAPI.ViewPort.ICamApiGizmo.md)\>

`v` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_GizmoHelper_SetVisible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiGizmo__System_Boolean_"></a> SetVisible\(ComWrapper<ICamApiGizmo\>, bool\)

Gizmo visibility.

```csharp
public static void SetVisible(this ComWrapper<ICamApiGizmo> com, bool v)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGizmo](CAMAPI.ViewPort.ICamApiGizmo.md)\>

`v` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

