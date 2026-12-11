# <a id="STNCInterpreter_INCT_Equipment"></a> Interface INCT\_Equipment

Namespace: [STNCInterpreter](STNCInterpreter.md)  
Assembly: STNCInterpreter.dll  

```csharp
[Guid("E40E1641-1194-408C-8D81-8A654ADEC7CF")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface INCT_Equipment
```

## Methods

### <a id="STNCInterpreter_INCT_Equipment_CurrentLatheToolWidth"></a> CurrentLatheToolWidth\(\)

```csharp
double CurrentLatheToolWidth()
```

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCInterpreter_INCT_Equipment_GetAxisIndex_System_String_"></a> GetAxisIndex\(string\)

```csharp
int GetAxisIndex(string Addr)
```

#### Parameters

`Addr` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCInterpreter_INCT_Equipment_GetAxisIndexByNum_System_Int32_System_Boolean_"></a> GetAxisIndexByNum\(int, bool\)

```csharp
int GetAxisIndexByNum(int AxisNum, bool Ext)
```

#### Parameters

`AxisNum` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Ext` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCInterpreter_INCT_Equipment_GetAxisIndexBySpindleIndex_System_Int32_"></a> GetAxisIndexBySpindleIndex\(int\)

```csharp
int GetAxisIndexBySpindleIndex(int SpindleIndex)
```

#### Parameters

`SpindleIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCInterpreter_INCT_Equipment_GetOperationGroup"></a> GetOperationGroup\(\)

```csharp
TNCOperationGroup GetOperationGroup()
```

#### Returns

 [TNCOperationGroup](STNCInterpreter.TNCOperationGroup.md)

### <a id="STNCInterpreter_INCT_Equipment_GetSpindlesCount"></a> GetSpindlesCount\(\)

```csharp
int GetSpindlesCount()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCInterpreter_INCT_Equipment_GetXYZindex_System_Int32_"></a> GetXYZindex\(int\)

```csharp
int GetXYZindex(int Ort)
```

#### Parameters

`Ort` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

