# <a id="CAMIPC_DotnetHelper_ToolCuttingLibLocalServerHelper"></a> Class ToolCuttingLibLocalServerHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcToolCuttingLibLocalServer](CAMIPC.ToolCutting.ICamIpcToolCuttingLibLocalServer.md) — the library of the feeds and speeds
calculator. Lists are indexed from 1; the calculation takes IDs of the items, not their indices

```csharp
public static class ToolCuttingLibLocalServerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ToolCuttingLibLocalServerHelper](CAMIPC.DotnetHelper.ToolCuttingLibLocalServerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ToolCuttingLibLocalServerHelper_CutMethodsCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolCutting_ICamIpcToolCuttingLibLocalServer__"></a> CutMethodsCount\(ComWrapper<ICamIpcToolCuttingLibLocalServer\>\)

Number of cut methods in the list

```csharp
public static int CutMethodsCount(this ComWrapper<ICamIpcToolCuttingLibLocalServer> libraryCom)
```

#### Parameters

`libraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolCuttingLibLocalServer](CAMIPC.ToolCutting.ICamIpcToolCuttingLibLocalServer.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ToolCuttingLibLocalServerHelper_GetCutMethodId_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolCutting_ICamIpcToolCuttingLibLocalServer__System_Int32_"></a> GetCutMethodId\(ComWrapper<ICamIpcToolCuttingLibLocalServer\>, int\)

ID of the cut method at <code class="paramref">index</code> (from 1)

```csharp
public static int GetCutMethodId(this ComWrapper<ICamIpcToolCuttingLibLocalServer> libraryCom, int index)
```

#### Parameters

`libraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolCuttingLibLocalServer](CAMIPC.ToolCutting.ICamIpcToolCuttingLibLocalServer.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ToolCuttingLibLocalServerHelper_GetCutMethodName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolCutting_ICamIpcToolCuttingLibLocalServer__System_Int32_"></a> GetCutMethodName\(ComWrapper<ICamIpcToolCuttingLibLocalServer\>, int\)

Name of the cut method at <code class="paramref">index</code> (from 1)

```csharp
public static string GetCutMethodName(this ComWrapper<ICamIpcToolCuttingLibLocalServer> libraryCom, int index)
```

#### Parameters

`libraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolCuttingLibLocalServer](CAMIPC.ToolCutting.ICamIpcToolCuttingLibLocalServer.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ToolCuttingLibLocalServerHelper_GetIsWorkpieceMaterialCategory_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolCutting_ICamIpcToolCuttingLibLocalServer__System_Int32_"></a> GetIsWorkpieceMaterialCategory\(ComWrapper<ICamIpcToolCuttingLibLocalServer\>, int\)

The row at <code class="paramref">index</code> (from 1) is a category of materials, not a material

```csharp
public static bool GetIsWorkpieceMaterialCategory(this ComWrapper<ICamIpcToolCuttingLibLocalServer> libraryCom, int index)
```

#### Parameters

`libraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolCuttingLibLocalServer](CAMIPC.ToolCutting.ICamIpcToolCuttingLibLocalServer.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ToolCuttingLibLocalServerHelper_GetMillFeedSpeed_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolCutting_ICamIpcToolCuttingLibLocalServer__System_Int32_System_Int32_System_Int32_System_String_System_Double_System_Double_System_Int32_System_Double_System_Double_System_Double__System_Double__"></a> GetMillFeedSpeed\(ComWrapper<ICamIpcToolCuttingLibLocalServer\>, int, int, int, string, double, double, int, double, double, out double, out double\)

The calculation of the calculator window without the window. Returns false if the library has no data for
the input. <code class="paramref">cuttingSpeed</code> is Vc in m/min; <code class="paramref">feed</code> is the feed per tooth in mm
for milling and the feed per revolution in mm for drilling and turning cut methods

```csharp
public static bool GetMillFeedSpeed(this ComWrapper<ICamIpcToolCuttingLibLocalServer> libraryCom, int cutMethodId, int workpieceMaterialId, int toolMaterialId, string gradeId, double diameter, double length, int construction, double depth, double step, out double feed, out double cuttingSpeed)
```

#### Parameters

`libraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolCuttingLibLocalServer](CAMIPC.ToolCutting.ICamIpcToolCuttingLibLocalServer.md)\>

Library of the calculator

`cutMethodId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

ID of the cut method

`workpieceMaterialId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

ID of the workpiece material

`toolMaterialId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

ID of the tool material

`gradeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

Grade of the tool material, empty — any

