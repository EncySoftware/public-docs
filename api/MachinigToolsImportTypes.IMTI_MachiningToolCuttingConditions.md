# <a id="MachinigToolsImportTypes_IMTI_MachiningToolCuttingConditions"></a> Interface IMTI\_MachiningToolCuttingConditions

Namespace: [MachinigToolsImportTypes](MachinigToolsImportTypes.md)  
Assembly: MachinigToolsImportTypes.dll  

```csharp
[Guid("0FE3E745-F87B-43F8-95DE-621E2B0CC42C")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IMTI_MachiningToolCuttingConditions
```

## Properties

### <a id="MachinigToolsImportTypes_IMTI_MachiningToolCuttingConditions_Coolant"></a> Coolant

```csharp
IMTI_CoolantTubes Coolant { get; }
```

#### Property Value

 [IMTI\_CoolantTubes](MachinigToolsImportTypes.IMTI\_CoolantTubes.md)

### <a id="MachinigToolsImportTypes_IMTI_MachiningToolCuttingConditions_CuttingSpeed"></a> CuttingSpeed

```csharp
double CuttingSpeed { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="MachinigToolsImportTypes_IMTI_MachiningToolCuttingConditions_CuttingSpeedMode"></a> CuttingSpeedMode

```csharp
TMTI_CuttingSpeedMode CuttingSpeedMode { get; set; }
```

#### Property Value

 [TMTI\_CuttingSpeedMode](MachinigToolsImportTypes.TMTI\_CuttingSpeedMode.md)

### <a id="MachinigToolsImportTypes_IMTI_MachiningToolCuttingConditions_FeedUnits"></a> FeedUnits

```csharp
TMTI_FeedUnits FeedUnits { get; set; }
```

#### Property Value

 [TMTI\_FeedUnits](MachinigToolsImportTypes.TMTI\_FeedUnits.md)

### <a id="MachinigToolsImportTypes_IMTI_MachiningToolCuttingConditions_FeedValue"></a> FeedValue

```csharp
double FeedValue { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="MachinigToolsImportTypes_IMTI_MachiningToolCuttingConditions_RotationDirection"></a> RotationDirection

```csharp
TMTI_RotationDirection RotationDirection { get; set; }
```

#### Property Value

 [TMTI\_RotationDirection](MachinigToolsImportTypes.TMTI\_RotationDirection.md)

### <a id="MachinigToolsImportTypes_IMTI_MachiningToolCuttingConditions_RotationsPerMinute"></a> RotationsPerMinute

```csharp
double RotationsPerMinute { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="MachinigToolsImportTypes_IMTI_MachiningToolCuttingConditions_SpindleGearRange"></a> SpindleGearRange

```csharp
int SpindleGearRange { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

