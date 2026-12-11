# <a id="STNCAnalyzer_INCT_Analyzer"></a> Interface INCT\_Analyzer

Namespace: [STNCAnalyzer](STNCAnalyzer.md)  
Assembly: STNCAnalyzer.dll  

```csharp
[Guid("2F78C910-8676-492D-9AA3-C462F9E31FE4")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface INCT_Analyzer
```

## Properties

### <a id="STNCAnalyzer_INCT_Analyzer_Brackets"></a> Brackets

```csharp
INCT_Brackets Brackets { get; }
```

#### Property Value

 [INCT\_Brackets](STNCAnalyzer.INCT\_Brackets.md)

### <a id="STNCAnalyzer_INCT_Analyzer_CanUseEqualToAssignRegister"></a> CanUseEqualToAssignRegister

```csharp
bool CanUseEqualToAssignRegister { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCAnalyzer_INCT_Analyzer_Comments"></a> Comments

```csharp
INCT_Comments Comments { get; }
```

#### Property Value

 [INCT\_Comments](STNCAnalyzer.INCT\_Comments.md)

### <a id="STNCAnalyzer_INCT_Analyzer_EndOfLineChars"></a> EndOfLineChars

```csharp
INCT_EndOfLineChars EndOfLineChars { get; }
```

#### Property Value

 [INCT\_EndOfLineChars](STNCAnalyzer.INCT\_EndOfLineChars.md)

### <a id="STNCAnalyzer_INCT_Analyzer_ExcludeEOLChars"></a> ExcludeEOLChars

```csharp
bool ExcludeEOLChars { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCAnalyzer_INCT_Analyzer_LineBeginWithNumber"></a> LineBeginWithNumber

```csharp
bool LineBeginWithNumber { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCAnalyzer_INCT_Analyzer_Quotes"></a> Quotes

```csharp
INCT_Quotes Quotes { get; }
```

#### Property Value

 [INCT\_Quotes](STNCAnalyzer.INCT\_Quotes.md)

### <a id="STNCAnalyzer_INCT_Analyzer_RegistersCanEndWithNumber"></a> RegistersCanEndWithNumber

```csharp
bool RegistersCanEndWithNumber { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCAnalyzer_INCT_Analyzer_RegistersCanEndWithPlusOrMinus"></a> RegistersCanEndWithPlusOrMinus

```csharp
bool RegistersCanEndWithPlusOrMinus { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCAnalyzer_INCT_Analyzer_RegistersContainSpaces"></a> RegistersContainSpaces

```csharp
bool RegistersContainSpaces { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCAnalyzer_INCT_Analyzer_UnionLineChars"></a> UnionLineChars

```csharp
INCT_UnionLineChars UnionLineChars { get; }
```

#### Property Value

 [INCT\_UnionLineChars](STNCAnalyzer.INCT\_UnionLineChars.md)

## Methods

### <a id="STNCAnalyzer_INCT_Analyzer_BeginUpdate"></a> BeginUpdate\(\)

```csharp
void BeginUpdate()
```

### <a id="STNCAnalyzer_INCT_Analyzer_EndUpdate"></a> EndUpdate\(\)

```csharp
void EndUpdate()
```

