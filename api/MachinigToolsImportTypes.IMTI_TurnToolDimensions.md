# <a id="MachinigToolsImportTypes_IMTI_TurnToolDimensions"></a> Interface IMTI\_TurnToolDimensions

Namespace: [MachinigToolsImportTypes](MachinigToolsImportTypes.md)  
Assembly: MachinigToolsImportTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("00A5E743-EBB7-47FB-88BB-CBA8848E6ED4")]
public interface IMTI_TurnToolDimensions
```

## Properties

### <a id="MachinigToolsImportTypes_IMTI_TurnToolDimensions_Holder_MachinigToolsImportTypes_TMTI_TurnToolHolderDimensionTypes_"></a> Holder\[TMTI\_TurnToolHolderDimensionTypes\]

```csharp
double Holder[TMTI_TurnToolHolderDimensionTypes DimType] { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="MachinigToolsImportTypes_IMTI_TurnToolDimensions_Insert_MachinigToolsImportTypes_TMTI_TurnToolInsertDimensionTypes_"></a> Insert\[TMTI\_TurnToolInsertDimensionTypes\]

```csharp
double Insert[TMTI_TurnToolInsertDimensionTypes DimType] { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="MachinigToolsImportTypes_IMTI_TurnToolDimensions_IsHolderTypeApplicable_MachinigToolsImportTypes_TMTI_TurnToolHolderDimensionTypes_"></a> IsHolderTypeApplicable\(TMTI\_TurnToolHolderDimensionTypes\)

```csharp
bool IsHolderTypeApplicable(TMTI_TurnToolHolderDimensionTypes DimType)
```

#### Parameters

`DimType` [TMTI\_TurnToolHolderDimensionTypes](MachinigToolsImportTypes.TMTI\_TurnToolHolderDimensionTypes.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="MachinigToolsImportTypes_IMTI_TurnToolDimensions_IsInsertTypeApplicable_MachinigToolsImportTypes_TMTI_TurnToolInsertDimensionTypes_"></a> IsInsertTypeApplicable\(TMTI\_TurnToolInsertDimensionTypes\)

```csharp
bool IsInsertTypeApplicable(TMTI_TurnToolInsertDimensionTypes DimType)
```

#### Parameters

`DimType` [TMTI\_TurnToolInsertDimensionTypes](MachinigToolsImportTypes.TMTI\_TurnToolInsertDimensionTypes.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

