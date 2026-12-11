# <a id="CAMAPI_ModelFormerTypes_ICamApiPnPPickItem"></a> Interface ICamApiPnPPickItem

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("77758B73-23BD-43DD-9326-DADA339760C7")]
public interface ICamApiPnPPickItem
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiPnPPickItem_ClearanceItem"></a> ClearanceItem

```csharp
ICamApiPnPClearanceItem ClearanceItem { get; }
```

#### Property Value

 [ICamApiPnPClearanceItem](CAMAPI.ModelFormerTypes.ICamApiPnPClearanceItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiPnPPickItem_MachineConfiguration"></a> MachineConfiguration

```csharp
ICamApiMachineConfiguration MachineConfiguration { get; }
```

#### Property Value

 [ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiPnPPickItem_Matrix"></a> Matrix

```csharp
TST3DMatrix Matrix { get; set; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiPnPPickItem_PickOnly"></a> PickOnly

```csharp
bool PickOnly { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

