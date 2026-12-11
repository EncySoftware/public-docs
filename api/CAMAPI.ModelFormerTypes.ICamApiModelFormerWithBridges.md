# <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithBridges"></a> Interface ICamApiModelFormerWithBridges

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("92A57687-34AE-402D-A653-8A02DEDFA0DD")]
public interface ICamApiModelFormerWithBridges
```

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithBridges_ClearBridges_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> ClearBridges\(bool, out TResultStatus\)

```csharp
bool ClearBridges(bool SelectedOnly, out TResultStatus ResultStatus)
```

#### Parameters

`SelectedOnly` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithBridges_CreateBridgeParams"></a> CreateBridgeParams\(\)

```csharp
ICamApiBridgeParams CreateBridgeParams()
```

#### Returns

 [ICamApiBridgeParams](CAMAPI.ModelFormerTypes.ICamApiBridgeParams.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithBridges_GenerateBridges_CAMAPI_ModelFormerTypes_ICamApiBridgeParams_CAMAPI_ResultStatus_TResultStatus__"></a> GenerateBridges\(ICamApiBridgeParams, out TResultStatus\)

```csharp
bool GenerateBridges(ICamApiBridgeParams Params, out TResultStatus ResultStatus)
```

#### Parameters

`Params` [ICamApiBridgeParams](CAMAPI.ModelFormerTypes.ICamApiBridgeParams.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

