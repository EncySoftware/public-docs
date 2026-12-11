# <a id="CAMAPI_ViewPort_ICamApiMaterialRegistry"></a> Interface ICamApiMaterialRegistry

Namespace: [CAMAPI.ViewPort](CAMAPI.ViewPort.md)  
Assembly: CAMAPI.ViewPort.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("3E57C0A9-1D84-4F62-B035-8A6E79C1D2F5")]
public interface ICamApiMaterialRegistry
```

## Properties

### <a id="CAMAPI_ViewPort_ICamApiMaterialRegistry_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_ViewPort_ICamApiMaterialRegistry_Find_System_String_"></a> Find\(string\)

```csharp
ICamApiMaterialAsset Find(string AssetID)
```

#### Parameters

`AssetID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamApiMaterialAsset](CAMAPI.ViewPort.ICamApiMaterialAsset.md)

### <a id="CAMAPI_ViewPort_ICamApiMaterialRegistry_GetItem_System_Int32_"></a> GetItem\(int\)

```csharp
ICamApiMaterialAsset GetItem(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamApiMaterialAsset](CAMAPI.ViewPort.ICamApiMaterialAsset.md)

