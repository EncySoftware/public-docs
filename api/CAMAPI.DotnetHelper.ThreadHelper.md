# <a id="CAMAPI_DotnetHelper_ThreadHelper"></a> Class ThreadHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiThread](CAMAPI.Libraries.ICamApiThread.md) — a thread of a thread library. Lengths are in project units,
angles in degrees

```csharp
public static class ThreadHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ThreadHelper](CAMAPI.DotnetHelper.ThreadHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ThreadHelper_HoleDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Libraries_ICamApiThread__"></a> HoleDiameter\(ComWrapper<ICamApiThread\>\)

Diameter of the hole for the thread; 0 when the library does not give it

```csharp
public static double HoleDiameter(this ComWrapper<ICamApiThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiThread](CAMAPI.Libraries.ICamApiThread.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ThreadHelper_InclinationAngle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Libraries_ICamApiThread__"></a> InclinationAngle\(ComWrapper<ICamApiThread\>\)

Angle between the normal to the thread axis and one flank of the profile; half the profile angle for a
symmetric profile

```csharp
public static double InclinationAngle(this ComWrapper<ICamApiThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiThread](CAMAPI.Libraries.ICamApiThread.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ThreadHelper_InnerDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Libraries_ICamApiThread__"></a> InnerDiameter\(ComWrapper<ICamApiThread\>\)

Inner diameter of the thread profile

```csharp
public static double InnerDiameter(this ComWrapper<ICamApiThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiThread](CAMAPI.Libraries.ICamApiThread.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ThreadHelper_Name_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Libraries_ICamApiThread__"></a> Name\(ComWrapper<ICamApiThread\>\)

Designation of the thread, for example M24x2 or 1/4-20 UNC

```csharp
public static string Name(this ComWrapper<ICamApiThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiThread](CAMAPI.Libraries.ICamApiThread.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ThreadHelper_NominalDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Libraries_ICamApiThread__"></a> NominalDiameter\(ComWrapper<ICamApiThread\>\)

Nominal diameter

```csharp
public static double NominalDiameter(this ComWrapper<ICamApiThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiThread](CAMAPI.Libraries.ICamApiThread.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ThreadHelper_Orientation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Libraries_ICamApiThread__"></a> Orientation\(ComWrapper<ICamApiThread\>\)

Side of a part the thread is cut on

```csharp
public static TCamApiThreadOrientation Orientation(this ComWrapper<ICamApiThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiThread](CAMAPI.Libraries.ICamApiThread.md)\>

#### Returns

 [TCamApiThreadOrientation](CAMAPI.Libraries.TCamApiThreadOrientation.md)

### <a id="CAMAPI_DotnetHelper_ThreadHelper_OuterDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Libraries_ICamApiThread__"></a> OuterDiameter\(ComWrapper<ICamApiThread\>\)

Outer diameter of the thread profile

```csharp
public static double OuterDiameter(this ComWrapper<ICamApiThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiThread](CAMAPI.Libraries.ICamApiThread.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ThreadHelper_Pitch_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Libraries_ICamApiThread__"></a> Pitch\(ComWrapper<ICamApiThread\>\)

Pitch of one start as a length, also for a pitch given as threads per inch

```csharp
public static double Pitch(this ComWrapper<ICamApiThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiThread](CAMAPI.Libraries.ICamApiThread.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ThreadHelper_PitchKind_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Libraries_ICamApiThread__"></a> PitchKind\(ComWrapper<ICamApiThread\>\)

How the library gives the pitch: as a length or as threads per inch

```csharp
public static TCamApiThreadPitchKind PitchKind(this ComWrapper<ICamApiThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiThread](CAMAPI.Libraries.ICamApiThread.md)\>

#### Returns

 [TCamApiThreadPitchKind](CAMAPI.Libraries.TCamApiThreadPitchKind.md)

### <a id="CAMAPI_DotnetHelper_ThreadHelper_ProfileAngle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Libraries_ICamApiThread__"></a> ProfileAngle\(ComWrapper<ICamApiThread\>\)

Profile angle; 0 when the library leaves it to the thread type

```csharp
public static double ProfileAngle(this ComWrapper<ICamApiThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiThread](CAMAPI.Libraries.ICamApiThread.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ThreadHelper_StartCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Libraries_ICamApiThread__"></a> StartCount\(ComWrapper<ICamApiThread\>\)

Number of starts

```csharp
public static int StartCount(this ComWrapper<ICamApiThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiThread](CAMAPI.Libraries.ICamApiThread.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ThreadHelper_TaperAngle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Libraries_ICamApiThread__"></a> TaperAngle\(ComWrapper<ICamApiThread\>\)

Taper angle; 0 for a parallel thread

```csharp
public static double TaperAngle(this ComWrapper<ICamApiThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiThread](CAMAPI.Libraries.ICamApiThread.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ThreadHelper_ThreadType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Libraries_ICamApiThread__"></a> ThreadType\(ComWrapper<ICamApiThread\>\)

Type of the thread

```csharp
public static TCamApiThreadType ThreadType(this ComWrapper<ICamApiThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiThread](CAMAPI.Libraries.ICamApiThread.md)\>

#### Returns

 [TCamApiThreadType](CAMAPI.Libraries.TCamApiThreadType.md)

### <a id="CAMAPI_DotnetHelper_ThreadHelper_ThreadsPerInch_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Libraries_ICamApiThread__"></a> ThreadsPerInch\(ComWrapper<ICamApiThread\>\)

Threads per inch; 0 when the library gives the pitch as a length

```csharp
public static double ThreadsPerInch(this ComWrapper<ICamApiThread> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiThread](CAMAPI.Libraries.ICamApiThread.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

