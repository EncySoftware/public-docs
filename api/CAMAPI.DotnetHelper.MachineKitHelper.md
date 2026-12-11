# <a id="CAMAPI_DotnetHelper_MachineKitHelper"></a> Class MachineKitHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Detached .mKit editing. Dispose every returned wrapper; saving is always explicit

```csharp
public static class MachineKitHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MachineKitHelper](CAMAPI.DotnetHelper.MachineKitHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_AddSocketConnection_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_System_String_System_String_"></a> AddSocketConnection\(ComWrapper<ICamApiMachineKit\>, string, string, string\)

Add a connection to a socket

```csharp
public static void AddSocketConnection(this ComWrapper<ICamApiMachineKit> kit, string componentID, string socketID, string connectionID)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`socketID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`connectionID` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_Close_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__"></a> Close\(ComWrapper<ICamApiMachineKit\>\)

Discard unsaved changes. Dispose the wrapper separately

```csharp
public static void Close(this ComWrapper<ICamApiMachineKit> kit)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_CopyFrom_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_"></a> CopyFrom\(ComWrapper<ICamApiMachineKit\>, ComWrapper<ICamApiMachineKit\>, string\)

Clone a component/connection of another kit with its dependencies; returns the new ID

```csharp
public static string CopyFrom(this ComWrapper<ICamApiMachineKit> kit, ComWrapper<ICamApiMachineKit> source, string id)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_CreateComponent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__CAMAPI_MachineKit_TMachineKitComponentType_System_String_"></a> CreateComponent\(ComWrapper<ICamApiMachineKit\>, TMachineKitComponentType, string\)

Create a standalone component of the specified type and name

```csharp
public static string CreateComponent(this ComWrapper<ICamApiMachineKit> kit, TMachineKitComponentType type, string name = "")
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`type` [TMachineKitComponentType](CAMAPI.MachineKit.TMachineKitComponentType.md)

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_CreateComponentFromModel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_System_String_CAMAPI_MachineKit_TMachineKitRecognitionStatus__"></a> CreateComponentFromModel\(ComWrapper<ICamApiMachineKit\>, string, string, out TMachineKitRecognitionStatus\)

Import a model without choosing a family. Recognition selects the supported component family

```csharp
public static string CreateComponentFromModel(this ComWrapper<ICamApiMachineKit> kit, string name, string fileName, out TMachineKitRecognitionStatus recognitionStatus)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`recognitionStatus` [TMachineKitRecognitionStatus](CAMAPI.MachineKit.TMachineKitRecognitionStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_CreateComponentFromModel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_System_String_"></a> CreateComponentFromModel\(ComWrapper<ICamApiMachineKit\>, string, string\)

Import a model without choosing a family

```csharp
public static string CreateComponentFromModel(this ComWrapper<ICamApiMachineKit> kit, string name, string fileName)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_CreateComponentWithModel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__CAMAPI_MachineKit_TMachineKitComponentType_System_String_System_String_System_Boolean_"></a> CreateComponentWithModel\(ComWrapper<ICamApiMachineKit\>, TMachineKitComponentType, string, string, bool\)

Import owned STEP/IGES geometry for a FlexAdapter or a custom tool. The requested family never changes

