# <a id="CAMAPI_MCDFormerTypes_ICamApiExportToolpathCommand_MultiGoto"></a> Interface ICamApiExportToolpathCommand\_MultiGoto

Namespace: [CAMAPI.MCDFormerTypes](CAMAPI.MCDFormerTypes.md)  
Assembly: CAMAPI.MCDFormerTypes.dll  

```csharp
[Guid("2B251880-87E2-448F-B333-9AFF4C68FB95")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiExportToolpathCommand_MultiGoto
```

## Methods

### <a id="CAMAPI_MCDFormerTypes_ICamApiExportToolpathCommand_MultiGoto_BeginMachineAxes_System_Int32_"></a> BeginMachineAxes\(int\)

```csharp
void BeginMachineAxes(int AxesCount)
```

#### Parameters

`AxesCount` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_MCDFormerTypes_ICamApiExportToolpathCommand_MultiGoto_EndMachineAxes"></a> EndMachineAxes\(\)

```csharp
void EndMachineAxes()
```

### <a id="CAMAPI_MCDFormerTypes_ICamApiExportToolpathCommand_MultiGoto_SetEndOrientation_System_Double_System_Double_System_Double_System_Double_"></a> SetEndOrientation\(double, double, double, double\)

```csharp
void SetEndOrientation(double A, double B, double C, double D)
```

#### Parameters

`A` [double](https://learn.microsoft.com/dotnet/api/system.double)

`B` [double](https://learn.microsoft.com/dotnet/api/system.double)

`C` [double](https://learn.microsoft.com/dotnet/api/system.double)

`D` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_MCDFormerTypes_ICamApiExportToolpathCommand_MultiGoto_SetEndPoint_STTypes_TST3DPoint_"></a> SetEndPoint\(TST3DPoint\)

```csharp
void SetEndPoint(TST3DPoint EndPoint)
```

#### Parameters

`EndPoint` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_MCDFormerTypes_ICamApiExportToolpathCommand_MultiGoto_SetMachineAxisValue_System_Int32_System_Double_"></a> SetMachineAxisValue\(int, double\)

```csharp
void SetMachineAxisValue(int AxisID, double AxisValue)
```

#### Parameters

`AxisID` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`AxisValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_MCDFormerTypes_ICamApiExportToolpathCommand_MultiGoto_SetMachineStateFlags_System_Int32_"></a> SetMachineStateFlags\(int\)

```csharp
void SetMachineStateFlags(int MachineStateFlags)
```

#### Parameters

`MachineStateFlags` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_MCDFormerTypes_ICamApiExportToolpathCommand_MultiGoto_SetTime_System_Double_"></a> SetTime\(double\)

```csharp
void SetTime(double Time)
```

#### Parameters

`Time` [double](https://learn.microsoft.com/dotnet/api/system.double)

