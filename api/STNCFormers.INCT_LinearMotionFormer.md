# <a id="STNCFormers_INCT_LinearMotionFormer"></a> Interface INCT\_LinearMotionFormer

Namespace: [STNCFormers](STNCFormers.md)  
Assembly: STNCFormers.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("CD7B131A-AE6C-4AC4-A364-99B681945459")]
public interface INCT_LinearMotionFormer
```

## Properties

### <a id="STNCFormers_INCT_LinearMotionFormer_ClearGotoMode"></a> ClearGotoMode

```csharp
bool ClearGotoMode { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="STNCFormers_INCT_LinearMotionFormer_ClearAxesIndexes"></a> ClearAxesIndexes\(\)

```csharp
void ClearAxesIndexes()
```

### <a id="STNCFormers_INCT_LinearMotionFormer_InitAxisIndex_System_Int32_"></a> InitAxisIndex\(int\)

```csharp
void InitAxisIndex(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCFormers_INCT_LinearMotionFormer_InitBlock"></a> InitBlock\(\)

```csharp
void InitBlock()
```

### <a id="STNCFormers_INCT_LinearMotionFormer_MakeWorkpath"></a> MakeWorkpath\(\)

```csharp
void MakeWorkpath()
```

### <a id="STNCFormers_INCT_LinearMotionFormer_SetAxisValue_System_Boolean_System_Int32_System_Double_"></a> SetAxisValue\(bool, int, double\)

```csharp
void SetAxisValue(bool Abs, int Index, double Value)
```

#### Parameters

`Abs` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LinearMotionFormer_SetGotoMode_STNCInterpreter_TNCGotoMode_"></a> SetGotoMode\(TNCGotoMode\)

```csharp
void SetGotoMode(TNCGotoMode Mode)
```

#### Parameters

`Mode` [TNCGotoMode](STNCInterpreter.TNCGotoMode.md)

