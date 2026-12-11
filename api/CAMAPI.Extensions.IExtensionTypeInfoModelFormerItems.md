# <a id="CAMAPI_Extensions_IExtensionTypeInfoModelFormerItems"></a> Interface IExtensionTypeInfoModelFormerItems

Namespace: [CAMAPI.Extensions](CAMAPI.Extensions.md)  
Assembly: CAMAPI.Extensions.dll  

```csharp
[Guid("BF3208D6-24B5-4D75-93F1-4EA66F5A03BA")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IExtensionTypeInfoModelFormerItems
```

## Properties

### <a id="CAMAPI_Extensions_IExtensionTypeInfoModelFormerItems_FilterType"></a> FilterType

```csharp
string FilterType { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_IExtensionTypeInfoModelFormerItems_ModelFormerTypes"></a> ModelFormerTypes

```csharp
IListString ModelFormerTypes { get; }
```

#### Property Value

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMAPI_Extensions_IExtensionTypeInfoModelFormerItems_OperationTypes"></a> OperationTypes

```csharp
IListString OperationTypes { get; }
```

#### Property Value

 [IListString](CAMAPI.Generic.List.IListString.md)

## Methods

### <a id="CAMAPI_Extensions_IExtensionTypeInfoModelFormerItems_SetFilterType_System_String_"></a> SetFilterType\(string\)

```csharp
void SetFilterType(string Value)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_IExtensionTypeInfoModelFormerItems_SetModelFormerTypes_CAMAPI_Generic_List_IListString_"></a> SetModelFormerTypes\(IListString\)

```csharp
void SetModelFormerTypes(IListString Value)
```

#### Parameters

`Value` [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMAPI_Extensions_IExtensionTypeInfoModelFormerItems_SetOperationTypes_CAMAPI_Generic_List_IListString_"></a> SetOperationTypes\(IListString\)

```csharp
void SetOperationTypes(IListString Value)
```

#### Parameters

`Value` [IListString](CAMAPI.Generic.List.IListString.md)

