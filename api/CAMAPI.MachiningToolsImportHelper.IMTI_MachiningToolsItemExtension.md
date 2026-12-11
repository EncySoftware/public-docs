# <a id="CAMAPI_MachiningToolsImportHelper_IMTI_MachiningToolsItemExtension"></a> Class IMTI\_MachiningToolsItemExtension

Namespace: [CAMAPI.MachiningToolsImportHelper](CAMAPI.MachiningToolsImportHelper.md)  
Assembly: STMachiningToolsImportHelper.dll  

```csharp
public static class IMTI_MachiningToolsItemExtension
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[IMTI\_MachiningToolsItemExtension](CAMAPI.MachiningToolsImportHelper.IMTI\_MachiningToolsItemExtension.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_MachiningToolsImportHelper_IMTI_MachiningToolsItemExtension_GetAssemblyComposition_MachinigToolsImportTypes_IMTI_MachiningToolsItem_"></a> GetAssemblyComposition\(IMTI\_MachiningToolsItem\)

Item-by-item composition of the tool assembly, filled by an importer

```csharp
public static IMTI_MachiningToolAssemblyComposition GetAssemblyComposition(this IMTI_MachiningToolsItem tool)
```

#### Parameters

`tool` [IMTI\_MachiningToolsItem](MachinigToolsImportTypes.IMTI_MachiningToolsItem.md)

#### Returns

 [IMTI\_MachiningToolAssemblyComposition](MachinigToolsImportTypes.IMTI_MachiningToolAssemblyComposition.md)

### <a id="CAMAPI_MachiningToolsImportHelper_IMTI_MachiningToolsItemExtension_GetCADModelAdapterPath_MachinigToolsImportTypes_IMTI_MachiningToolsItem_"></a> GetCADModelAdapterPath\(IMTI\_MachiningToolsItem\)

```csharp
public static string GetCADModelAdapterPath(this IMTI_MachiningToolsItem tool)
```

#### Parameters

`tool` [IMTI\_MachiningToolsItem](MachinigToolsImportTypes.IMTI_MachiningToolsItem.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_MachiningToolsImportHelper_IMTI_MachiningToolsItemExtension_GetCuttingConditions_MachinigToolsImportTypes_IMTI_MachiningToolsItem_"></a> GetCuttingConditions\(IMTI\_MachiningToolsItem\)

```csharp
public static IMTI_MachiningToolCuttingConditions GetCuttingConditions(this IMTI_MachiningToolsItem tool)
```

#### Parameters

`tool` [IMTI\_MachiningToolsItem](MachinigToolsImportTypes.IMTI_MachiningToolsItem.md)

#### Returns

 [IMTI\_MachiningToolCuttingConditions](MachinigToolsImportTypes.IMTI_MachiningToolCuttingConditions.md)

### <a id="CAMAPI_MachiningToolsImportHelper_IMTI_MachiningToolsItemExtension_GetDurability_MachinigToolsImportTypes_IMTI_MachiningToolsItem_"></a> GetDurability\(IMTI\_MachiningToolsItem\)

```csharp
public static double GetDurability(this IMTI_MachiningToolsItem tool)
```

#### Parameters

`tool` [IMTI\_MachiningToolsItem](MachinigToolsImportTypes.IMTI_MachiningToolsItem.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_MachiningToolsImportHelper_IMTI_MachiningToolsItemExtension_GetIdentifier_MachinigToolsImportTypes_IMTI_MachiningToolsItem_"></a> GetIdentifier\(IMTI\_MachiningToolsItem\)

```csharp
public static string GetIdentifier(this IMTI_MachiningToolsItem tool)
```

#### Parameters

`tool` [IMTI\_MachiningToolsItem](MachinigToolsImportTypes.IMTI_MachiningToolsItem.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_MachiningToolsImportHelper_IMTI_MachiningToolsItemExtension_GetMagazineNumber_MachinigToolsImportTypes_IMTI_MachiningToolsItem_"></a> GetMagazineNumber\(IMTI\_MachiningToolsItem\)

```csharp
public static int GetMagazineNumber(this IMTI_MachiningToolsItem tool)
```

#### Parameters

`tool` [IMTI\_MachiningToolsItem](MachinigToolsImportTypes.IMTI_MachiningToolsItem.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_MachiningToolsImportHelper_IMTI_MachiningToolsItemExtension_GetName_MachinigToolsImportTypes_IMTI_MachiningToolsItem_"></a> GetName\(IMTI\_MachiningToolsItem\)

```csharp
public static string GetName(this IMTI_MachiningToolsItem tool)
```

#### Parameters

`tool` [IMTI\_MachiningToolsItem](MachinigToolsImportTypes.IMTI_MachiningToolsItem.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_MachiningToolsImportHelper_IMTI_MachiningToolsItemExtension_GetToolNumber_MachinigToolsImportTypes_IMTI_MachiningToolsItem_"></a> GetToolNumber\(IMTI\_MachiningToolsItem\)

```csharp
public static int GetToolNumber(this IMTI_MachiningToolsItem tool)
```

#### Parameters

`tool` [IMTI\_MachiningToolsItem](MachinigToolsImportTypes.IMTI_MachiningToolsItem.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_MachiningToolsImportHelper_IMTI_MachiningToolsItemExtension_GetUnits_MachinigToolsImportTypes_IMTI_MachiningToolsItem_"></a> GetUnits\(IMTI\_MachiningToolsItem\)

```csharp
public static TMTI_LinearUnits GetUnits(this IMTI_MachiningToolsItem tool)
```

#### Parameters

`tool` [IMTI\_MachiningToolsItem](MachinigToolsImportTypes.IMTI_MachiningToolsItem.md)

#### Returns

 [TMTI\_LinearUnits](MachinigToolsImportTypes.TMTI_LinearUnits.md)

### <a id="CAMAPI_MachiningToolsImportHelper_IMTI_MachiningToolsItemExtension_SetCADModelAdapterPath_MachinigToolsImportTypes_IMTI_MachiningToolsItem_System_String_"></a> SetCADModelAdapterPath\(IMTI\_MachiningToolsItem, string\)

```csharp
public static void SetCADModelAdapterPath(this IMTI_MachiningToolsItem tool, string path)
```

#### Parameters

`tool` [IMTI\_MachiningToolsItem](MachinigToolsImportTypes.IMTI_MachiningToolsItem.md)

`path` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_MachiningToolsImportHelper_IMTI_MachiningToolsItemExtension_SetDurability_MachinigToolsImportTypes_IMTI_MachiningToolsItem_System_Double_"></a> SetDurability\(IMTI\_MachiningToolsItem, double\)

```csharp
public static void SetDurability(this IMTI_MachiningToolsItem tool, double value)
```

#### Parameters

`tool` [IMTI\_MachiningToolsItem](MachinigToolsImportTypes.IMTI_MachiningToolsItem.md)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_MachiningToolsImportHelper_IMTI_MachiningToolsItemExtension_SetIdentifier_MachinigToolsImportTypes_IMTI_MachiningToolsItem_System_String_"></a> SetIdentifier\(IMTI\_MachiningToolsItem, string\)

```csharp
public static void SetIdentifier(this IMTI_MachiningToolsItem tool, string id)
```

#### Parameters

`tool` [IMTI\_MachiningToolsItem](MachinigToolsImportTypes.IMTI_MachiningToolsItem.md)

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_MachiningToolsImportHelper_IMTI_MachiningToolsItemExtension_SetMagazineNumber_MachinigToolsImportTypes_IMTI_MachiningToolsItem_System_Int32_"></a> SetMagazineNumber\(IMTI\_MachiningToolsItem, int\)

```csharp
public static void SetMagazineNumber(this IMTI_MachiningToolsItem tool, int number)
```

#### Parameters

`tool` [IMTI\_MachiningToolsItem](MachinigToolsImportTypes.IMTI_MachiningToolsItem.md)

`number` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_MachiningToolsImportHelper_IMTI_MachiningToolsItemExtension_SetName_MachinigToolsImportTypes_IMTI_MachiningToolsItem_System_String_"></a> SetName\(IMTI\_MachiningToolsItem, string\)

```csharp
public static void SetName(this IMTI_MachiningToolsItem tool, string name)
```

#### Parameters

`tool` [IMTI\_MachiningToolsItem](MachinigToolsImportTypes.IMTI_MachiningToolsItem.md)

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_MachiningToolsImportHelper_IMTI_MachiningToolsItemExtension_SetToolNumber_MachinigToolsImportTypes_IMTI_MachiningToolsItem_System_Int32_"></a> SetToolNumber\(IMTI\_MachiningToolsItem, int\)

```csharp
public static void SetToolNumber(this IMTI_MachiningToolsItem tool, int number)
```

#### Parameters

`tool` [IMTI\_MachiningToolsItem](MachinigToolsImportTypes.IMTI_MachiningToolsItem.md)

`number` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_MachiningToolsImportHelper_IMTI_MachiningToolsItemExtension_SetUnits_MachinigToolsImportTypes_IMTI_MachiningToolsItem_MachinigToolsImportTypes_TMTI_LinearUnits_"></a> SetUnits\(IMTI\_MachiningToolsItem, TMTI\_LinearUnits\)

```csharp
public static void SetUnits(this IMTI_MachiningToolsItem tool, TMTI_LinearUnits units)
```

#### Parameters

`tool` [IMTI\_MachiningToolsItem](MachinigToolsImportTypes.IMTI_MachiningToolsItem.md)

`units` [TMTI\_LinearUnits](MachinigToolsImportTypes.TMTI_LinearUnits.md)

