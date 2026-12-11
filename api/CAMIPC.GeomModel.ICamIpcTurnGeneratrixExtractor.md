# <a id="CAMIPC_GeomModel_ICamIpcTurnGeneratrixExtractor"></a> Interface ICamIpcTurnGeneratrixExtractor

Namespace: [CAMIPC.GeomModel](CAMIPC.GeomModel.md)  
Assembly: CAMIPC.GeomModel.dll  

```csharp
[Guid("69ECE09A-24CC-48B7-B319-D727CAE88C87")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcTurnGeneratrixExtractor
```

## Properties

### <a id="CAMIPC_GeomModel_ICamIpcTurnGeneratrixExtractor_NeedCloseToAxis"></a> NeedCloseToAxis

```csharp
bool NeedCloseToAxis { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_GeomModel_ICamIpcTurnGeneratrixExtractor_NeedJoinCurves"></a> NeedJoinCurves

```csharp
bool NeedJoinCurves { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_GeomModel_ICamIpcTurnGeneratrixExtractor_Receiver"></a> Receiver

```csharp
ICamIpcAbstractCurveReceiver Receiver { get; set; }
```

#### Property Value

 [ICamIpcAbstractCurveReceiver](CAMIPC.CurveTypes.ICamIpcAbstractCurveReceiver.md)

### <a id="CAMIPC_GeomModel_ICamIpcTurnGeneratrixExtractor_SewTolerance"></a> SewTolerance

```csharp
double SewTolerance { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_GeomModel_ICamIpcTurnGeneratrixExtractor_Tolerance"></a> Tolerance

```csharp
double Tolerance { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_GeomModel_ICamIpcTurnGeneratrixExtractor_TurnAxis"></a> TurnAxis

```csharp
TST5DPoint TurnAxis { get; set; }
```

#### Property Value

 [TST5DPoint](STTypes.TST5DPoint.md)

## Methods

### <a id="CAMIPC_GeomModel_ICamIpcTurnGeneratrixExtractor_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_GeomModel_ICamIpcTurnGeneratrixExtractor_MakeGeneratrixForNode_CAMIPC_GeomModel_ICamIpcGeometryTreeNode_CAMIPC_ExecuteContext_TExecuteContext__"></a> MakeGeneratrixForNode\(ICamIpcGeometryTreeNode, ref TExecuteContext\)

```csharp
void MakeGeneratrixForNode(ICamIpcGeometryTreeNode Node, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Node` [ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

