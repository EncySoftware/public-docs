# <a id="CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingDialogOnApply"></a> Interface ICAMAPI\_ToolCuttingDialogOnApply

Namespace: [CAMAPI.CuttingControlInt](CAMAPI.CuttingControlInt.md)  
Assembly: CAMAPI.CuttingControlInt.dll  

```csharp
[Guid("C2AAA6E2-A6B2-45C9-B3B3-17F3D3684B47")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICAMAPI_ToolCuttingDialogOnApply
```

## Methods

### <a id="CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingDialogOnApply_OnApply_CAMAPI_CuttingControlInt_TFeedSpeedTypes_System_Double_System_Boolean_"></a> OnApply\(TFeedSpeedTypes, double, bool\)

```csharp
void OnApply(TFeedSpeedTypes FeedSpeedType, double Value, bool IsSetCurrent)
```

#### Parameters

`FeedSpeedType` [TFeedSpeedTypes](CAMAPI.CuttingControlInt.TFeedSpeedTypes.md)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`IsSetCurrent` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingDialogOnApply_OnToolParamsApply_System_String_System_Int32_System_Double_System_Double_System_String_System_String_System_Int32_System_String_"></a> OnToolParamsApply\(string, int, double, double, string, string, int, string\)

```csharp
void OnToolParamsApply(string WorkpieceMat, int WorkpieceMatInd, double Diameter, double OverallLength, string ToolMatTypeCode, string ConstructionCode, int Flutes, string CutMethodCode)
```

#### Parameters

`WorkpieceMat` [string](https://learn.microsoft.com/dotnet/api/system.string)

`WorkpieceMatInd` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Diameter` [double](https://learn.microsoft.com/dotnet/api/system.double)

`OverallLength` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ToolMatTypeCode` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ConstructionCode` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Flutes` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`CutMethodCode` [string](https://learn.microsoft.com/dotnet/api/system.string)

