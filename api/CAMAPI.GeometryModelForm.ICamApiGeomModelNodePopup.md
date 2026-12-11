# <a id="CAMAPI_GeometryModelForm_ICamApiGeomModelNodePopup"></a> Interface ICamApiGeomModelNodePopup

Namespace: [CAMAPI.GeometryModelForm](CAMAPI.GeometryModelForm.md)  
Assembly: CAMAPI.GeometryModelForm.dll  

```csharp
[Guid("F66AFC61-8260-4C59-9C05-9FB88997B102")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiGeomModelNodePopup
```

## Methods

### <a id="CAMAPI_GeometryModelForm_ICamApiGeomModelNodePopup_AddItem_System_String_System_String_System_Boolean_CAMAPI_GeometryModelForm_ICamApiGeomModelNodePopupItemOnClicked_CAMAPI_ResultStatus_TResultStatus__"></a> AddItem\(string, string, bool, ICamApiGeomModelNodePopupItemOnClicked, out TResultStatus\)

```csharp
void AddItem(string Name, string Caption, bool Enabled, ICamApiGeomModelNodePopupItemOnClicked OnClicked, out TResultStatus ResultStatus)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`OnClicked` [ICamApiGeomModelNodePopupItemOnClicked](CAMAPI.GeometryModelForm.ICamApiGeomModelNodePopupItemOnClicked.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_GeometryModelForm_ICamApiGeomModelNodePopup_Clear_CAMAPI_ResultStatus_TResultStatus__"></a> Clear\(out TResultStatus\)

```csharp
void Clear(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_GeometryModelForm_ICamApiGeomModelNodePopup_GetItem_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetItem\(string, out TResultStatus\)

```csharp
ICamApiGeomModelNodePopupItem GetItem(string Name, out TResultStatus ResultStatus)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiGeomModelNodePopupItem](CAMAPI.GeometryModelForm.ICamApiGeomModelNodePopupItem.md)

### <a id="CAMAPI_GeometryModelForm_ICamApiGeomModelNodePopup_GetItems_CAMAPI_ResultStatus_TResultStatus__"></a> GetItems\(out TResultStatus\)

```csharp
IListString GetItems(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

