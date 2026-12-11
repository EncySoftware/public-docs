# <a id="CAMIPC_DotnetHelper_PmiThreadHelper"></a> Class PmiThreadHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcPmiThread](CAMIPC.Pmi.ICamIpcPmiThread.md)

```csharp
public static class PmiThreadHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PmiThreadHelper](CAMIPC.DotnetHelper.PmiThreadHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_PmiThreadHelper_AsPmiThread_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmi__"></a> AsPmiThread\(ComWrapper<ICamIpcPmi\>\)

Thread (pkThread); null wrapper when the annotation is of another kind

```csharp
public static ComWrapper<ICamIpcPmiThread> AsPmiThread(this ComWrapper<ICamIpcPmi> pmiCom)
```

#### Parameters

`pmiCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmi](CAMIPC.Pmi.ICamIpcPmi.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiThread](CAMIPC.Pmi.ICamIpcPmiThread.md)\>

### <a id="CAMIPC_DotnetHelper_PmiThreadHelper_BottomHeight_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmiThread__"></a> BottomHeight\(ComWrapper<ICamIpcPmiThread\>\)

As ICamApiPmiThread.BottomHeight

```csharp
public static double BottomHeight(this ComWrapper<ICamIpcPmiThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiThread](CAMIPC.Pmi.ICamIpcPmiThread.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_PmiThreadHelper_Designation_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmiThread__"></a> Designation\(ComWrapper<ICamIpcPmiThread\>\)

As ICamApiPmiThread.Designation

```csharp
public static string Designation(this ComWrapper<ICamIpcPmiThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiThread](CAMIPC.Pmi.ICamIpcPmiThread.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_PmiThreadHelper_IsExternal_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmiThread__"></a> IsExternal\(ComWrapper<ICamIpcPmiThread\>\)

As ICamApiPmiThread.IsExternal

```csharp
public static bool IsExternal(this ComWrapper<ICamIpcPmiThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiThread](CAMIPC.Pmi.ICamIpcPmiThread.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_PmiThreadHelper_IsLeftHand_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmiThread__"></a> IsLeftHand\(ComWrapper<ICamIpcPmiThread\>\)

As ICamApiPmiThread.IsLeftHand

```csharp
public static bool IsLeftHand(this ComWrapper<ICamIpcPmiThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiThread](CAMIPC.Pmi.ICamIpcPmiThread.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_PmiThreadHelper_LCS_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmiThread__"></a> LCS\(ComWrapper<ICamIpcPmiThread\>\)

As ICamApiPmiThread.LCS

```csharp
public static TST3DMatrix LCS(this ComWrapper<ICamIpcPmiThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiThread](CAMIPC.Pmi.ICamIpcPmiThread.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_DotnetHelper_PmiThreadHelper_MajorDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmiThread__"></a> MajorDiameter\(ComWrapper<ICamIpcPmiThread\>\)

As ICamApiPmiThread.MajorDiameter

```csharp
public static double MajorDiameter(this ComWrapper<ICamIpcPmiThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiThread](CAMIPC.Pmi.ICamIpcPmiThread.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_PmiThreadHelper_MinorDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmiThread__"></a> MinorDiameter\(ComWrapper<ICamIpcPmiThread\>\)

As ICamApiPmiThread.MinorDiameter

```csharp
public static double MinorDiameter(this ComWrapper<ICamIpcPmiThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiThread](CAMIPC.Pmi.ICamIpcPmiThread.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_PmiThreadHelper_Pitch_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmiThread__"></a> Pitch\(ComWrapper<ICamIpcPmiThread\>\)

As ICamApiPmiThread.Pitch

```csharp
public static double Pitch(this ComWrapper<ICamIpcPmiThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiThread](CAMIPC.Pmi.ICamIpcPmiThread.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_PmiThreadHelper_StartCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmiThread__"></a> StartCount\(ComWrapper<ICamIpcPmiThread\>\)

As ICamApiPmiThread.StartCount

```csharp
public static int StartCount(this ComWrapper<ICamIpcPmiThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiThread](CAMIPC.Pmi.ICamIpcPmiThread.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_PmiThreadHelper_TopHeight_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmiThread__"></a> TopHeight\(ComWrapper<ICamIpcPmiThread\>\)

As ICamApiPmiThread.TopHeight

```csharp
public static double TopHeight(this ComWrapper<ICamIpcPmiThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiThread](CAMIPC.Pmi.ICamIpcPmiThread.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

