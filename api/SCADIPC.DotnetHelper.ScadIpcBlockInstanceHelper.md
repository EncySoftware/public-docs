# <a id="SCADIPC_DotnetHelper_ScadIpcBlockInstanceHelper"></a> Class ScadIpcBlockInstanceHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcBlockInstance](SCADIPC.Model.IScadIpcBlockInstance.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcBlockInstanceHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcBlockInstanceHelper](SCADIPC.DotnetHelper.ScadIpcBlockInstanceHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcBlockInstanceHelper_GetDefinition_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcBlockInstance__"></a> GetDefinition\(ComWrapper<IScadIpcBlockInstance\>\)

Get this insertion's geometric definition for reuse in this drawing.

```csharp
public static ComWrapper<IScadIpcBlockDefinition> GetDefinition(this ComWrapper<IScadIpcBlockInstance> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockInstance](SCADIPC.Model.IScadIpcBlockInstance.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockDefinition](SCADIPC.Model.IScadIpcBlockDefinition.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcBlockInstanceHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcBlockInstance__"></a> GetInfo\(ComWrapper<IScadIpcBlockInstance\>\)

```csharp
public static TScadApiBlockInstanceInfo GetInfo(this ComWrapper<IScadIpcBlockInstance> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockInstance](SCADIPC.Model.IScadIpcBlockInstance.md)\>

#### Returns

 [TScadApiBlockInstanceInfo](SCADAPI.Model.TScadApiBlockInstanceInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcBlockInstanceHelper_GetParameter_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcBlockInstance__System_Int32_"></a> GetParameter\(ComWrapper<IScadIpcBlockInstance\>, int\)

```csharp
public static TScadApiBlockParameterInfo GetParameter(this ComWrapper<IScadIpcBlockInstance> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockInstance](SCADIPC.Model.IScadIpcBlockInstance.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TScadApiBlockParameterInfo](SCADAPI.Model.TScadApiBlockParameterInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcBlockInstanceHelper_GetScale_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcBlockInstance__"></a> GetScale\(ComWrapper<IScadIpcBlockInstance\>\)

The scale the native block inspector shows.

```csharp
public static TScadApiBlockScale GetScale(this ComWrapper<IScadIpcBlockInstance> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockInstance](SCADIPC.Model.IScadIpcBlockInstance.md)\>

#### Returns

 [TScadApiBlockScale](SCADAPI.Model.TScadApiBlockScale.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcBlockInstanceHelper_IsParameterComputed_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcBlockInstance__System_Int32_"></a> IsParameterComputed\(ComWrapper<IScadIpcBlockInstance\>, int\)

True when the formula of the type computes the parameter: a variable or a dimension with a formula
            in the type, the row the native block inspector shows read-only. SetParameter of it takes only its own
            Expression. An index out of range is an error.

```csharp
public static bool IsParameterComputed(this ComWrapper<IScadIpcBlockInstance> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockInstance](SCADIPC.Model.IScadIpcBlockInstance.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcBlockInstanceHelper_SetInsertPoint_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcBlockInstance__System_Double_System_Double_"></a> SetInsertPoint\(ComWrapper<IScadIpcBlockInstance\>, double, double\)

Move the existing geometric insertion in plane-local coordinates.

```csharp
public static void SetInsertPoint(this ComWrapper<IScadIpcBlockInstance> source, double insertX, double insertY)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockInstance](SCADIPC.Model.IScadIpcBlockInstance.md)\>

`insertX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`insertY` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcBlockInstanceHelper_SetParameter_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcBlockInstance__System_Int32_System_String_"></a> SetParameter\(ComWrapper<IScadIpcBlockInstance\>, int, string\)

Apply the input the native block inspector takes: a number or an expression without the
            spaces around it, a text as given, one item of a list in any case, stored as the item is written;
            anything else is refused. A parameter the type computes by its formula takes only its own
            Expression. The value the parameter already has, as the inspector would store it, is a no-op.

```csharp
public static void SetParameter(this ComWrapper<IScadIpcBlockInstance> source, int index, string expression)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockInstance](SCADIPC.Model.IScadIpcBlockInstance.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`expression` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcBlockInstanceHelper_SetRotation_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcBlockInstance__System_Double_"></a> SetRotation\(ComWrapper<IScadIpcBlockInstance\>, double\)

Change the existing insertion angle in radians.

```csharp
public static void SetRotation(this ComWrapper<IScadIpcBlockInstance> source, double rotation)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockInstance](SCADIPC.Model.IScadIpcBlockInstance.md)\>

`rotation` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcBlockInstanceHelper_SetScale_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcBlockInstance__System_Double_System_Double_"></a> SetScale\(ComWrapper<IScadIpcBlockInstance\>, double, double\)

Apply the scale the native block inspector keeps, one Undo step: one magnitude for both axes,
            the sign of ScaleX or ScaleY mirrors that axis. Both finite, the magnitude from 1e-12 to 1e12 and the same
            for both to 1e-9 relative, the scaled parts within 1e150; anything else is refused. The same scale is a
            no-op.

```csharp
public static void SetScale(this ComWrapper<IScadIpcBlockInstance> source, double scaleX, double scaleY)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockInstance](SCADIPC.Model.IScadIpcBlockInstance.md)\>

