# <a id="STNCInterpreter_INCT_Equipment2"></a> Interface INCT\_Equipment2

Namespace: [STNCInterpreter](STNCInterpreter.md)  
Assembly: STNCInterpreter.dll  

```csharp
[Guid("D433815D-427A-4B27-86F5-9345D4E96330")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface INCT_Equipment2 : INCT_Equipment
```

#### Implements

[INCT\_Equipment](STNCInterpreter.INCT\_Equipment.md)

## Methods

### <a id="STNCInterpreter_INCT_Equipment2_CurrentLatheToolWidth"></a> CurrentLatheToolWidth\(\)

```csharp
double CurrentLatheToolWidth()
```

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCInterpreter_INCT_Equipment2_GetAxisIndex_System_String_"></a> GetAxisIndex\(string\)

```csharp
int GetAxisIndex(string Addr)
```

#### Parameters

`Addr` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCInterpreter_INCT_Equipment2_GetAxisIndexByNum_System_Int32_System_Boolean_"></a> GetAxisIndexByNum\(int, bool\)

```csharp
int GetAxisIndexByNum(int AxisNum, bool Ext)
```

#### Parameters

`AxisNum` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Ext` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCInterpreter_INCT_Equipment2_GetAxisIndexBySpindleIndex_System_Int32_"></a> GetAxisIndexBySpindleIndex\(int\)

```csharp
int GetAxisIndexBySpindleIndex(int SpindleIndex)
```

#### Parameters

`SpindleIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCInterpreter_INCT_Equipment2_GetCurrentToolRadius"></a> GetCurrentToolRadius\(\)

```csharp
double GetCurrentToolRadius()
```

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCInterpreter_INCT_Equipment2_GetOperationGroup"></a> GetOperationGroup\(\)

```csharp
TNCOperationGroup GetOperationGroup()
```

#### Returns

 [TNCOperationGroup](STNCInterpreter.TNCOperationGroup.md)

### <a id="STNCInterpreter_INCT_Equipment2_GetSpindlesCount"></a> GetSpindlesCount\(\)

```csharp
int GetSpindlesCount()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCInterpreter_INCT_Equipment2_GetXYZindex_System_Int32_"></a> GetXYZindex\(int\)

```csharp
int GetXYZindex(int Ort)
```

#### Parameters

`Ort` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

