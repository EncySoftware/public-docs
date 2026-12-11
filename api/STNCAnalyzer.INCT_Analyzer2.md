# <a id="STNCAnalyzer_INCT_Analyzer2"></a> Interface INCT\_Analyzer2

Namespace: [STNCAnalyzer](STNCAnalyzer.md)  
Assembly: STNCAnalyzer.dll  

```csharp
[Guid("0763F31F-93A2-47F4-964D-9EBF1C5E453A")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface INCT_Analyzer2 : INCT_Analyzer
```

#### Implements

[INCT\_Analyzer](STNCAnalyzer.INCT\_Analyzer.md)

## Properties

### <a id="STNCAnalyzer_INCT_Analyzer2_Brackets"></a> Brackets

```csharp
INCT_Brackets Brackets { get; }
```

#### Property Value

 [INCT\_Brackets](STNCAnalyzer.INCT\_Brackets.md)

### <a id="STNCAnalyzer_INCT_Analyzer2_CanUseEqualToAssignRegister"></a> CanUseEqualToAssignRegister

```csharp
bool CanUseEqualToAssignRegister { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCAnalyzer_INCT_Analyzer2_Comments"></a> Comments

```csharp
INCT_Comments Comments { get; }
```

#### Property Value

 [INCT\_Comments](STNCAnalyzer.INCT\_Comments.md)

### <a id="STNCAnalyzer_INCT_Analyzer2_EndOfLineChars"></a> EndOfLineChars

```csharp
INCT_EndOfLineChars EndOfLineChars { get; }
```

#### Property Value

 [INCT\_EndOfLineChars](STNCAnalyzer.INCT\_EndOfLineChars.md)

### <a id="STNCAnalyzer_INCT_Analyzer2_ExcludeEOLChars"></a> ExcludeEOLChars

```csharp
bool ExcludeEOLChars { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCAnalyzer_INCT_Analyzer2_LineBeginWithNumber"></a> LineBeginWithNumber

```csharp
bool LineBeginWithNumber { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCAnalyzer_INCT_Analyzer2_Quotes"></a> Quotes

```csharp
INCT_Quotes Quotes { get; }
```

#### Property Value

 [INCT\_Quotes](STNCAnalyzer.INCT\_Quotes.md)

### <a id="STNCAnalyzer_INCT_Analyzer2_RegistersCanEndWithNumber"></a> RegistersCanEndWithNumber

```csharp
bool RegistersCanEndWithNumber { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCAnalyzer_INCT_Analyzer2_RegistersCanEndWithPlusOrMinus"></a> RegistersCanEndWithPlusOrMinus

```csharp
bool RegistersCanEndWithPlusOrMinus { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCAnalyzer_INCT_Analyzer2_RegistersCaseSensitivity"></a> RegistersCaseSensitivity

```csharp
bool RegistersCaseSensitivity { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCAnalyzer_INCT_Analyzer2_RegistersContainSpaces"></a> RegistersContainSpaces

```csharp
bool RegistersContainSpaces { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCAnalyzer_INCT_Analyzer2_UnionLineChars"></a> UnionLineChars

```csharp
INCT_UnionLineChars UnionLineChars { get; }
```

#### Property Value

 [INCT\_UnionLineChars](STNCAnalyzer.INCT\_UnionLineChars.md)

## Methods

### <a id="STNCAnalyzer_INCT_Analyzer2_BeginUpdate"></a> BeginUpdate\(\)

```csharp
void BeginUpdate()
```

### <a id="STNCAnalyzer_INCT_Analyzer2_EndUpdate"></a> EndUpdate\(\)

```csharp
void EndUpdate()
```

