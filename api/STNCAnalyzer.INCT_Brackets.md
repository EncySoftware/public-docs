# <a id="STNCAnalyzer_INCT_Brackets"></a> Interface INCT\_Brackets

Namespace: [STNCAnalyzer](STNCAnalyzer.md)  
Assembly: STNCAnalyzer.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("305C3E43-CC2B-4729-889D-14102E9A3A4E")]
public interface INCT_Brackets
```

## Properties

### <a id="STNCAnalyzer_INCT_Brackets_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="STNCAnalyzer_INCT_Brackets_Add_System_UInt16_System_UInt16_"></a> Add\(ushort, ushort\)

```csharp
int Add(ushort Open, ushort Close)
```

#### Parameters

`Open` [ushort](https://learn.microsoft.com/dotnet/api/system.uint16)

`Close` [ushort](https://learn.microsoft.com/dotnet/api/system.uint16)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCAnalyzer_INCT_Brackets_Delete_System_Int32_"></a> Delete\(int\)

```csharp
void Delete(int Idx)
```

#### Parameters

`Idx` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCAnalyzer_INCT_Brackets_Get_System_Int32_System_UInt16__System_UInt16__"></a> Get\(int, out ushort, out ushort\)

```csharp
void Get(int Idx, out ushort Open, out ushort Close)
```

#### Parameters

`Idx` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Open` [ushort](https://learn.microsoft.com/dotnet/api/system.uint16)

`Close` [ushort](https://learn.microsoft.com/dotnet/api/system.uint16)

