# <a id="CAMIPC_GeomModel_ICamIpcPmiAssociation"></a> Interface ICamIpcPmiAssociation

Namespace: [CAMIPC.GeomModel](CAMIPC.GeomModel.md)  
Assembly: CAMIPC.GeomModel.dll  

```csharp
[Guid("AAAC3DB3-DD61-41DC-90D8-5D7C0FFE2A45")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcPmiAssociation
```

## Properties

### <a id="CAMIPC_GeomModel_ICamIpcPmiAssociation_Node"></a> Node

```csharp
ICamIpcGeometryTreeNode Node { get; }
```

#### Property Value

 [ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)

### <a id="CAMIPC_GeomModel_ICamIpcPmiAssociation_Role"></a> Role

```csharp
TCamApiPmiAssociationRole Role { get; }
```

#### Property Value

 [TCamApiPmiAssociationRole](CAMAPI.GeomModel.TCamApiPmiAssociationRole.md)

## Methods

### <a id="CAMIPC_GeomModel_ICamIpcPmiAssociation_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

