# <a id="CAMAPI_DotnetHelper_ListCoordinateSystemHelper"></a> Class ListCoordinateSystemHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiListCoordinateSystem](CAMAPI.CoordinateSystem.ICamApiListCoordinateSystem.md)

```csharp
public static class ListCoordinateSystemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ListCoordinateSystemHelper](CAMAPI.DotnetHelper.ListCoordinateSystemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ListCoordinateSystemHelper_Add_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CoordinateSystem_ICamApiListCoordinateSystem__System_String_STTypes_TST3DMatrix_System_String_"></a> Add\(ComWrapper<ICamApiListCoordinateSystem\>, string, TST3DMatrix, string\)

Add new coordinate system to the list

```csharp
public static ComWrapper<ICamApiCoordinateSystem> Add(this ComWrapper<ICamApiListCoordinateSystem> listCom, string name, TST3DMatrix matrix, string parentName)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListCoordinateSystem](CAMAPI.CoordinateSystem.ICamApiListCoordinateSystem.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

`parentName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCoordinateSystem](CAMAPI.CoordinateSystem.ICamApiCoordinateSystem.md)\>

### <a id="CAMAPI_DotnetHelper_ListCoordinateSystemHelper_CoordinateSystem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CoordinateSystem_ICamApiListCoordinateSystem__System_Int32_"></a> CoordinateSystem\(ComWrapper<ICamApiListCoordinateSystem\>, int\)

Get coordinate system by index (0..Count-1)

```csharp
public static ComWrapper<ICamApiCoordinateSystem> CoordinateSystem(this ComWrapper<ICamApiListCoordinateSystem> listCom, int index)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListCoordinateSystem](CAMAPI.CoordinateSystem.ICamApiListCoordinateSystem.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCoordinateSystem](CAMAPI.CoordinateSystem.ICamApiCoordinateSystem.md)\>

### <a id="CAMAPI_DotnetHelper_ListCoordinateSystemHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CoordinateSystem_ICamApiListCoordinateSystem__"></a> Count\(ComWrapper<ICamApiListCoordinateSystem\>\)

Count of coordinate systems in the list

```csharp
public static int Count(this ComWrapper<ICamApiListCoordinateSystem> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListCoordinateSystem](CAMAPI.CoordinateSystem.ICamApiListCoordinateSystem.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ListCoordinateSystemHelper_GetActive_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CoordinateSystem_ICamApiListCoordinateSystem__"></a> GetActive\(ComWrapper<ICamApiListCoordinateSystem\>\)

Get active coordinate system of the list

```csharp
public static ComWrapper<ICamApiCoordinateSystem> GetActive(this ComWrapper<ICamApiListCoordinateSystem> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListCoordinateSystem](CAMAPI.CoordinateSystem.ICamApiListCoordinateSystem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCoordinateSystem](CAMAPI.CoordinateSystem.ICamApiCoordinateSystem.md)\>

### <a id="CAMAPI_DotnetHelper_ListCoordinateSystemHelper_GetByName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CoordinateSystem_ICamApiListCoordinateSystem__System_String_"></a> GetByName\(ComWrapper<ICamApiListCoordinateSystem\>, string\)

Get coordinate system by name

```csharp
public static ComWrapper<ICamApiCoordinateSystem> GetByName(this ComWrapper<ICamApiListCoordinateSystem> listCom, string name)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListCoordinateSystem](CAMAPI.CoordinateSystem.ICamApiListCoordinateSystem.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCoordinateSystem](CAMAPI.CoordinateSystem.ICamApiCoordinateSystem.md)\>

### <a id="CAMAPI_DotnetHelper_ListCoordinateSystemHelper_Remove_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CoordinateSystem_ICamApiListCoordinateSystem__System_String_"></a> Remove\(ComWrapper<ICamApiListCoordinateSystem\>, string\)

Remove coordinate system from the list by name

```csharp
public static void Remove(this ComWrapper<ICamApiListCoordinateSystem> listCom, string name)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListCoordinateSystem](CAMAPI.CoordinateSystem.ICamApiListCoordinateSystem.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ListCoordinateSystemHelper_SetActive_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CoordinateSystem_ICamApiListCoordinateSystem__System_String_"></a> SetActive\(ComWrapper<ICamApiListCoordinateSystem\>, string\)

Change active coordinate system of the list

```csharp
public static void SetActive(this ComWrapper<ICamApiListCoordinateSystem> listCom, string name)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListCoordinateSystem](CAMAPI.CoordinateSystem.ICamApiListCoordinateSystem.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