```csharp
public static string CreateComponentWithModel(this ComWrapper<ICamApiMachineKit> kit, TMachineKitComponentType type, string name, string fileName, bool runRecognition = false)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`type` [TMachineKitComponentType](CAMAPI.MachineKit.TMachineKitComponentType.md)

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`runRecognition` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_CreateComponentWithModel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__CAMAPI_MachineKit_TMachineKitComponentType_System_String_System_String_System_Boolean_CAMAPI_MachineKit_TMachineKitRecognitionStatus__"></a> CreateComponentWithModel\(ComWrapper<ICamApiMachineKit\>, TMachineKitComponentType, string, string, bool, out TMachineKitRecognitionStatus\)

Import owned STEP/IGES geometry for a FlexAdapter or a custom tool, with the recognition outcome

```csharp
public static string CreateComponentWithModel(this ComWrapper<ICamApiMachineKit> kit, TMachineKitComponentType type, string name, string fileName, bool runRecognition, out TMachineKitRecognitionStatus recognitionStatus)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`type` [TMachineKitComponentType](CAMAPI.MachineKit.TMachineKitComponentType.md)

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`runRecognition` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`recognitionStatus` [TMachineKitRecognitionStatus](CAMAPI.MachineKit.TMachineKitRecognitionStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_CreateConnection_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__CAMAPI_MachineKit_TMachineKitConnectionType_System_String_"></a> CreateConnection\(ComWrapper<ICamApiMachineKit\>, TMachineKitConnectionType, string\)

Create a standalone connection of the specified type and name

```csharp
public static string CreateConnection(this ComWrapper<ICamApiMachineKit> kit, TMachineKitConnectionType type, string name = "")
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`type` [TMachineKitConnectionType](CAMAPI.MachineKit.TMachineKitConnectionType.md)

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_CreateKit_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKitManager__System_String_"></a> CreateKit\(ComWrapper<ICamApiMachineKitManager\>, string\)

Create an empty in-memory kit. The .mKit path must not exist; Save creates it

```csharp
public static ComWrapper<ICamApiMachineKit> CreateKit(this ComWrapper<ICamApiMachineKitManager> manager, string fileName)
```

#### Parameters

`manager` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKitManager](CAMAPI.MachineKit.ICamApiMachineKitManager.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_DeleteComponent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_"></a> DeleteComponent\(ComWrapper<ICamApiMachineKit\>, string\)

Delete a component

```csharp
public static void DeleteComponent(this ComWrapper<ICamApiMachineKit> kit, string id)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_DeleteConnection_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_"></a> DeleteConnection\(ComWrapper<ICamApiMachineKit\>, string\)

Delete a connection. Fails if a component still references it

```csharp
public static void DeleteConnection(this ComWrapper<ICamApiMachineKit> kit, string id)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_FileName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__"></a> FileName\(ComWrapper<ICamApiMachineKit\>\)

Path of the .mKit file

```csharp
public static string FileName(this ComWrapper<ICamApiMachineKit> kit)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_GetComponentModel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_"></a> GetComponentModel\(ComWrapper<ICamApiMachineKit\>, string\)

Model resource ID, or the empty string when no model is assigned

```csharp
public static string GetComponentModel(this ComWrapper<ICamApiMachineKit> kit, string componentID)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_GetComponentOption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_System_String_"></a> GetComponentOption\(ComWrapper<ICamApiMachineKit\>, string, string\)

Value of a structural option

```csharp
public static string GetComponentOption(this ComWrapper<ICamApiMachineKit> kit, string componentID, string key)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_GetComponentOptionValues_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_System_String_"></a> GetComponentOptionValues\(ComWrapper<ICamApiMachineKit\>, string, string\)

Allowed stable option values, not localized inspector captions

```csharp
public static IReadOnlyList<string> GetComponentOptionValues(this ComWrapper<ICamApiMachineKit> kit, string componentID, string key)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_GetComponentOptions_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_"></a> GetComponentOptions\(ComWrapper<ICamApiMachineKit\>, string\)

Stable nonnumeric option keys such as ToolType, HolderType, InsertType, Hand or IsRotary

```csharp
public static IReadOnlyList<string> GetComponentOptions(this ComWrapper<ICamApiMachineKit> kit, string componentID)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_GetComponentType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_"></a> GetComponentType\(ComWrapper<ICamApiMachineKit\>, string\)

Type of a component

```csharp
public static TMachineKitComponentType GetComponentType(this ComWrapper<ICamApiMachineKit> kit, string componentID)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [TMachineKitComponentType](CAMAPI.MachineKit.TMachineKitComponentType.md)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_GetComponents_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__"></a> GetComponents\(ComWrapper<ICamApiMachineKit\>\)

Snapshot of local component IDs

```csharp
public static IReadOnlyList<string> GetComponents(this ComWrapper<ICamApiMachineKit> kit)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_GetConnectionCode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_"></a> GetConnectionCode\(ComWrapper<ICamApiMachineKit\>, string\)

Code of a connection

```csharp
public static string GetConnectionCode(this ComWrapper<ICamApiMachineKit> kit, string id)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_GetConnectionType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_"></a> GetConnectionType\(ComWrapper<ICamApiMachineKit\>, string\)

Type of a connection

```csharp
public static TMachineKitConnectionType GetConnectionType(this ComWrapper<ICamApiMachineKit> kit, string connectionID)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`connectionID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [TMachineKitConnectionType](CAMAPI.MachineKit.TMachineKitConnectionType.md)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_GetConnections_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__"></a> GetConnections\(ComWrapper<ICamApiMachineKit\>\)

Snapshot of local connection IDs

```csharp
public static IReadOnlyList<string> GetConnections(this ComWrapper<ICamApiMachineKit> kit)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_GetModelBodyCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_"></a> GetModelBodyCount\(ComWrapper<ICamApiMachineKit\>, string\)

Materialize the model and return its nonempty geometry body count

```csharp
public static int GetModelBodyCount(this ComWrapper<ICamApiMachineKit> kit, string componentID)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_GetModelMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_"></a> GetModelMatrix\(ComWrapper<ICamApiMachineKit\>, string\)

Model-to-component rigid matrix. Translation is in mm, independent of plug/socket placement

```csharp
public static TST3DMatrix GetModelMatrix(this ComWrapper<ICamApiMachineKit> kit, string componentID)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_GetModelPartRole_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_System_String_"></a> GetModelPartRole\(ComWrapper<ICamApiMachineKit\>, string, string\)

Geometry for a general component; Holder or Insert for a custom tool

```csharp
public static TMachineKitModelPartRole GetModelPartRole(this ComWrapper<ICamApiMachineKit> kit, string componentID, string partPath)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`partPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [TMachineKitModelPartRole](CAMAPI.MachineKit.TMachineKitModelPartRole.md)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_GetModelParts_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_"></a> GetModelParts\(ComWrapper<ICamApiMachineKit\>, string\)

Part paths of the model, stable within the current model snapshot

```csharp
public static IReadOnlyList<string> GetModelParts(this ComWrapper<ICamApiMachineKit> kit, string componentID)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_GetName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_"></a> GetName\(ComWrapper<ICamApiMachineKit\>, string\)

Display name of a component or connection

```csharp
public static string GetName(this ComWrapper<ICamApiMachineKit> kit, string id)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_GetParameter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_System_String_"></a> GetParameter\(ComWrapper<ICamApiMachineKit\>, string, string\)

Native definition value of a parameter

```csharp
public static double GetParameter(this ComWrapper<ICamApiMachineKit> kit, string id, string key)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_GetParameters_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_"></a> GetParameters\(ComWrapper<ICamApiMachineKit\>, string\)

Stable numeric parameter keys

```csharp
public static IReadOnlyList<string> GetParameters(this ComWrapper<ICamApiMachineKit> kit, string id)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_GetPlug_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_"></a> GetPlug\(ComWrapper<ICamApiMachineKit\>, string\)

Connection of the component plug, or the empty string when no plug is assigned

```csharp
public static string GetPlug(this ComWrapper<ICamApiMachineKit> kit, string componentID)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_GetRemoteID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_"></a> GetRemoteID\(ComWrapper<ICamApiMachineKit\>, string\)

Origin/revision ID. Unlike the local ID, it may change after editing

```csharp
public static string GetRemoteID(this ComWrapper<ICamApiMachineKit> kit, string id)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_GetSocketConnections_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_System_String_"></a> GetSocketConnections\(ComWrapper<ICamApiMachineKit\>, string, string\)

Connections assigned to a socket

```csharp
public static IReadOnlyList<string> GetSocketConnections(this ComWrapper<ICamApiMachineKit> kit, string componentID, string socketID)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`socketID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_GetSockets_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_"></a> GetSockets\(ComWrapper<ICamApiMachineKit\>, string\)

Stable socket keys declared by the component definition

```csharp
public static IReadOnlyList<string> GetSockets(this ComWrapper<ICamApiMachineKit> kit, string componentID)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_GetSupportedComponentTypes_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKitManager__"></a> GetSupportedComponentTypes\(ComWrapper<ICamApiMachineKitManager\>\)

Supported standalone component types

```csharp
public static IReadOnlyList<TMachineKitComponentType> GetSupportedComponentTypes(this ComWrapper<ICamApiMachineKitManager> manager)
```

#### Parameters

`manager` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKitManager](CAMAPI.MachineKit.ICamApiMachineKitManager.md)\>

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[TMachineKitComponentType](CAMAPI.MachineKit.TMachineKitComponentType.md)\>

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_GetSupportedConnectionTypes_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKitManager__"></a> GetSupportedConnectionTypes\(ComWrapper<ICamApiMachineKitManager\>\)

Supported standalone connection types

```csharp
public static IReadOnlyList<TMachineKitConnectionType> GetSupportedConnectionTypes(this ComWrapper<ICamApiMachineKitManager> manager)
```

#### Parameters

`manager` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKitManager](CAMAPI.MachineKit.ICamApiMachineKitManager.md)\>

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[TMachineKitConnectionType](CAMAPI.MachineKit.TMachineKitConnectionType.md)\>

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_GetToolSubtype_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_"></a> GetToolSubtype\(ComWrapper<ICamApiMachineKit\>, string\)

Type of the actual cutting or insert part. None denotes a component that is not a tool

```csharp
public static TMachineKitComponentType GetToolSubtype(this ComWrapper<ICamApiMachineKit> kit, string componentID)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [TMachineKitComponentType](CAMAPI.MachineKit.TMachineKitComponentType.md)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_ImportConnection_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_"></a> ImportConnection\(ComWrapper<ICamApiMachineKit\>, ComWrapper<ICamApiMachineKit\>, string\)

Copies a connection from another kit keeping its ID

```csharp
public static void ImportConnection(this ComWrapper<ICamApiMachineKit> kit, ComWrapper<ICamApiMachineKit> source, string id)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_IsClosed_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__"></a> IsClosed\(ComWrapper<ICamApiMachineKit\>\)

True after Close

```csharp
public static bool IsClosed(this ComWrapper<ICamApiMachineKit> kit)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_IsModified_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__"></a> IsModified\(ComWrapper<ICamApiMachineKit\>\)

True when the session has unsaved changes, and when the session fails to tell

```csharp
public static bool IsModified(this ComWrapper<ICamApiMachineKit> kit)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_IsReadOnly_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__"></a> IsReadOnly\(ComWrapper<ICamApiMachineKit\>\)

True when the session cannot be changed

```csharp
public static bool IsReadOnly(this ComWrapper<ICamApiMachineKit> kit)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_OpenKit_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKitManager__System_String_System_Boolean_"></a> OpenKit\(ComWrapper<ICamApiMachineKitManager\>, string, bool\)

Open one .mKit file. Files containing constructions or future versions are rejected

```csharp
public static ComWrapper<ICamApiMachineKit> OpenKit(this ComWrapper<ICamApiMachineKitManager> manager, string fileName, bool readOnly = true)
```

#### Parameters

`manager` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKitManager](CAMAPI.MachineKit.ICamApiMachineKitManager.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`readOnly` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_RecognizeGeometry_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_"></a> RecognizeGeometry\(ComWrapper<ICamApiMachineKit\>, string\)

Recognize an owned model, preserving local ID, user port assignments and edited matrices

```csharp
public static TMachineKitRecognitionStatus RecognizeGeometry(this ComWrapper<ICamApiMachineKit> kit, string componentID)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [TMachineKitRecognitionStatus](CAMAPI.MachineKit.TMachineKitRecognitionStatus.md)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_Reload_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__"></a> Reload\(ComWrapper<ICamApiMachineKit\>\)

Reload the last saved state, discarding unsaved changes

```csharp
public static void Reload(this ComWrapper<ICamApiMachineKit> kit)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_RemoveSocketConnection_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_System_String_System_String_"></a> RemoveSocketConnection\(ComWrapper<ICamApiMachineKit\>, string, string, string\)

Remove a connection from a socket

```csharp
public static void RemoveSocketConnection(this ComWrapper<ICamApiMachineKit> kit, string componentID, string socketID, string connectionID)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`socketID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`connectionID` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_Save_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__"></a> Save\(ComWrapper<ICamApiMachineKit\>\)

Write the session to its file

```csharp
public static void Save(this ComWrapper<ICamApiMachineKit> kit)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_SetComponentModel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_System_String_"></a> SetComponentModel\(ComWrapper<ICamApiMachineKit\>, string, string\)

Replace the geometry without changing the component ID, parameters, connections or model matrix

```csharp
public static void SetComponentModel(this ComWrapper<ICamApiMachineKit> kit, string componentID, string fileName)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_SetComponentOption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_System_String_System_String_"></a> SetComponentOption\(ComWrapper<ICamApiMachineKit\>, string, string, string\)

Change a structural option and normalize the component parameters. Does not run recognition

```csharp
public static void SetComponentOption(this ComWrapper<ICamApiMachineKit> kit, string componentID, string key, string optionValue)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`optionValue` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_SetConnectionCode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_System_String_"></a> SetConnectionCode\(ComWrapper<ICamApiMachineKit\>, string, string\)

Set the code of a connection

```csharp
public static void SetConnectionCode(this ComWrapper<ICamApiMachineKit> kit, string id, string code)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`code` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_SetModelMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_STTypes_TST3DMatrix_"></a> SetModelMatrix\(ComWrapper<ICamApiMachineKit\>, string, TST3DMatrix\)

Set the model-to-component rigid matrix

```csharp
public static void SetModelMatrix(this ComWrapper<ICamApiMachineKit> kit, string componentID, TST3DMatrix matrix)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_SetModelPartRole_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_System_String_CAMAPI_MachineKit_TMachineKitModelPartRole_"></a> SetModelPartRole\(ComWrapper<ICamApiMachineKit\>, string, string, TMachineKitModelPartRole\)

Reassign a part without changing other components that share the original resource

```csharp
public static void SetModelPartRole(this ComWrapper<ICamApiMachineKit> kit, string componentID, string partPath, TMachineKitModelPartRole role)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`partPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`role` [TMachineKitModelPartRole](CAMAPI.MachineKit.TMachineKitModelPartRole.md)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_SetName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_System_String_"></a> SetName\(ComWrapper<ICamApiMachineKit\>, string, string\)

Rename a component or connection

```csharp
public static void SetName(this ComWrapper<ICamApiMachineKit> kit, string id, string name)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_SetParameter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_System_String_System_Double_"></a> SetParameter\(ComWrapper<ICamApiMachineKit\>, string, string, double\)

Set a parameter. Component edits apply core constraints

```csharp
public static void SetParameter(this ComWrapper<ICamApiMachineKit> kit, string id, string key, double number)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`number` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_SetPlug_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_System_String_"></a> SetPlug\(ComWrapper<ICamApiMachineKit\>, string, string\)

Assigns a connection, or clears the plug with the empty string

```csharp
public static void SetPlug(this ComWrapper<ICamApiMachineKit> kit, string componentID, string connectionID)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`connectionID` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_SetSocket_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_System_String_System_String_"></a> SetSocket\(ComWrapper<ICamApiMachineKit\>, string, string, string\)

Replace the socket list with one connection, or clear it with the empty string

```csharp
public static void SetSocket(this ComWrapper<ICamApiMachineKit> kit, string componentID, string socketID, string connectionID)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`socketID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`connectionID` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_SyncConnection_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_System_String_"></a> SyncConnection\(ComWrapper<ICamApiMachineKit\>, ComWrapper<ICamApiMachineKit\>, string, string\)

Replaces the definition of connection id with connection sourceId of another kit

```csharp
public static void SyncConnection(this ComWrapper<ICamApiMachineKit> kit, ComWrapper<ICamApiMachineKit> source, string sourceId, string id)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`sourceId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_TryCreateComponent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__CAMAPI_MachineKit_TMachineKitComponentType_System_String_System_String__CAMAPI_ResultStatus_TResultStatus__"></a> TryCreateComponent\(ComWrapper<ICamApiMachineKit\>, TMachineKitComponentType, string, out string, out TResultStatus\)

Create a component without throwing; false and the status when it fails

```csharp
public static bool TryCreateComponent(this ComWrapper<ICamApiMachineKit> kit, TMachineKitComponentType type, string name, out string componentID, out TResultStatus status)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`type` [TMachineKitComponentType](CAMAPI.MachineKit.TMachineKitComponentType.md)

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_TryCreateComponentFromModel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_System_String_System_String__CAMAPI_MachineKit_TMachineKitRecognitionStatus__CAMAPI_ResultStatus_TResultStatus__"></a> TryCreateComponentFromModel\(ComWrapper<ICamApiMachineKit\>, string, string, out string, out TMachineKitRecognitionStatus, out TResultStatus\)

Import a model without choosing a family and without throwing; false and the status when it fails

```csharp
public static bool TryCreateComponentFromModel(this ComWrapper<ICamApiMachineKit> kit, string name, string fileName, out string componentID, out TMachineKitRecognitionStatus recognitionStatus, out TResultStatus status)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`recognitionStatus` [TMachineKitRecognitionStatus](CAMAPI.MachineKit.TMachineKitRecognitionStatus.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_TryCreateComponentWithModel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__CAMAPI_MachineKit_TMachineKitComponentType_System_String_System_String_System_Boolean_System_String__CAMAPI_MachineKit_TMachineKitRecognitionStatus__CAMAPI_ResultStatus_TResultStatus__"></a> TryCreateComponentWithModel\(ComWrapper<ICamApiMachineKit\>, TMachineKitComponentType, string, string, bool, out string, out TMachineKitRecognitionStatus, out TResultStatus\)

Import owned STEP/IGES geometry for a FlexAdapter or a custom tool without throwing; false and the status
when it fails

```csharp
public static bool TryCreateComponentWithModel(this ComWrapper<ICamApiMachineKit> kit, TMachineKitComponentType type, string name, string fileName, bool runRecognition, out string componentID, out TMachineKitRecognitionStatus recognitionStatus, out TResultStatus status)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`type` [TMachineKitComponentType](CAMAPI.MachineKit.TMachineKitComponentType.md)

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`runRecognition` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`recognitionStatus` [TMachineKitRecognitionStatus](CAMAPI.MachineKit.TMachineKitRecognitionStatus.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MachineKitHelper_TrySetComponentModel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineKit_ICamApiMachineKit__System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetComponentModel\(ComWrapper<ICamApiMachineKit\>, string, string, out TResultStatus\)

Replace the geometry without throwing; false and the status when it fails

```csharp
public static bool TrySetComponentModel(this ComWrapper<ICamApiMachineKit> kit, string componentID, string fileName, out TResultStatus status)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

