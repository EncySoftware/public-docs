# <a id="CAMAPI_MachiningToolsImportHelper_TPlanarCurveReader"></a> Class TPlanarCurveReader

Namespace: [CAMAPI.MachiningToolsImportHelper](CAMAPI.MachiningToolsImportHelper.md)  
Assembly: STMachiningToolsImportHelper.dll  

```csharp
public static class TPlanarCurveReader
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[TPlanarCurveReader](CAMAPI.MachiningToolsImportHelper.TPlanarCurveReader.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_MachiningToolsImportHelper_TPlanarCurveReader_GetCurveStruct_MachinigToolsImportTypes_IMTI_PlanarCurveReader_System_Int32_"></a> GetCurveStruct\(IMTI\_PlanarCurveReader, int\)

```csharp
public static TPlanarCurveSpan GetCurveStruct(IMTI_PlanarCurveReader tool, int index)
```

#### Parameters

`tool` [IMTI\_PlanarCurveReader](MachinigToolsImportTypes.IMTI_PlanarCurveReader.md)

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TPlanarCurveSpan](CAMAPI.MachiningToolsImportHelper.TPlanarCurveSpan.md)

### <a id="CAMAPI_MachiningToolsImportHelper_TPlanarCurveReader_GetCurvesList_MachinigToolsImportTypes_IMTI_PlanarCurveReader_"></a> GetCurvesList\(IMTI\_PlanarCurveReader\)

```csharp
public static List<TPlanarCurveSpan> GetCurvesList(IMTI_PlanarCurveReader tool)
```

#### Parameters

`tool` [IMTI\_PlanarCurveReader](MachinigToolsImportTypes.IMTI_PlanarCurveReader.md)

#### Returns

 [List](https://learn.microsoft.com/dotnet/api/system.collections.generic.list\-1)<[TPlanarCurveSpan](CAMAPI.MachiningToolsImportHelper.TPlanarCurveSpan.md)\>

### <a id="CAMAPI_MachiningToolsImportHelper_TPlanarCurveReader_comparePlanarCurves_System_Collections_Generic_List_CAMAPI_MachiningToolsImportHelper_TPlanarCurveSpan__System_Collections_Generic_List_CAMAPI_MachiningToolsImportHelper_TPlanarCurveSpan__"></a> comparePlanarCurves\(List<TPlanarCurveSpan\>, List<TPlanarCurveSpan\>\)

```csharp
public static bool comparePlanarCurves(List<TPlanarCurveSpan> pcsList1, List<TPlanarCurveSpan> pcsList2)
```

#### Parameters

`pcsList1` [List](https://learn.microsoft.com/dotnet/api/system.collections.generic.list\-1)<[TPlanarCurveSpan](CAMAPI.MachiningToolsImportHelper.TPlanarCurveSpan.md)\>

`pcsList2` [List](https://learn.microsoft.com/dotnet/api/system.collections.generic.list\-1)<[TPlanarCurveSpan](CAMAPI.MachiningToolsImportHelper.TPlanarCurveSpan.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

