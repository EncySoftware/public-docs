# <a id="CAMAPI_MCDFormerTypes_ICamApiExportToolpathReceiver"></a> Interface ICamApiExportToolpathReceiver

Namespace: [CAMAPI.MCDFormerTypes](CAMAPI.MCDFormerTypes.md)  
Assembly: CAMAPI.MCDFormerTypes.dll  

```csharp
[Guid("C7FE41C7-5C43-4265-B83D-93DF1BDFD090")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiExportToolpathReceiver
```

## Methods

### <a id="CAMAPI_MCDFormerTypes_ICamApiExportToolpathReceiver_AddPoint_STTypes_TST3DPoint_"></a> AddPoint\(TST3DPoint\)

```csharp
void AddPoint(TST3DPoint point)
```

#### Parameters

`point` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_MCDFormerTypes_ICamApiExportToolpathReceiver_BeginChildren"></a> BeginChildren\(\)

```csharp
void BeginChildren()
```

### <a id="CAMAPI_MCDFormerTypes_ICamApiExportToolpathReceiver_BeginPoints_STTypes_TST3DMatrix_"></a> BeginPoints\(TST3DMatrix\)

```csharp
void BeginPoints(TST3DMatrix pointsCS)
```

#### Parameters

`pointsCS` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_MCDFormerTypes_ICamApiExportToolpathReceiver_CloseCommand"></a> CloseCommand\(\)

```csharp
void CloseCommand()
```

### <a id="CAMAPI_MCDFormerTypes_ICamApiExportToolpathReceiver_CloseCommandData"></a> CloseCommandData\(\)

```csharp
void CloseCommandData()
```

### <a id="CAMAPI_MCDFormerTypes_ICamApiExportToolpathReceiver_EndChildren"></a> EndChildren\(\)

```csharp
void EndChildren()
```

### <a id="CAMAPI_MCDFormerTypes_ICamApiExportToolpathReceiver_EndPoints"></a> EndPoints\(\)

```csharp
void EndPoints()
```

### <a id="CAMAPI_MCDFormerTypes_ICamApiExportToolpathReceiver_GetCaptionReceiver"></a> GetCaptionReceiver\(\)

```csharp
ICamApiExportToolpathCommand_Caption GetCaptionReceiver()
```

#### Returns

 [ICamApiExportToolpathCommand\_Caption](CAMAPI.MCDFormerTypes.ICamApiExportToolpathCommand\_Caption.md)

### <a id="CAMAPI_MCDFormerTypes_ICamApiExportToolpathReceiver_GetCommandReceiver_System_Int32_"></a> GetCommandReceiver\(int\)

```csharp
ICamApiExportToolpathCommand GetCommandReceiver(int CommandCode)
```

#### Parameters

`CommandCode` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamApiExportToolpathCommand](CAMAPI.MCDFormerTypes.ICamApiExportToolpathCommand.md)

### <a id="CAMAPI_MCDFormerTypes_ICamApiExportToolpathReceiver_OpenCommand_System_Int32_System_UInt64_System_UInt64_"></a> OpenCommand\(int, ulong, ulong\)

```csharp
void OpenCommand(int CommandCode, ulong CommandHandle, ulong ParentCommandHandle)
```

#### Parameters

`CommandCode` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`CommandHandle` [ulong](https://learn.microsoft.com/dotnet/api/system.uint64)

`ParentCommandHandle` [ulong](https://learn.microsoft.com/dotnet/api/system.uint64)

### <a id="CAMAPI_MCDFormerTypes_ICamApiExportToolpathReceiver_OpenCommandData"></a> OpenCommandData\(\)

```csharp
void OpenCommandData()
```

### <a id="CAMAPI_MCDFormerTypes_ICamApiExportToolpathReceiver_SetNormal_STTypes_TST3DPoint_"></a> SetNormal\(TST3DPoint\)

```csharp
void SetNormal(TST3DPoint vZ)
```

#### Parameters

`vZ` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_MCDFormerTypes_ICamApiExportToolpathReceiver_SetOrientation_STTypes_TST3DPoint_STTypes_TST3DPoint_"></a> SetOrientation\(TST3DPoint, TST3DPoint\)

```csharp
void SetOrientation(TST3DPoint vZ, TST3DPoint vX)
```

#### Parameters

`vZ` [TST3DPoint](STTypes.TST3DPoint.md)

`vX` [TST3DPoint](STTypes.TST3DPoint.md)

