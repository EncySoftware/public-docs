# <a id="CAMAPI_GeomModel_ICAMAPIGeometryTreeNode"></a> Interface ICAMAPIGeometryTreeNode

Namespace: [CAMAPI.GeomModel](CAMAPI.GeomModel.md)  
Assembly: CAMAPI.GeomModel.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("FC10179B-0852-4FEC-88C5-C5D66A16AFBA")]
public interface ICAMAPIGeometryTreeNode
```

## Properties

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryTreeNode_Child"></a> Child

```csharp
ICAMAPIGeometryTreeNode Child { get; }
```

#### Property Value

 [ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryTreeNode_DisplayName"></a> DisplayName

```csharp
string DisplayName { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryTreeNode_DoubleNormal"></a> DoubleNormal

```csharp
bool DoubleNormal { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryTreeNode_FullName"></a> FullName

```csharp
string FullName { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryTreeNode_GeometryEntity"></a> GeometryEntity

```csharp
ICAMAPIGeometryEntity GeometryEntity { get; }
```

#### Property Value

 [ICAMAPIGeometryEntity](CAMAPI.GeomModel.ICAMAPIGeometryEntity.md)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryTreeNode_Name"></a> Name

```csharp
string Name { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryTreeNode_ParamsCount"></a> ParamsCount

```csharp
int ParamsCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryTreeNode_Parent"></a> Parent

```csharp
ICAMAPIGeometryTreeNode Parent { get; }
```

#### Property Value

 [ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryTreeNode_Selected"></a> Selected

```csharp
bool Selected { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryTreeNode_Sibling"></a> Sibling

```csharp
ICAMAPIGeometryTreeNode Sibling { get; }
```

#### Property Value

 [ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryTreeNode_VisMeshU"></a> VisMeshU

```csharp
int VisMeshU { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryTreeNode_VisMeshV"></a> VisMeshV

```csharp
int VisMeshV { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryTreeNode_VisTol"></a> VisTol

```csharp
double VisTol { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryTreeNode_Visible"></a> Visible

```csharp
bool Visible { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryTreeNode_AddParam_System_String_CAMAPI_ResultStatus_TCAMAPIGeomParamType_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> AddParam\(string, TCAMAPIGeomParamType, string, out TResultStatus\)

```csharp
void AddParam(string Name, TCAMAPIGeomParamType ParamType, string Value, out TResultStatus ret)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ParamType` [TCAMAPIGeomParamType](CAMAPI.ResultStatus.TCAMAPIGeomParamType.md)

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryTreeNode_AsCadModel_CAMAPI_ResultStatus_TResultStatus__"></a> AsCadModel\(out TResultStatus\)

```csharp
ICadApiModel AsCadModel(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICadApiModel](CADAPI.Model.ICadApiModel.md)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryTreeNode_AsNesting_CAMAPI_ResultStatus_TResultStatus__"></a> AsNesting\(out TResultStatus\)

```csharp
ICamApiNesting AsNesting(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiNesting](CAMAPI.GeomModel.ICamApiNesting.md)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryTreeNode_AsScadModel_CAMAPI_ResultStatus_TResultStatus__"></a> AsScadModel\(out TResultStatus\)

```csharp
IScadApiModel AsScadModel(out TResultStatus status)
```

#### Parameters

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiModel](SCADAPI.Model.IScadApiModel.md)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryTreeNode_DeleteParam_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> DeleteParam\(string, out TResultStatus\)

```csharp
bool DeleteParam(string Name, out TResultStatus ret)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryTreeNode_GetDrawingFolder_CAMAPI_ResultStatus_TResultStatus__"></a> GetDrawingFolder\(out TResultStatus\)

```csharp
ICAMAPIGeometryTreeNode GetDrawingFolder(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryTreeNode_GetParamName_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetParamName\(int, out TResultStatus\)

```csharp
string GetParamName(int Index, out TResultStatus ret)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryTreeNode_GetParamType_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetParamType\(int, out TResultStatus\)

```csharp
TCAMAPIGeomParamType GetParamType(int Index, out TResultStatus ret)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TCAMAPIGeomParamType](CAMAPI.ResultStatus.TCAMAPIGeomParamType.md)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryTreeNode_GetParamValue_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetParamValue\(int, out TResultStatus\)

```csharp
string GetParamValue(int Index, out TResultStatus ret)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryTreeNode_MoveTo_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> MoveTo\(ICAMAPIGeometryTreeNode, bool, out TResultStatus\)

```csharp
ICAMAPIGeometryTreeNode MoveTo(ICAMAPIGeometryTreeNode TargetFolder, bool AsCopy, out TResultStatus ret)
```

#### Parameters

`TargetFolder` [ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)

`AsCopy` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryTreeNode_SetDisplayName_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> SetDisplayName\(string, out TResultStatus\)

```csharp
void SetDisplayName(string Value, out TResultStatus ret)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