`scaleX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`scaleY` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcBlockInstanceHelper_TryGetDefinition_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcBlockInstance__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetDefinition\(ComWrapper<IScadIpcBlockInstance\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcBlockDefinition> TryGetDefinition(this ComWrapper<IScadIpcBlockInstance> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockInstance](SCADIPC.Model.IScadIpcBlockInstance.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockDefinition](SCADIPC.Model.IScadIpcBlockDefinition.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcBlockInstanceHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcBlockInstance__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadIpcBlockInstance\>, out TResultStatus\)

```csharp
public static TScadApiBlockInstanceInfo TryGetInfo(this ComWrapper<IScadIpcBlockInstance> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockInstance](SCADIPC.Model.IScadIpcBlockInstance.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiBlockInstanceInfo](SCADAPI.Model.TScadApiBlockInstanceInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcBlockInstanceHelper_TryGetParameter_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcBlockInstance__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetParameter\(ComWrapper<IScadIpcBlockInstance\>, int, out TResultStatus\)

```csharp
public static TScadApiBlockParameterInfo TryGetParameter(this ComWrapper<IScadIpcBlockInstance> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockInstance](SCADIPC.Model.IScadIpcBlockInstance.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiBlockParameterInfo](SCADAPI.Model.TScadApiBlockParameterInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcBlockInstanceHelper_TryGetScale_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcBlockInstance__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetScale\(ComWrapper<IScadIpcBlockInstance\>, out TResultStatus\)

```csharp
public static TScadApiBlockScale TryGetScale(this ComWrapper<IScadIpcBlockInstance> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockInstance](SCADIPC.Model.IScadIpcBlockInstance.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiBlockScale](SCADAPI.Model.TScadApiBlockScale.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcBlockInstanceHelper_TryIsParameterComputed_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcBlockInstance__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryIsParameterComputed\(ComWrapper<IScadIpcBlockInstance\>, int, out TResultStatus\)

```csharp
public static bool TryIsParameterComputed(this ComWrapper<IScadIpcBlockInstance> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockInstance](SCADIPC.Model.IScadIpcBlockInstance.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcBlockInstanceHelper_TrySetInsertPoint_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcBlockInstance__System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetInsertPoint\(ComWrapper<IScadIpcBlockInstance\>, double, double, out TResultStatus\)

```csharp
public static void TrySetInsertPoint(this ComWrapper<IScadIpcBlockInstance> source, double insertX, double insertY, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockInstance](SCADIPC.Model.IScadIpcBlockInstance.md)\>

`insertX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`insertY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcBlockInstanceHelper_TrySetParameter_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcBlockInstance__System_Int32_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetParameter\(ComWrapper<IScadIpcBlockInstance\>, int, string, out TResultStatus\)

```csharp
public static void TrySetParameter(this ComWrapper<IScadIpcBlockInstance> source, int index, string expression, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockInstance](SCADIPC.Model.IScadIpcBlockInstance.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`expression` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcBlockInstanceHelper_TrySetRotation_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcBlockInstance__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetRotation\(ComWrapper<IScadIpcBlockInstance\>, double, out TResultStatus\)

```csharp
public static void TrySetRotation(this ComWrapper<IScadIpcBlockInstance> source, double rotation, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockInstance](SCADIPC.Model.IScadIpcBlockInstance.md)\>

`rotation` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcBlockInstanceHelper_TrySetScale_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcBlockInstance__System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetScale\(ComWrapper<IScadIpcBlockInstance\>, double, double, out TResultStatus\)

```csharp
public static void TrySetScale(this ComWrapper<IScadIpcBlockInstance> source, double scaleX, double scaleY, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockInstance](SCADIPC.Model.IScadIpcBlockInstance.md)\>

`scaleX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`scaleY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

