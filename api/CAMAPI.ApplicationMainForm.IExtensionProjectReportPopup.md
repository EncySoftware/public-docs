# <a id="CAMAPI_ApplicationMainForm_IExtensionProjectReportPopup"></a> Interface IExtensionProjectReportPopup

Namespace: [CAMAPI.ApplicationMainForm](CAMAPI.ApplicationMainForm.md)  
Assembly: CAMAPI.ApplicationMainForm.dll  

```csharp
[Guid("F6A7B8C9-D0E1-4F2A-3B4C-5D6E7F809102")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IExtensionProjectReportPopup
```

## Properties

### <a id="CAMAPI_ApplicationMainForm_IExtensionProjectReportPopup_ItemsCount"></a> ItemsCount

```csharp
int ItemsCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_ApplicationMainForm_IExtensionProjectReportPopup_ExecuteItem_System_Int32_CAMAPI_Project_ICamApiProject_CAMAPI_ResultStatus_TResultStatus__"></a> ExecuteItem\(int, ICamApiProject, out TResultStatus\)

```csharp
void ExecuteItem(int ItemIndex, ICamApiProject ActiveProject, out TResultStatus ret)
```

#### Parameters

`ItemIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ActiveProject` [ICamApiProject](CAMAPI.Project.ICamApiProject.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ApplicationMainForm_IExtensionProjectReportPopup_GetItemCaption_System_Int32_"></a> GetItemCaption\(int\)

```csharp
string GetItemCaption(int ItemIndex)
```

#### Parameters

`ItemIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

