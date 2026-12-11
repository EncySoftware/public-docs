# <a id="CAMAPI_ViewPort_ICamApiInstancedVO"></a> Interface ICamApiInstancedVO

Namespace: [CAMAPI.ViewPort](CAMAPI.ViewPort.md)  
Assembly: CAMAPI.ViewPort.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("A2E7C9D5-4B18-4F63-9C20-7E5A1D3B8F42")]
public interface ICamApiInstancedVO
```

## Properties

### <a id="CAMAPI_ViewPort_ICamApiInstancedVO_InstanceCount"></a> InstanceCount

```csharp
int InstanceCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_ViewPort_ICamApiInstancedVO_AddInstance_STTypes_TST3DMatrix_"></a> AddInstance\(TST3DMatrix\)

```csharp
void AddInstance(TST3DMatrix Transform)
```

#### Parameters

`Transform` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_ViewPort_ICamApiInstancedVO_ClearInstances"></a> ClearInstances\(\)

```csharp
void ClearInstances()
```