`diameter` [double](https://learn.microsoft.com/dotnet/api/system.double)

Diameter of the tool, mm

`length` [double](https://learn.microsoft.com/dotnet/api/system.double)

Length of the tool, mm

`construction` [int](https://learn.microsoft.com/dotnet/api/system.int32)

0 any, 1 solid, 2 indexable

`depth` [double](https://learn.microsoft.com/dotnet/api/system.double)

Depth of cut ap, mm

`step` [double](https://learn.microsoft.com/dotnet/api/system.double)

Width of cut ae, mm

`feed` [double](https://learn.microsoft.com/dotnet/api/system.double)

Feed per tooth or per revolution, mm

`cuttingSpeed` [double](https://learn.microsoft.com/dotnet/api/system.double)

Cutting speed Vc, m/min

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ToolCuttingLibLocalServerHelper_GetToolMaterialCode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolCutting_ICamIpcToolCuttingLibLocalServer__System_Int32_"></a> GetToolMaterialCode\(ComWrapper<ICamIpcToolCuttingLibLocalServer\>, int\)

ISO code of the tool material at <code class="paramref">index</code> (from 1), e.g. HC for coated carbide

```csharp
public static string GetToolMaterialCode(this ComWrapper<ICamIpcToolCuttingLibLocalServer> libraryCom, int index)
```

#### Parameters

`libraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolCuttingLibLocalServer](CAMIPC.ToolCutting.ICamIpcToolCuttingLibLocalServer.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ToolCuttingLibLocalServerHelper_GetToolMaterialId_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolCutting_ICamIpcToolCuttingLibLocalServer__System_Int32_"></a> GetToolMaterialId\(ComWrapper<ICamIpcToolCuttingLibLocalServer\>, int\)

ID of the tool material at <code class="paramref">index</code> (from 1)

```csharp
public static int GetToolMaterialId(this ComWrapper<ICamIpcToolCuttingLibLocalServer> libraryCom, int index)
```

#### Parameters

`libraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolCuttingLibLocalServer](CAMIPC.ToolCutting.ICamIpcToolCuttingLibLocalServer.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ToolCuttingLibLocalServerHelper_GetToolMaterialName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolCutting_ICamIpcToolCuttingLibLocalServer__System_Int32_"></a> GetToolMaterialName\(ComWrapper<ICamIpcToolCuttingLibLocalServer\>, int\)

Name of the tool material at <code class="paramref">index</code> (from 1)

```csharp
public static string GetToolMaterialName(this ComWrapper<ICamIpcToolCuttingLibLocalServer> libraryCom, int index)
```

#### Parameters

`libraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolCuttingLibLocalServer](CAMIPC.ToolCutting.ICamIpcToolCuttingLibLocalServer.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ToolCuttingLibLocalServerHelper_GetWorkpieceMaterialId_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolCutting_ICamIpcToolCuttingLibLocalServer__System_Int32_"></a> GetWorkpieceMaterialId\(ComWrapper<ICamIpcToolCuttingLibLocalServer\>, int\)

ID of the workpiece material at <code class="paramref">index</code> (from 1)

```csharp
public static int GetWorkpieceMaterialId(this ComWrapper<ICamIpcToolCuttingLibLocalServer> libraryCom, int index)
```

#### Parameters

`libraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolCuttingLibLocalServer](CAMIPC.ToolCutting.ICamIpcToolCuttingLibLocalServer.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ToolCuttingLibLocalServerHelper_GetWorkpieceMaterialName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolCutting_ICamIpcToolCuttingLibLocalServer__System_Int32_"></a> GetWorkpieceMaterialName\(ComWrapper<ICamIpcToolCuttingLibLocalServer\>, int\)

Name of the workpiece material at <code class="paramref">index</code> (from 1)

```csharp
public static string GetWorkpieceMaterialName(this ComWrapper<ICamIpcToolCuttingLibLocalServer> libraryCom, int index)
```

#### Parameters

`libraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolCuttingLibLocalServer](CAMIPC.ToolCutting.ICamIpcToolCuttingLibLocalServer.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ToolCuttingLibLocalServerHelper_ToolMaterialCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolCutting_ICamIpcToolCuttingLibLocalServer__"></a> ToolMaterialCount\(ComWrapper<ICamIpcToolCuttingLibLocalServer\>\)

Number of tool materials in the list

```csharp
public static int ToolMaterialCount(this ComWrapper<ICamIpcToolCuttingLibLocalServer> libraryCom)
```

#### Parameters

`libraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolCuttingLibLocalServer](CAMIPC.ToolCutting.ICamIpcToolCuttingLibLocalServer.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ToolCuttingLibLocalServerHelper_WorkpieceMaterialCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolCutting_ICamIpcToolCuttingLibLocalServer__"></a> WorkpieceMaterialCount\(ComWrapper<ICamIpcToolCuttingLibLocalServer\>\)

Number of workpiece materials in the list, categories included

```csharp
public static int WorkpieceMaterialCount(this ComWrapper<ICamIpcToolCuttingLibLocalServer> libraryCom)
```

#### Parameters

`libraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolCuttingLibLocalServer](CAMIPC.ToolCutting.ICamIpcToolCuttingLibLocalServer.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

