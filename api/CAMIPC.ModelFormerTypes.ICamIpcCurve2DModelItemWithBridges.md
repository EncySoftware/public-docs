# <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItemWithBridges"></a> Interface ICamIpcCurve2DModelItemWithBridges

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[Guid("1012137E-0F7F-48CC-83C0-D8A14AC34305")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcCurve2DModelItemWithBridges
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItemWithBridges_BridgesCount"></a> BridgesCount

```csharp
int BridgesCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItemWithBridges_AddBridge_System_Double_"></a> AddBridge\(double\)

```csharp
ICamIpcCurveBridgeModelItem AddBridge(double Position)
```

#### Parameters

`Position` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ICamIpcCurveBridgeModelItem](CAMIPC.ModelFormerTypes.ICamIpcCurveBridgeModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItemWithBridges_ClearBridges"></a> ClearBridges\(\)

```csharp
void ClearBridges()
```

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItemWithBridges_DeleteBridge_System_Int32_"></a> DeleteBridge\(int\)

```csharp
void DeleteBridge(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItemWithBridges_GetBridge_System_Int32_"></a> GetBridge\(int\)

```csharp
ICamIpcCurveBridgeModelItem GetBridge(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamIpcCurveBridgeModelItem](CAMIPC.ModelFormerTypes.ICamIpcCurveBridgeModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItemWithBridges_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItemWithBridges_InverseBridges"></a> InverseBridges\(\)

```csharp
void InverseBridges()
```

