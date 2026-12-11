# <a id="CAMAPI_DotnetHelper_WorkpieceSetupHelper"></a> Class WorkpieceSetupHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiWorkpieceSetup](CAMAPI.Workpiece.ICamApiWorkpieceSetup.md)

```csharp
public static class WorkpieceSetupHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[WorkpieceSetupHelper](CAMAPI.DotnetHelper.WorkpieceSetupHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_WorkpieceSetupHelper_MachineSideConnectorIndex_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Workpiece_ICamApiWorkpieceSetup__"></a> MachineSideConnectorIndex\(ComWrapper<ICamApiWorkpieceSetup\>\)

Index of workpiece connector in machine

```csharp
public static int MachineSideConnectorIndex(this ComWrapper<ICamApiWorkpieceSetup> setupCom)
```

#### Parameters

`setupCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiWorkpieceSetup](CAMAPI.Workpiece.ICamApiWorkpieceSetup.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_WorkpieceSetupHelper_Offset_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Workpiece_ICamApiWorkpieceSetup__"></a> Offset\(ComWrapper<ICamApiWorkpieceSetup\>\)

Offset of workpiece coordinate system relative to global coordinate system

```csharp
public static TST3DMatrix Offset(this ComWrapper<ICamApiWorkpieceSetup> setupCom)
```

#### Parameters

`setupCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiWorkpieceSetup](CAMAPI.Workpiece.ICamApiWorkpieceSetup.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_WorkpieceSetupHelper_SetMachineSideConnectorIndex_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Workpiece_ICamApiWorkpieceSetup__System_Int32_"></a> SetMachineSideConnectorIndex\(ComWrapper<ICamApiWorkpieceSetup\>, int\)

```csharp
public static void SetMachineSideConnectorIndex(this ComWrapper<ICamApiWorkpieceSetup> setupCom, int index)
```

#### Parameters

`setupCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiWorkpieceSetup](CAMAPI.Workpiece.ICamApiWorkpieceSetup.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_WorkpieceSetupHelper_SetOffset_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Workpiece_ICamApiWorkpieceSetup__STTypes_TST3DMatrix_"></a> SetOffset\(ComWrapper<ICamApiWorkpieceSetup\>, TST3DMatrix\)

```csharp
public static void SetOffset(this ComWrapper<ICamApiWorkpieceSetup> setupCom, TST3DMatrix offset)
```

#### Parameters

`setupCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiWorkpieceSetup](CAMAPI.Workpiece.ICamApiWorkpieceSetup.md)\>

`offset` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_WorkpieceSetupHelper_SetWorkpieceSideCoordinateSystemName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Workpiece_ICamApiWorkpieceSetup__System_String_"></a> SetWorkpieceSideCoordinateSystemName\(ComWrapper<ICamApiWorkpieceSetup\>, string\)

```csharp
public static void SetWorkpieceSideCoordinateSystemName(this ComWrapper<ICamApiWorkpieceSetup> setupCom, string name)
```

#### Parameters

`setupCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiWorkpieceSetup](CAMAPI.Workpiece.ICamApiWorkpieceSetup.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_WorkpieceSetupHelper_WorkpieceSideCoordinateSystemName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Workpiece_ICamApiWorkpieceSetup__"></a> WorkpieceSideCoordinateSystemName\(ComWrapper<ICamApiWorkpieceSetup\>\)

[Workpiece](CAMAPI.Workpiece.md) coordinate system

```csharp
public static string WorkpieceSideCoordinateSystemName(this ComWrapper<ICamApiWorkpieceSetup> setupCom)
```

#### Parameters

`setupCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiWorkpieceSetup](CAMAPI.Workpiece.ICamApiWorkpieceSetup.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

