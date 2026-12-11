# <a id="CAMAPI_TechnologyForm_ICamApiTechnologyFormOperationPopup"></a> Interface ICamApiTechnologyFormOperationPopup

Namespace: [CAMAPI.TechnologyForm](CAMAPI.TechnologyForm.md)  
Assembly: CAMAPI.TechnologyForm.dll  

```csharp
[Guid("DBE07EE0-7F1C-4F4D-9C2B-0129E80F38CC")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiTechnologyFormOperationPopup
```

## Methods

### <a id="CAMAPI_TechnologyForm_ICamApiTechnologyFormOperationPopup_AddItem_System_String_System_String_System_Boolean_CAMAPI_TechnologyForm_ICamApiTechnologyFormOperationPopupItemOnClicked_CAMAPI_ResultStatus_TResultStatus__"></a> AddItem\(string, string, bool, ICamApiTechnologyFormOperationPopupItemOnClicked, out TResultStatus\)

```csharp
void AddItem(string Name, string Caption, bool Enabled, ICamApiTechnologyFormOperationPopupItemOnClicked OnClicked, out TResultStatus ResultStatus)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`OnClicked` [ICamApiTechnologyFormOperationPopupItemOnClicked](CAMAPI.TechnologyForm.ICamApiTechnologyFormOperationPopupItemOnClicked.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_TechnologyForm_ICamApiTechnologyFormOperationPopup_Clear_CAMAPI_ResultStatus_TResultStatus__"></a> Clear\(out TResultStatus\)

```csharp
void Clear(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_TechnologyForm_ICamApiTechnologyFormOperationPopup_GetItem_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetItem\(string, out TResultStatus\)

```csharp
ICamApiTechnologyFormOperationPopupItem GetItem(string Name, out TResultStatus ResultStatus)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiTechnologyFormOperationPopupItem](CAMAPI.TechnologyForm.ICamApiTechnologyFormOperationPopupItem.md)

### <a id="CAMAPI_TechnologyForm_ICamApiTechnologyFormOperationPopup_GetItems_CAMAPI_ResultStatus_TResultStatus__"></a> GetItems\(out TResultStatus\)

```csharp
IListString GetItems(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

