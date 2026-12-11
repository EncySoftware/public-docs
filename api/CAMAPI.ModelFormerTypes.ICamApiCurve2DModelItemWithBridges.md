# <a id="CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItemWithBridges"></a> Interface ICamApiCurve2DModelItemWithBridges

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("C5313544-45D0-4D7E-A08E-5F2AFE859289")]
public interface ICamApiCurve2DModelItemWithBridges
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItemWithBridges_BridgesCount"></a> BridgesCount

```csharp
int BridgesCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItemWithBridges_AddBridge_System_Double_"></a> AddBridge\(double\)

```csharp
ICamApiCurveBridgeModelItem AddBridge(double Position)
```

#### Parameters

`Position` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ICamApiCurveBridgeModelItem](CAMAPI.ModelFormerTypes.ICamApiCurveBridgeModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItemWithBridges_ClearBridges"></a> ClearBridges\(\)

```csharp
void ClearBridges()
```

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItemWithBridges_DeleteBridge_System_Int32_"></a> DeleteBridge\(int\)

```csharp
void DeleteBridge(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItemWithBridges_GetBridge_System_Int32_"></a> GetBridge\(int\)

```csharp
ICamApiCurveBridgeModelItem GetBridge(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamApiCurveBridgeModelItem](CAMAPI.ModelFormerTypes.ICamApiCurveBridgeModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItemWithBridges_InverseBridges"></a> InverseBridges\(\)

```csharp
void InverseBridges()
```

