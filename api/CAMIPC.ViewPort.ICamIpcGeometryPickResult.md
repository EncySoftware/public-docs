# <a id="CAMIPC_ViewPort_ICamIpcGeometryPickResult"></a> Interface ICamIpcGeometryPickResult

Namespace: [CAMIPC.ViewPort](CAMIPC.ViewPort.md)  
Assembly: CAMIPC.ViewPort.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("4E825B7F-4530-4684-8E69-D74869B08EDF")]
public interface ICamIpcGeometryPickResult
```

## Properties

### <a id="CAMIPC_ViewPort_ICamIpcGeometryPickResult_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMIPC_ViewPort_ICamIpcGeometryPickResult_GetFullName_System_Int32_"></a> GetFullName\(int\)

```csharp
string GetFullName(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ViewPort_ICamIpcGeometryPickResult_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

