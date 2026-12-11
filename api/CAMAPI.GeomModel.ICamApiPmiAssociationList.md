# <a id="CAMAPI_GeomModel_ICamApiPmiAssociationList"></a> Interface ICamApiPmiAssociationList

Namespace: [CAMAPI.GeomModel](CAMAPI.GeomModel.md)  
Assembly: CAMAPI.GeomModel.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("F4DF244E-A599-470F-A5F1-40B5B6AC6EC5")]
public interface ICamApiPmiAssociationList
```

## Properties

### <a id="CAMAPI_GeomModel_ICamApiPmiAssociationList_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_GeomModel_ICamApiPmiAssociationList_GetAssociation_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetAssociation\(int, out TResultStatus\)

```csharp
ICamApiPmiAssociation GetAssociation(int Index, out TResultStatus ret)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiPmiAssociation](CAMAPI.GeomModel.ICamApiPmiAssociation.md)

