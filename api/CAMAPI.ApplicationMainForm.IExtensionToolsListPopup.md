# <a id="CAMAPI_ApplicationMainForm_IExtensionToolsListPopup"></a> Interface IExtensionToolsListPopup

Namespace: [CAMAPI.ApplicationMainForm](CAMAPI.ApplicationMainForm.md)  
Assembly: CAMAPI.ApplicationMainForm.dll  

```csharp
[Guid("10C0ED86-2F29-4431-8C21-798028752841")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IExtensionToolsListPopup
```

## Properties

### <a id="CAMAPI_ApplicationMainForm_IExtensionToolsListPopup_ItemsCount"></a> ItemsCount

```csharp
int ItemsCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_ApplicationMainForm_IExtensionToolsListPopup_ExecuteItem_System_Int32_CAMAPI_Project_ICamApiProject_CAMAPI_ResultStatus_TResultStatus__"></a> ExecuteItem\(int, ICamApiProject, out TResultStatus\)

```csharp
void ExecuteItem(int ItemIndex, ICamApiProject ActiveProject, out TResultStatus ret)
```

#### Parameters

`ItemIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ActiveProject` [ICamApiProject](CAMAPI.Project.ICamApiProject.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ApplicationMainForm_IExtensionToolsListPopup_GetItemCaption_System_Int32_"></a> GetItemCaption\(int\)

```csharp
string GetItemCaption(int ItemIndex)
```

#### Parameters

`ItemIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

