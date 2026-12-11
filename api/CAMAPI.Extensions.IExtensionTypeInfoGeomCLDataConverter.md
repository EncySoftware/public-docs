# <a id="CAMAPI_Extensions_IExtensionTypeInfoGeomCLDataConverter"></a> Interface IExtensionTypeInfoGeomCLDataConverter

Namespace: [CAMAPI.Extensions](CAMAPI.Extensions.md)  
Assembly: CAMAPI.Extensions.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("0D151D45-7E5E-4064-9738-0DC1AB1DDD8B")]
public interface IExtensionTypeInfoGeomCLDataConverter
```

## Properties

### <a id="CAMAPI_Extensions_IExtensionTypeInfoGeomCLDataConverter_FilterType"></a> FilterType

```csharp
string FilterType { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_IExtensionTypeInfoGeomCLDataConverter_OperationTypes"></a> OperationTypes

```csharp
IListString OperationTypes { get; }
```

#### Property Value

 [IListString](CAMAPI.Generic.List.IListString.md)

## Methods

### <a id="CAMAPI_Extensions_IExtensionTypeInfoGeomCLDataConverter_SetFilterType_System_String_"></a> SetFilterType\(string\)

```csharp
void SetFilterType(string Value)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_IExtensionTypeInfoGeomCLDataConverter_SetOperationTypes_CAMAPI_Generic_List_IListString_"></a> SetOperationTypes\(IListString\)

```csharp
void SetOperationTypes(IListString Value)
```

#### Parameters

`Value` [IListString](CAMAPI.Generic.List.IListString.md)

