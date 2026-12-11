# <a id="CAMAPI_DotnetHelper_WorkpieceCoordinateSystemHelper"></a> Class WorkpieceCoordinateSystemHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiWorkpieceCoordinateSystem](CAMAPI.Workpiece.ICamApiWorkpieceCoordinateSystem.md)

```csharp
public static class WorkpieceCoordinateSystemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[WorkpieceCoordinateSystemHelper](CAMAPI.DotnetHelper.WorkpieceCoordinateSystemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_WorkpieceCoordinateSystemHelper_CoordinateSystemName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Workpiece_ICamApiWorkpieceCoordinateSystem__"></a> CoordinateSystemName\(ComWrapper<ICamApiWorkpieceCoordinateSystem\>\)

Name of existing coordinate system from ICamApiProject.CoordinateSystems

```csharp
public static string CoordinateSystemName(this ComWrapper<ICamApiWorkpieceCoordinateSystem> wcsCom)
```

#### Parameters

`wcsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiWorkpieceCoordinateSystem](CAMAPI.Workpiece.ICamApiWorkpieceCoordinateSystem.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_WorkpieceCoordinateSystemHelper_ID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Workpiece_ICamApiWorkpieceCoordinateSystem__"></a> ID\(ComWrapper<ICamApiWorkpieceCoordinateSystem\>\)

Value, like 54, 54.1, 54.2, 55, 56, 57, 58 or 59 (without G) to be provided into G-code

```csharp
public static string ID(this ComWrapper<ICamApiWorkpieceCoordinateSystem> wcsCom)
```

#### Parameters

`wcsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiWorkpieceCoordinateSystem](CAMAPI.Workpiece.ICamApiWorkpieceCoordinateSystem.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_WorkpieceCoordinateSystemHelper_Mode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Workpiece_ICamApiWorkpieceCoordinateSystem__"></a> Mode\(ComWrapper<ICamApiWorkpieceCoordinateSystem\>\)

Get name of coordinate system (you can use 'global', 'off', 'previous', 'offset' or 'name')

```csharp
public static TCamApiWorkpieceCoordinateSystemMode Mode(this ComWrapper<ICamApiWorkpieceCoordinateSystem> wcsCom)
```

#### Parameters

`wcsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiWorkpieceCoordinateSystem](CAMAPI.Workpiece.ICamApiWorkpieceCoordinateSystem.md)\>

#### Returns

 [TCamApiWorkpieceCoordinateSystemMode](CAMAPI.Workpiece.TCamApiWorkpieceCoordinateSystemMode.md)

### <a id="CAMAPI_DotnetHelper_WorkpieceCoordinateSystemHelper_Offset_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Workpiece_ICamApiWorkpieceCoordinateSystem__"></a> Offset\(ComWrapper<ICamApiWorkpieceCoordinateSystem\>\)

Get offset of global coordinate system (available only if Name is 'offset')

```csharp
public static TST3DPoint Offset(this ComWrapper<ICamApiWorkpieceCoordinateSystem> wcsCom)
```

#### Parameters

`wcsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiWorkpieceCoordinateSystem](CAMAPI.Workpiece.ICamApiWorkpieceCoordinateSystem.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_WorkpieceCoordinateSystemHelper_SetCoordinateSystemName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Workpiece_ICamApiWorkpieceCoordinateSystem__System_String_"></a> SetCoordinateSystemName\(ComWrapper<ICamApiWorkpieceCoordinateSystem\>, string\)

```csharp
public static void SetCoordinateSystemName(this ComWrapper<ICamApiWorkpieceCoordinateSystem> wcsCom, string name)
```

#### Parameters

`wcsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiWorkpieceCoordinateSystem](CAMAPI.Workpiece.ICamApiWorkpieceCoordinateSystem.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_WorkpieceCoordinateSystemHelper_SetID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Workpiece_ICamApiWorkpieceCoordinateSystem__System_String_"></a> SetID\(ComWrapper<ICamApiWorkpieceCoordinateSystem\>, string\)

```csharp
public static void SetID(this ComWrapper<ICamApiWorkpieceCoordinateSystem> wcsCom, string id)
```

#### Parameters

`wcsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiWorkpieceCoordinateSystem](CAMAPI.Workpiece.ICamApiWorkpieceCoordinateSystem.md)\>

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_WorkpieceCoordinateSystemHelper_SetMode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Workpiece_ICamApiWorkpieceCoordinateSystem__CAMAPI_Workpiece_TCamApiWorkpieceCoordinateSystemMode_"></a> SetMode\(ComWrapper<ICamApiWorkpieceCoordinateSystem\>, TCamApiWorkpieceCoordinateSystemMode\)

```csharp
public static void SetMode(this ComWrapper<ICamApiWorkpieceCoordinateSystem> wcsCom, TCamApiWorkpieceCoordinateSystemMode mode)
```

#### Parameters

`wcsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiWorkpieceCoordinateSystem](CAMAPI.Workpiece.ICamApiWorkpieceCoordinateSystem.md)\>

`mode` [TCamApiWorkpieceCoordinateSystemMode](CAMAPI.Workpiece.TCamApiWorkpieceCoordinateSystemMode.md)

### <a id="CAMAPI_DotnetHelper_WorkpieceCoordinateSystemHelper_SetOffset_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Workpiece_ICamApiWorkpieceCoordinateSystem__STTypes_TST3DPoint_"></a> SetOffset\(ComWrapper<ICamApiWorkpieceCoordinateSystem\>, TST3DPoint\)

```csharp
public static void SetOffset(this ComWrapper<ICamApiWorkpieceCoordinateSystem> wcsCom, TST3DPoint offset)
```

#### Parameters

`wcsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiWorkpieceCoordinateSystem](CAMAPI.Workpiece.ICamApiWorkpieceCoordinateSystem.md)\>

`offset` [TST3DPoint](STTypes.TST3DPoint.md)

