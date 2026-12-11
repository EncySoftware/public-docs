# <a id="CAMIPC_CoordinateSystem_ICamIpcListCoordinateSystem"></a> Interface ICamIpcListCoordinateSystem

Namespace: [CAMIPC.CoordinateSystem](CAMIPC.CoordinateSystem.md)  
Assembly: CAMIPC.CoordinateSystem.dll  

```csharp
[Guid("2B0C1F3E-8D6A-4C5F-9B7D-8E0F1A2C3D4E")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcListCoordinateSystem
```

## Properties

### <a id="CAMIPC_CoordinateSystem_ICamIpcListCoordinateSystem_Active"></a> Active

```csharp
ICamIpcCoordinateSystem Active { get; }
```

#### Property Value

 [ICamIpcCoordinateSystem](CAMIPC.CoordinateSystem.ICamIpcCoordinateSystem.md)

### <a id="CAMIPC_CoordinateSystem_ICamIpcListCoordinateSystem_CoordinateSystem_System_Int32_"></a> CoordinateSystem\[int\]

```csharp
ICamIpcCoordinateSystem CoordinateSystem[int Index] { get; }
```

#### Property Value

 [ICamIpcCoordinateSystem](CAMIPC.CoordinateSystem.ICamIpcCoordinateSystem.md)

### <a id="CAMIPC_CoordinateSystem_ICamIpcListCoordinateSystem_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMIPC_CoordinateSystem_ICamIpcListCoordinateSystem_Add_System_String_STTypes_TST3DMatrix_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> Add\(string, TST3DMatrix, string, ref TExecuteContext\)

```csharp
ICamIpcCoordinateSystem Add(string Name, TST3DMatrix Matrix, string ParentName, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

`ParentName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcCoordinateSystem](CAMIPC.CoordinateSystem.ICamIpcCoordinateSystem.md)

### <a id="CAMIPC_CoordinateSystem_ICamIpcListCoordinateSystem_GetByName_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetByName\(string, ref TExecuteContext\)

```csharp
ICamIpcCoordinateSystem GetByName(string Name, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcCoordinateSystem](CAMIPC.CoordinateSystem.ICamIpcCoordinateSystem.md)

### <a id="CAMIPC_CoordinateSystem_ICamIpcListCoordinateSystem_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_CoordinateSystem_ICamIpcListCoordinateSystem_Remove_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> Remove\(string, ref TExecuteContext\)

```csharp
void Remove(string Name, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_CoordinateSystem_ICamIpcListCoordinateSystem_SetActive_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetActive\(string, ref TExecuteContext\)

```csharp
void SetActive(string Name, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

