# <a id="CAMAPI_ModelFormerTypes_ICamApiCustomPropGroupProbingAction"></a> Interface ICamApiCustomPropGroupProbingAction

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("B2C3D4E5-F6A7-8901-B2C3-D4E5F6A78901")]
public interface ICamApiCustomPropGroupProbingAction
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiCustomPropGroupProbingAction_GroupCaption"></a> GroupCaption

```csharp
string GroupCaption { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCustomPropGroupProbingAction_PropCount"></a> PropCount

```csharp
int PropCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiCustomPropGroupProbingAction_AddProp"></a> AddProp\(\)

```csharp
ICamApiCustomProbingAction AddProp()
```

#### Returns

 [ICamApiCustomProbingAction](CAMAPI.ModelFormerTypes.ICamApiCustomProbingAction.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCustomPropGroupProbingAction_GetProp_System_Int32_"></a> GetProp\(int\)

```csharp
ICamApiCustomProbingAction GetProp(int ItemIndex)
```

#### Parameters

`ItemIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamApiCustomProbingAction](CAMAPI.ModelFormerTypes.ICamApiCustomProbingAction.md)

