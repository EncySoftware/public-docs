# <a id="CAMAPI_TechnologyForm_ICamApiTechnologyFormOperationPopupItem"></a> Interface ICamApiTechnologyFormOperationPopupItem

Namespace: [CAMAPI.TechnologyForm](CAMAPI.TechnologyForm.md)  
Assembly: CAMAPI.TechnologyForm.dll  

```csharp
[Guid("A1E47FC2-ED08-44FA-AF10-157DA140FB5A")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiTechnologyFormOperationPopupItem
```

## Properties

### <a id="CAMAPI_TechnologyForm_ICamApiTechnologyFormOperationPopupItem_Caption"></a> Caption

```csharp
string Caption { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_TechnologyForm_ICamApiTechnologyFormOperationPopupItem_Enabled"></a> Enabled

```csharp
bool Enabled { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechnologyForm_ICamApiTechnologyFormOperationPopupItem_Name"></a> Name

```csharp
string Name { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_TechnologyForm_ICamApiTechnologyFormOperationPopupItem_OnClicked"></a> OnClicked

```csharp
ICamApiTechnologyFormOperationPopupItemOnClicked OnClicked { get; set; }
```

#### Property Value

 [ICamApiTechnologyFormOperationPopupItemOnClicked](CAMAPI.TechnologyForm.ICamApiTechnologyFormOperationPopupItemOnClicked.md)

