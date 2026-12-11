# <a id="CAMIPC_GeomModel_ICamIpcGeometryTreeNode"></a> Interface ICamIpcGeometryTreeNode

Namespace: [CAMIPC.GeomModel](CAMIPC.GeomModel.md)  
Assembly: CAMIPC.GeomModel.dll  

```csharp
[Guid("2EDBA497-1EE0-44D9-8E1B-431F097FD451")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcGeometryTreeNode
```

## Properties

### <a id="CAMIPC_GeomModel_ICamIpcGeometryTreeNode_Child"></a> Child

```csharp
ICamIpcGeometryTreeNode Child { get; }
```

#### Property Value

 [ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryTreeNode_DisplayName"></a> DisplayName

```csharp
string DisplayName { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryTreeNode_DoubleNormal"></a> DoubleNormal

```csharp
bool DoubleNormal { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryTreeNode_FullName"></a> FullName

```csharp
string FullName { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryTreeNode_GeometryEntity"></a> GeometryEntity

```csharp
ICamIpcGeometryEntity GeometryEntity { get; }
```

#### Property Value

 [ICamIpcGeometryEntity](CAMIPC.GeomModel.ICamIpcGeometryEntity.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryTreeNode_Name"></a> Name

```csharp
string Name { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryTreeNode_ParamsCount"></a> ParamsCount

```csharp
int ParamsCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryTreeNode_Parent"></a> Parent

```csharp
ICamIpcGeometryTreeNode Parent { get; }
```

#### Property Value

 [ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryTreeNode_Selected"></a> Selected

```csharp
bool Selected { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryTreeNode_Sibling"></a> Sibling

```csharp
ICamIpcGeometryTreeNode Sibling { get; }
```

#### Property Value

 [ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryTreeNode_VisMeshU"></a> VisMeshU

```csharp
int VisMeshU { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryTreeNode_VisMeshV"></a> VisMeshV

```csharp
int VisMeshV { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryTreeNode_VisTol"></a> VisTol

```csharp
double VisTol { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryTreeNode_Visible"></a> Visible

```csharp
bool Visible { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMIPC_GeomModel_ICamIpcGeometryTreeNode_AddParam_System_String_CAMAPI_ResultStatus_TCAMAPIGeomParamType_System_String_"></a> AddParam\(string, TCAMAPIGeomParamType, string\)

```csharp
void AddParam(string Name, TCAMAPIGeomParamType ParamType, string Value)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ParamType` [TCAMAPIGeomParamType](CAMAPI.ResultStatus.TCAMAPIGeomParamType.md)

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryTreeNode_AsNesting_CAMIPC_ExecuteContext_TExecuteContext__"></a> AsNesting\(ref TExecuteContext\)

```csharp
ICamIpcNesting AsNesting(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcNesting](CAMIPC.GeomModel.ICamIpcNesting.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryTreeNode_AsScadModel_CAMIPC_ExecuteContext_TExecuteContext__"></a> AsScadModel\(ref TExecuteContext\)

```csharp
IScadIpcModel AsScadModel(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryTreeNode_DeleteParam_System_String_"></a> DeleteParam\(string\)

```csharp
bool DeleteParam(string Name)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryTreeNode_GetCadApiModel_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCadApiModel\(ref TExecuteContext\)

```csharp
ICadIpcModel GetCadApiModel(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICadIpcModel](CADIPC.Model.ICadIpcModel.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryTreeNode_GetDrawingFolder_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetDrawingFolder\(ref TExecuteContext\)

```csharp
ICamIpcGeometryTreeNode GetDrawingFolder(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryTreeNode_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryTreeNode_GetParamName_System_Int32_"></a> GetParamName\(int\)

```csharp
string GetParamName(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryTreeNode_GetParamType_System_Int32_"></a> GetParamType\(int\)

```csharp
TCAMAPIGeomParamType GetParamType(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TCAMAPIGeomParamType](CAMAPI.ResultStatus.TCAMAPIGeomParamType.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryTreeNode_GetParamValue_System_Int32_"></a> GetParamValue\(int\)

```csharp
string GetParamValue(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryTreeNode_MoveTo_CAMIPC_GeomModel_ICamIpcGeometryTreeNode_System_Boolean_"></a> MoveTo\(ICamIpcGeometryTreeNode, bool\)

```csharp
ICamIpcGeometryTreeNode MoveTo(ICamIpcGeometryTreeNode TargetFolder, bool AsCopy)
```

#### Parameters

`TargetFolder` [ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)

`AsCopy` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryTreeNode_SetDisplayName_System_String_"></a> SetDisplayName\(string\)

```csharp
void SetDisplayName(string Value)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

