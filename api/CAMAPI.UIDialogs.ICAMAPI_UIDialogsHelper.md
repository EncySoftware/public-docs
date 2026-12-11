# <a id="CAMAPI_UIDialogs_ICAMAPI_UIDialogsHelper"></a> Interface ICAMAPI\_UIDialogsHelper

Namespace: [CAMAPI.UIDialogs](CAMAPI.UIDialogs.md)  
Assembly: CAMAPI.UIDialogs.dll  

```csharp
[Guid("83EF2033-3F0D-4ADC-B5BD-A9F8F88FD157")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICAMAPI_UIDialogsHelper
```

## Methods

### <a id="CAMAPI_UIDialogs_ICAMAPI_UIDialogsHelper_CreateEmbeddedWindow_System_String_System_Int64_"></a> CreateEmbeddedWindow\(string, long\)

```csharp
ICAMAPI_UIDialogWindow CreateEmbeddedWindow(string WinCaption, long ParentWnd)
```

#### Parameters

`WinCaption` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ParentWnd` [long](https://learn.microsoft.com/dotnet/api/system.int64)

#### Returns

 [ICAMAPI\_UIDialogWindow](CAMAPI.UIDialogs.ICAMAPI\_UIDialogWindow.md)

### <a id="CAMAPI_UIDialogs_ICAMAPI_UIDialogsHelper_CreateWindow_System_String_"></a> CreateWindow\(string\)

```csharp
ICAMAPI_UIDialogWindow CreateWindow(string WinCaption)
```

#### Parameters

`WinCaption` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICAMAPI\_UIDialogWindow](CAMAPI.UIDialogs.ICAMAPI\_UIDialogWindow.md)

### <a id="CAMAPI_UIDialogs_ICAMAPI_UIDialogsHelper_MessageBox_System_String_CAMAPI_UIDialogs_TMessageDialogType_System_UInt16_CAMAPI_UIDialogs_TUIButtonType_System_String_"></a> MessageBox\(string, TMessageDialogType, ushort, TUIButtonType, string\)

```csharp
TUIButtonType MessageBox(string Msg, TMessageDialogType DlgType, ushort Buttons, TUIButtonType DefaultButton, string ATitle)
```

#### Parameters

`Msg` [string](https://learn.microsoft.com/dotnet/api/system.string)

`DlgType` [TMessageDialogType](CAMAPI.UIDialogs.TMessageDialogType.md)

`Buttons` [ushort](https://learn.microsoft.com/dotnet/api/system.uint16)

`DefaultButton` [TUIButtonType](CAMAPI.UIDialogs.TUIButtonType.md)

`ATitle` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [TUIButtonType](CAMAPI.UIDialogs.TUIButtonType.md)

### <a id="CAMAPI_UIDialogs_ICAMAPI_UIDialogsHelper_ProcessMessages"></a> ProcessMessages\(\)

```csharp
void ProcessMessages()
```

### <a id="CAMAPI_UIDialogs_ICAMAPI_UIDialogsHelper_SaveFileDialog_System_String_System_String_System_String_System_String_"></a> SaveFileDialog\(string, string, string, string\)

```csharp
string SaveFileDialog(string Title, string Filter, string InitialFolder, string InitialFile)
```

#### Parameters

`Title` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Filter` [string](https://learn.microsoft.com/dotnet/api/system.string)

`InitialFolder` [string](https://learn.microsoft.com/dotnet/api/system.string)

`InitialFile` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_UIDialogs_ICAMAPI_UIDialogsHelper_SelectFileDialog_System_String_System_String_System_String_"></a> SelectFileDialog\(string, string, string\)

```csharp
string SelectFileDialog(string Title, string Filter, string InitialFolder)
```

#### Parameters

`Title` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Filter` [string](https://learn.microsoft.com/dotnet/api/system.string)

`InitialFolder` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_UIDialogs_ICAMAPI_UIDialogsHelper_SelectFilesDialog_System_String_System_String_System_String_"></a> SelectFilesDialog\(string, string, string\)

```csharp
IListString SelectFilesDialog(string Title, string Filter, string InitialFolder)
```

#### Parameters

`Title` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Filter` [string](https://learn.microsoft.com/dotnet/api/system.string)

`InitialFolder` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMAPI_UIDialogs_ICAMAPI_UIDialogsHelper_SelectFolderDialog_System_String_System_String__"></a> SelectFolderDialog\(string, ref string\)

```csharp
bool SelectFolderDialog(string Title, ref string Folder)
```

#### Parameters

`Title` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Folder` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

