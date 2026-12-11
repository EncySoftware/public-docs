# <a id="CAMAPI_DotnetHelper_PmiThreadHelper"></a> Class PmiThreadHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiPmiThread](CAMAPI.Pmi.ICamApiPmiThread.md)

```csharp
public static class PmiThreadHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PmiThreadHelper](CAMAPI.DotnetHelper.PmiThreadHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_PmiThreadHelper_AsPmiThread_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmi__"></a> AsPmiThread\(ComWrapper<ICamApiPmi\>\)

Thread (pkThread); null wrapper when the annotation is of another kind

```csharp
public static ComWrapper<ICamApiPmiThread> AsPmiThread(this ComWrapper<ICamApiPmi> pmiCom)
```

#### Parameters

`pmiCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmi](CAMAPI.Pmi.ICamApiPmi.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiThread](CAMAPI.Pmi.ICamApiPmiThread.md)\>

### <a id="CAMAPI_DotnetHelper_PmiThreadHelper_BottomHeight_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiThread__"></a> BottomHeight\(ComWrapper<ICamApiPmiThread\>\)

The other end of the thread along LCS.vZ

```csharp
public static double BottomHeight(this ComWrapper<ICamApiPmiThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiThread](CAMAPI.Pmi.ICamApiPmiThread.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_PmiThreadHelper_Designation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiThread__"></a> Designation\(ComWrapper<ICamApiPmiThread\>\)

Designation of the thread as the CAD system gives it

```csharp
public static string Designation(this ComWrapper<ICamApiPmiThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiThread](CAMAPI.Pmi.ICamApiPmiThread.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_PmiThreadHelper_IsExternal_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiThread__"></a> IsExternal\(ComWrapper<ICamApiPmiThread\>\)

Whether the thread is external (on a shaft), not internal (in a hole)

```csharp
public static bool IsExternal(this ComWrapper<ICamApiPmiThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiThread](CAMAPI.Pmi.ICamApiPmiThread.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_PmiThreadHelper_IsLeftHand_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiThread__"></a> IsLeftHand\(ComWrapper<ICamApiPmiThread\>\)

Whether the thread is left-hand

```csharp
public static bool IsLeftHand(this ComWrapper<ICamApiPmiThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiThread](CAMAPI.Pmi.ICamApiPmiThread.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_PmiThreadHelper_LCS_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiThread__"></a> LCS\(ComWrapper<ICamApiPmiThread\>\)

Coordinate system of the thread: the axis is vZ, the heights are along it from vT

```csharp
public static TST3DMatrix LCS(this ComWrapper<ICamApiPmiThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiThread](CAMAPI.Pmi.ICamApiPmiThread.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_PmiThreadHelper_MajorDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiThread__"></a> MajorDiameter\(ComWrapper<ICamApiPmiThread\>\)

Major diameter at the TopHeight end

```csharp
public static double MajorDiameter(this ComWrapper<ICamApiPmiThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiThread](CAMAPI.Pmi.ICamApiPmiThread.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_PmiThreadHelper_MinorDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiThread__"></a> MinorDiameter\(ComWrapper<ICamApiPmiThread\>\)

Minor diameter at the TopHeight end

```csharp
public static double MinorDiameter(this ComWrapper<ICamApiPmiThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiThread](CAMAPI.Pmi.ICamApiPmiThread.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_PmiThreadHelper_Pitch_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiThread__"></a> Pitch\(ComWrapper<ICamApiPmiThread\>\)

Distance between neighbouring turns; the lead is Pitch * StartCount

```csharp
public static double Pitch(this ComWrapper<ICamApiPmiThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiThread](CAMAPI.Pmi.ICamApiPmiThread.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_PmiThreadHelper_StartCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiThread__"></a> StartCount\(ComWrapper<ICamApiPmiThread\>\)

Number of starts, at least 1

```csharp
public static int StartCount(this ComWrapper<ICamApiPmiThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiThread](CAMAPI.Pmi.ICamApiPmiThread.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_PmiThreadHelper_TopHeight_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiThread__"></a> TopHeight\(ComWrapper<ICamApiPmiThread\>\)

End of the thread where the diameters are given, along LCS.vZ

```csharp
public static double TopHeight(this ComWrapper<ICamApiPmiThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiThread](CAMAPI.Pmi.ICamApiPmiThread.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

