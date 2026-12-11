# <a id="STNCAnalyzer_INCT_Quotes"></a> Interface INCT\_Quotes

Namespace: [STNCAnalyzer](STNCAnalyzer.md)  
Assembly: STNCAnalyzer.dll  

```csharp
[Guid("3AAF718D-903E-41AC-A82A-90E7D00A00F7")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface INCT_Quotes
```

## Properties

### <a id="STNCAnalyzer_INCT_Quotes_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="STNCAnalyzer_INCT_Quotes_Add_System_UInt16_"></a> Add\(ushort\)

```csharp
int Add(ushort Sym)
```

#### Parameters

`Sym` [ushort](https://learn.microsoft.com/dotnet/api/system.uint16)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCAnalyzer_INCT_Quotes_Delete_System_Int32_"></a> Delete\(int\)

```csharp
void Delete(int Idx)
```

#### Parameters

`Idx` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCAnalyzer_INCT_Quotes_Get_System_Int32_System_UInt16__"></a> Get\(int, out ushort\)

```csharp
void Get(int Idx, out ushort Sym)
```

#### Parameters

`Idx` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Sym` [ushort](https://learn.microsoft.com/dotnet/api/system.uint16)

