# <a id="CAMIPC_ToolCutting_ICamIpcToolCuttingLibLocalServer"></a> Interface ICamIpcToolCuttingLibLocalServer

Namespace: [CAMIPC.ToolCutting](CAMIPC.ToolCutting.md)  
Assembly: CAMIPC.ToolCutting.dll  

```csharp
[Guid("D7C70DE1-EC2A-4EBF-9FE2-76741D30677D")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcToolCuttingLibLocalServer
```

## Methods

### <a id="CAMIPC_ToolCutting_ICamIpcToolCuttingLibLocalServer_CutMethodsCount"></a> CutMethodsCount\(\)

```csharp
int CutMethodsCount()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ToolCutting_ICamIpcToolCuttingLibLocalServer_GetCutMethodsID_System_Int32_"></a> GetCutMethodsID\(int\)

```csharp
int GetCutMethodsID(int ind)
```

#### Parameters

`ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ToolCutting_ICamIpcToolCuttingLibLocalServer_GetCutMethodsName_System_Int32_"></a> GetCutMethodsName\(int\)

```csharp
string GetCutMethodsName(int ind)
```

#### Parameters

`ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ToolCutting_ICamIpcToolCuttingLibLocalServer_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ToolCutting_ICamIpcToolCuttingLibLocalServer_GetIsWorkpieceMaterialCategory_System_Int32_"></a> GetIsWorkpieceMaterialCategory\(int\)

```csharp
bool GetIsWorkpieceMaterialCategory(int ind)
```

#### Parameters

`ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ToolCutting_ICamIpcToolCuttingLibLocalServer_GetMillFeedSpeed_System_Int32_System_Int32_System_Int32_System_String_System_Double_System_Double_System_Int32_System_Double_System_Double_System_Double__System_Double__"></a> GetMillFeedSpeed\(int, int, int, string, double, double, int, double, double, out double, out double\)

```csharp
bool GetMillFeedSpeed(int CutMethodInd, int WorkMatInd, int ToolMatType, string ToolGradeID, double Diam, double Len, int Construction, double Depth, double Step, out double Feed, out double Speed)
```

#### Parameters

`CutMethodInd` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`WorkMatInd` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ToolMatType` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ToolGradeID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Diam` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Len` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Construction` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Depth` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Step` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Feed` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Speed` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ToolCutting_ICamIpcToolCuttingLibLocalServer_GetToolMaterialCode_System_Int32_"></a> GetToolMaterialCode\(int\)

```csharp
string GetToolMaterialCode(int ind)
```

#### Parameters

`ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ToolCutting_ICamIpcToolCuttingLibLocalServer_GetToolMaterialID_System_Int32_"></a> GetToolMaterialID\(int\)

```csharp
int GetToolMaterialID(int ind)
```

#### Parameters

`ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ToolCutting_ICamIpcToolCuttingLibLocalServer_GetToolMaterialName_System_Int32_"></a> GetToolMaterialName\(int\)

```csharp
string GetToolMaterialName(int ind)
```

#### Parameters

`ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ToolCutting_ICamIpcToolCuttingLibLocalServer_GetWorkpieceMaterialID_System_Int32_"></a> GetWorkpieceMaterialID\(int\)

```csharp
int GetWorkpieceMaterialID(int ind)
```

#### Parameters

`ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ToolCutting_ICamIpcToolCuttingLibLocalServer_GetWorkpieceMaterialName_System_Int32_"></a> GetWorkpieceMaterialName\(int\)

```csharp
string GetWorkpieceMaterialName(int ind)
```

#### Parameters

`ind` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ToolCutting_ICamIpcToolCuttingLibLocalServer_ToolMaterialCount"></a> ToolMaterialCount\(\)

```csharp
int ToolMaterialCount()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ToolCutting_ICamIpcToolCuttingLibLocalServer_WorkpieceMaterialCount"></a> WorkpieceMaterialCount\(\)

```csharp
int WorkpieceMaterialCount()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

