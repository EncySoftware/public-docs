# <a id="STNCAnalyzer_INCT_UnionLineChars"></a> Interface INCT\_UnionLineChars

Namespace: [STNCAnalyzer](STNCAnalyzer.md)  
Assembly: STNCAnalyzer.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("236F80AC-E787-4084-BA52-A9060CDD5276")]
public interface INCT_UnionLineChars
```

## Properties

### <a id="STNCAnalyzer_INCT_UnionLineChars_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="STNCAnalyzer_INCT_UnionLineChars_Add_System_UInt16_"></a> Add\(ushort\)

```csharp
int Add(ushort Sym)
```

#### Parameters

`Sym` [ushort](https://learn.microsoft.com/dotnet/api/system.uint16)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCAnalyzer_INCT_UnionLineChars_Delete_System_Int32_"></a> Delete\(int\)

```csharp
void Delete(int Idx)
```

#### Parameters

`Idx` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCAnalyzer_INCT_UnionLineChars_Get_System_Int32_System_UInt16__"></a> Get\(int, out ushort\)

```csharp
void Get(int Idx, out ushort Sym)
```

#### Parameters

`Idx` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Sym` [ushort](https://learn.microsoft.com/dotnet/api/system.uint16)

