# <a id="STNCInterpreter_INCT_BlockExecArray"></a> Interface INCT\_BlockExecArray

Namespace: [STNCInterpreter](STNCInterpreter.md)  
Assembly: STNCInterpreter.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("A582151F-4623-4054-8B53-4E4799CF915B")]
public interface INCT_BlockExecArray
```

## Properties

### <a id="STNCInterpreter_INCT_BlockExecArray_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="STNCInterpreter_INCT_BlockExecArray_Add_STNCInterpreter_TNCExecObj_System_IntPtr_"></a> Add\(TNCExecObj, nint\)

```csharp
int Add(TNCExecObj ExecType, nint ExecParam)
```

#### Parameters

`ExecType` [TNCExecObj](STNCInterpreter.TNCExecObj.md)

`ExecParam` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCInterpreter_INCT_BlockExecArray_Find_STNCInterpreter_TNCExecObj_System_IntPtr_System_Int32_System_Int32__"></a> Find\(TNCExecObj, nint, int, out int\)

```csharp
INCT_BlockExecObject Find(TNCExecObj ExecType, nint ExecParam, int FromIdx, out int Index)
```

#### Parameters

`ExecType` [TNCExecObj](STNCInterpreter.TNCExecObj.md)

`ExecParam` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

`FromIdx` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [INCT\_BlockExecObject](STNCInterpreter.INCT\_BlockExecObject.md)

### <a id="STNCInterpreter_INCT_BlockExecArray_Get_System_Int32_"></a> Get\(int\)

```csharp
INCT_BlockExecObject Get(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [INCT\_BlockExecObject](STNCInterpreter.INCT\_BlockExecObject.md)

### <a id="STNCInterpreter_INCT_BlockExecArray_Insert_System_Int32_STNCInterpreter_TNCExecObj_System_IntPtr_"></a> Insert\(int, TNCExecObj, nint\)

```csharp
int Insert(int Index, TNCExecObj ExecType, nint ExecParam)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecType` [TNCExecObj](STNCInterpreter.TNCExecObj.md)

`ExecParam` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCInterpreter_INCT_BlockExecArray_MoveTo_System_Int32_System_Int32_"></a> MoveTo\(int, int\)

```csharp
bool MoveTo(int FromIdx, int ToIdx)
```

#### Parameters

`FromIdx` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ToIdx` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

