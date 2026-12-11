# <a id="CAMAPI_CoordinateSystem_ICamApiListCoordinateSystem"></a> Interface ICamApiListCoordinateSystem

Namespace: [CAMAPI.CoordinateSystem](CAMAPI.CoordinateSystem.md)  
Assembly: CAMAPI.CoordinateSystem.dll  

```csharp
[Guid("2B0C1F3E-8D6A-4C5F-9B7D-8E0F1A2C3D4E")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiListCoordinateSystem
```

## Properties

### <a id="CAMAPI_CoordinateSystem_ICamApiListCoordinateSystem_CoordinateSystem_System_Int32_"></a> CoordinateSystem\[int\]

```csharp
ICamApiCoordinateSystem CoordinateSystem[int Index] { get; }
```

#### Property Value

 [ICamApiCoordinateSystem](CAMAPI.CoordinateSystem.ICamApiCoordinateSystem.md)

### <a id="CAMAPI_CoordinateSystem_ICamApiListCoordinateSystem_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CoordinateSystem_ICamApiListCoordinateSystem_GetActive"></a> GetActive

```csharp
ICamApiCoordinateSystem GetActive { get; }
```

#### Property Value

 [ICamApiCoordinateSystem](CAMAPI.CoordinateSystem.ICamApiCoordinateSystem.md)

## Methods

### <a id="CAMAPI_CoordinateSystem_ICamApiListCoordinateSystem_Add_System_String_STTypes_TST3DMatrix_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> Add\(string, TST3DMatrix, string, out TResultStatus\)

```csharp
ICamApiCoordinateSystem Add(string Name, TST3DMatrix Matrix, string ParentName, out TResultStatus ResultStatus)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

`ParentName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiCoordinateSystem](CAMAPI.CoordinateSystem.ICamApiCoordinateSystem.md)

### <a id="CAMAPI_CoordinateSystem_ICamApiListCoordinateSystem_GetByName_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetByName\(string, out TResultStatus\)

```csharp
ICamApiCoordinateSystem GetByName(string Name, out TResultStatus ResultStatus)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiCoordinateSystem](CAMAPI.CoordinateSystem.ICamApiCoordinateSystem.md)

### <a id="CAMAPI_CoordinateSystem_ICamApiListCoordinateSystem_Remove_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> Remove\(string, out TResultStatus\)

```csharp
void Remove(string Name, out TResultStatus ResultStatus)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_CoordinateSystem_ICamApiListCoordinateSystem_SetActive_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> SetActive\(string, out TResultStatus\)

```csharp
void SetActive(string Name, out TResultStatus ResultStatus)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

