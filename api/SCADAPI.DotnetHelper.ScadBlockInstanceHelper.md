# <a id="SCADAPI_DotnetHelper_ScadBlockInstanceHelper"></a> Class ScadBlockInstanceHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

Operations on a native geometric block insertion.

```csharp
public static class ScadBlockInstanceHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadBlockInstanceHelper](SCADAPI.DotnetHelper.ScadBlockInstanceHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadBlockInstanceHelper_GetDefinition_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiBlockInstance__"></a> GetDefinition\(ComWrapper<IScadApiBlockInstance\>\)

GetDefinition through the native SCAD contract.

```csharp
public static ComWrapper<IScadApiBlockDefinition> GetDefinition(this ComWrapper<IScadApiBlockInstance> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockInstance](SCADAPI.Model.IScadApiBlockInstance.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockDefinition](SCADAPI.Model.IScadApiBlockDefinition.md)\>

### <a id="SCADAPI_DotnetHelper_ScadBlockInstanceHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiBlockInstance__"></a> GetInfo\(ComWrapper<IScadApiBlockInstance\>\)

Read the block insertion snapshot and throw on a failed status.

```csharp
public static TScadApiBlockInstanceInfo GetInfo(this ComWrapper<IScadApiBlockInstance> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockInstance](SCADAPI.Model.IScadApiBlockInstance.md)\>

#### Returns

 [TScadApiBlockInstanceInfo](SCADAPI.Model.TScadApiBlockInstanceInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadBlockInstanceHelper_GetParameter_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiBlockInstance__System_Int32_"></a> GetParameter\(ComWrapper<IScadApiBlockInstance\>, int\)

Read one direct block parameter and throw on a failed status.

```csharp
public static TScadApiBlockParameterInfo GetParameter(this ComWrapper<IScadApiBlockInstance> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockInstance](SCADAPI.Model.IScadApiBlockInstance.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TScadApiBlockParameterInfo](SCADAPI.Model.TScadApiBlockParameterInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadBlockInstanceHelper_GetScale_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiBlockInstance__"></a> GetScale\(ComWrapper<IScadApiBlockInstance\>\)

Read the scale the native block inspector shows and throw on a failed status: one size Abs(ScaleX)
            for both axes, a negative ScaleX or ScaleY mirrors across the local Y or X axis.

```csharp
public static TScadApiBlockScale GetScale(this ComWrapper<IScadApiBlockInstance> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockInstance](SCADAPI.Model.IScadApiBlockInstance.md)\>

#### Returns

 [TScadApiBlockScale](SCADAPI.Model.TScadApiBlockScale.md)

### <a id="SCADAPI_DotnetHelper_ScadBlockInstanceHelper_IsParameterComputed_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiBlockInstance__System_Int32_"></a> IsParameterComputed\(ComWrapper<IScadApiBlockInstance\>, int\)

Whether the formula of the type computes the parameter, the row the native block inspector shows
            read-only; throws on a failed status.

```csharp
public static bool IsParameterComputed(this ComWrapper<IScadApiBlockInstance> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockInstance](SCADAPI.Model.IScadApiBlockInstance.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadBlockInstanceHelper_SetInsertPoint_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiBlockInstance__System_Double_System_Double_"></a> SetInsertPoint\(ComWrapper<IScadApiBlockInstance\>, double, double\)

Move the insertion in plane-local coordinates.

```csharp
public static void SetInsertPoint(this ComWrapper<IScadApiBlockInstance> source, double insertX, double insertY)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockInstance](SCADAPI.Model.IScadApiBlockInstance.md)\>

`insertX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`insertY` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadBlockInstanceHelper_SetParameter_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiBlockInstance__System_Int32_System_String_"></a> SetParameter\(ComWrapper<IScadApiBlockInstance\>, int, string\)

Apply the numeric or expression text accepted by the native block inspector.

```csharp
public static void SetParameter(this ComWrapper<IScadApiBlockInstance> source, int index, string expression)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockInstance](SCADAPI.Model.IScadApiBlockInstance.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`expression` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadBlockInstanceHelper_SetRotation_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiBlockInstance__System_Double_"></a> SetRotation\(ComWrapper<IScadApiBlockInstance\>, double\)

Change the insertion angle in radians.

```csharp
public static void SetRotation(this ComWrapper<IScadApiBlockInstance> source, double rotation)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockInstance](SCADAPI.Model.IScadApiBlockInstance.md)\>

`rotation` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadBlockInstanceHelper_SetScale_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiBlockInstance__System_Double_System_Double_"></a> SetScale\(ComWrapper<IScadApiBlockInstance\>, double, double\)

Apply the scale the native block inspector keeps: one magnitude for both axes, the sign of ScaleX or
            ScaleY mirrors that axis; another magnitude of ScaleY is refused.

```csharp
public static void SetScale(this ComWrapper<IScadApiBlockInstance> source, double scaleX, double scaleY)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockInstance](SCADAPI.Model.IScadApiBlockInstance.md)\>

`scaleX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`scaleY` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadBlockInstanceHelper_TryGetDefinition_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiBlockInstance__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetDefinition\(ComWrapper<IScadApiBlockInstance\>, out TResultStatus\)

GetDefinition and return the native status.

```csharp
public static ComWrapper<IScadApiBlockDefinition> TryGetDefinition(this ComWrapper<IScadApiBlockInstance> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockInstance](SCADAPI.Model.IScadApiBlockInstance.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockDefinition](SCADAPI.Model.IScadApiBlockDefinition.md)\>

### <a id="SCADAPI_DotnetHelper_ScadBlockInstanceHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiBlockInstance__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadApiBlockInstance\>, out TResultStatus\)

Read the block insertion snapshot and return the native status.

```csharp
public static TScadApiBlockInstanceInfo TryGetInfo(this ComWrapper<IScadApiBlockInstance> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockInstance](SCADAPI.Model.IScadApiBlockInstance.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiBlockInstanceInfo](SCADAPI.Model.TScadApiBlockInstanceInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadBlockInstanceHelper_TryGetParameter_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiBlockInstance__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetParameter\(ComWrapper<IScadApiBlockInstance\>, int, out TResultStatus\)

Read one direct block parameter and return the native status.

```csharp
public static TScadApiBlockParameterInfo TryGetParameter(this ComWrapper<IScadApiBlockInstance> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockInstance](SCADAPI.Model.IScadApiBlockInstance.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiBlockParameterInfo](SCADAPI.Model.TScadApiBlockParameterInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadBlockInstanceHelper_TryGetScale_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiBlockInstance__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetScale\(ComWrapper<IScadApiBlockInstance\>, out TResultStatus\)

Read the scale of the insertion and return the native status.

```csharp
public static TScadApiBlockScale TryGetScale(this ComWrapper<IScadApiBlockInstance> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockInstance](SCADAPI.Model.IScadApiBlockInstance.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiBlockScale](SCADAPI.Model.TScadApiBlockScale.md)

### <a id="SCADAPI_DotnetHelper_ScadBlockInstanceHelper_TryIsParameterComputed_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiBlockInstance__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryIsParameterComputed\(ComWrapper<IScadApiBlockInstance\>, int, out TResultStatus\)

Whether the formula of the type computes the parameter and the native status.

```csharp
public static bool TryIsParameterComputed(this ComWrapper<IScadApiBlockInstance> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockInstance](SCADAPI.Model.IScadApiBlockInstance.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadBlockInstanceHelper_TrySetInsertPoint_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiBlockInstance__System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetInsertPoint\(ComWrapper<IScadApiBlockInstance\>, double, double, out TResultStatus\)

Move the insertion and return the native status without throwing.

```csharp
public static void TrySetInsertPoint(this ComWrapper<IScadApiBlockInstance> source, double insertX, double insertY, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockInstance](SCADAPI.Model.IScadApiBlockInstance.md)\>

`insertX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`insertY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadBlockInstanceHelper_TrySetParameter_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiBlockInstance__System_Int32_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetParameter\(ComWrapper<IScadApiBlockInstance\>, int, string, out TResultStatus\)

Apply a block parameter and return the native status without throwing.

```csharp
public static void TrySetParameter(this ComWrapper<IScadApiBlockInstance> source, int index, string expression, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockInstance](SCADAPI.Model.IScadApiBlockInstance.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`expression` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadBlockInstanceHelper_TrySetRotation_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiBlockInstance__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetRotation\(ComWrapper<IScadApiBlockInstance\>, double, out TResultStatus\)

Change the insertion angle and return the native status without throwing.

```csharp
public static void TrySetRotation(this ComWrapper<IScadApiBlockInstance> source, double rotation, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockInstance](SCADAPI.Model.IScadApiBlockInstance.md)\>

`rotation` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadBlockInstanceHelper_TrySetScale_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiBlockInstance__System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetScale\(ComWrapper<IScadApiBlockInstance\>, double, double, out TResultStatus\)

Apply the scale of the insertion and return the native status without throwing.

```csharp
public static void TrySetScale(this ComWrapper<IScadApiBlockInstance> source, double scaleX, double scaleY, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockInstance](SCADAPI.Model.IScadApiBlockInstance.md)\>

`scaleX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`scaleY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

