# <a id="CAMIPC_DotnetHelper_ThreadHelper"></a> Class ThreadHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcThread](CAMIPC.Libraries.ICamIpcThread.md) — a thread of a thread library. Lengths are in project units,
angles in degrees

```csharp
public static class ThreadHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ThreadHelper](CAMIPC.DotnetHelper.ThreadHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ThreadHelper_HoleDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Libraries_ICamIpcThread__"></a> HoleDiameter\(ComWrapper<ICamIpcThread\>\)

Diameter of the hole for the thread; 0 when the library does not give it

```csharp
public static double HoleDiameter(this ComWrapper<ICamIpcThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcThread](CAMIPC.Libraries.ICamIpcThread.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ThreadHelper_InclinationAngle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Libraries_ICamIpcThread__"></a> InclinationAngle\(ComWrapper<ICamIpcThread\>\)

Angle between the normal to the thread axis and one flank of the profile; half the profile angle for a
symmetric profile

```csharp
public static double InclinationAngle(this ComWrapper<ICamIpcThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcThread](CAMIPC.Libraries.ICamIpcThread.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ThreadHelper_InnerDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Libraries_ICamIpcThread__"></a> InnerDiameter\(ComWrapper<ICamIpcThread\>\)

Inner diameter of the thread profile

```csharp
public static double InnerDiameter(this ComWrapper<ICamIpcThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcThread](CAMIPC.Libraries.ICamIpcThread.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ThreadHelper_Name_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Libraries_ICamIpcThread__"></a> Name\(ComWrapper<ICamIpcThread\>\)

Designation of the thread, for example M24x2 or 1/4-20 UNC

```csharp
public static string Name(this ComWrapper<ICamIpcThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcThread](CAMIPC.Libraries.ICamIpcThread.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ThreadHelper_NominalDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Libraries_ICamIpcThread__"></a> NominalDiameter\(ComWrapper<ICamIpcThread\>\)

Nominal diameter

```csharp
public static double NominalDiameter(this ComWrapper<ICamIpcThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcThread](CAMIPC.Libraries.ICamIpcThread.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ThreadHelper_Orientation_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Libraries_ICamIpcThread__"></a> Orientation\(ComWrapper<ICamIpcThread\>\)

Side of a part the thread is cut on

```csharp
public static TCamApiThreadOrientation Orientation(this ComWrapper<ICamIpcThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcThread](CAMIPC.Libraries.ICamIpcThread.md)\>

#### Returns

 [TCamApiThreadOrientation](CAMAPI.Libraries.TCamApiThreadOrientation.md)

### <a id="CAMIPC_DotnetHelper_ThreadHelper_OuterDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Libraries_ICamIpcThread__"></a> OuterDiameter\(ComWrapper<ICamIpcThread\>\)

Outer diameter of the thread profile

```csharp
public static double OuterDiameter(this ComWrapper<ICamIpcThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcThread](CAMIPC.Libraries.ICamIpcThread.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ThreadHelper_Pitch_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Libraries_ICamIpcThread__"></a> Pitch\(ComWrapper<ICamIpcThread\>\)

Pitch of one start as a length, also for a pitch given as threads per inch

```csharp
public static double Pitch(this ComWrapper<ICamIpcThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcThread](CAMIPC.Libraries.ICamIpcThread.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ThreadHelper_PitchKind_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Libraries_ICamIpcThread__"></a> PitchKind\(ComWrapper<ICamIpcThread\>\)

How the library gives the pitch: as a length or as threads per inch

```csharp
public static TCamApiThreadPitchKind PitchKind(this ComWrapper<ICamIpcThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcThread](CAMIPC.Libraries.ICamIpcThread.md)\>

#### Returns

 [TCamApiThreadPitchKind](CAMAPI.Libraries.TCamApiThreadPitchKind.md)

### <a id="CAMIPC_DotnetHelper_ThreadHelper_ProfileAngle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Libraries_ICamIpcThread__"></a> ProfileAngle\(ComWrapper<ICamIpcThread\>\)

Profile angle; 0 when the library leaves it to the thread type

```csharp
public static double ProfileAngle(this ComWrapper<ICamIpcThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcThread](CAMIPC.Libraries.ICamIpcThread.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ThreadHelper_StartCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Libraries_ICamIpcThread__"></a> StartCount\(ComWrapper<ICamIpcThread\>\)

Number of starts

```csharp
public static int StartCount(this ComWrapper<ICamIpcThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcThread](CAMIPC.Libraries.ICamIpcThread.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ThreadHelper_TaperAngle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Libraries_ICamIpcThread__"></a> TaperAngle\(ComWrapper<ICamIpcThread\>\)

Taper angle; 0 for a parallel thread

```csharp
public static double TaperAngle(this ComWrapper<ICamIpcThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcThread](CAMIPC.Libraries.ICamIpcThread.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ThreadHelper_ThreadType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Libraries_ICamIpcThread__"></a> ThreadType\(ComWrapper<ICamIpcThread\>\)

Type of the thread

```csharp
public static TCamApiThreadType ThreadType(this ComWrapper<ICamIpcThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcThread](CAMIPC.Libraries.ICamIpcThread.md)\>

#### Returns

 [TCamApiThreadType](CAMAPI.Libraries.TCamApiThreadType.md)

### <a id="CAMIPC_DotnetHelper_ThreadHelper_ThreadsPerInch_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Libraries_ICamIpcThread__"></a> ThreadsPerInch\(ComWrapper<ICamIpcThread\>\)

Threads per inch; 0 when the library gives the pitch as a length

```csharp
public static double ThreadsPerInch(this ComWrapper<ICamIpcThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcThread](CAMIPC.Libraries.ICamIpcThread.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

