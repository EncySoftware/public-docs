# <a id="CAMIPC_DotnetHelper_ScriptEditorHelper"></a> Class ScriptEditorHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcScriptEditor](CAMIPC.ApplicationMainForm.ICamIpcScriptEditor.md)

```csharp
public static class ScriptEditorHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScriptEditorHelper](CAMIPC.DotnetHelper.ScriptEditorHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ScriptEditorHelper_Load_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcScriptEditor__System_String_"></a> Load\(ComWrapper<ICamIpcScriptEditor\>, string\)

Load a script project/file (.spr) into the editor and show it for editing

```csharp
public static void Load(this ComWrapper<ICamIpcScriptEditor> editorCom, string scriptPath)
```

#### Parameters

`editorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcScriptEditor](CAMIPC.ApplicationMainForm.ICamIpcScriptEditor.md)\>

`scriptPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

