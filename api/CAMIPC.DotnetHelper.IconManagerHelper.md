# <a id="CAMIPC_DotnetHelper_IconManagerHelper"></a> Class IconManagerHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcIconManager](CAMIPC.ApplicationMainForm.ICamIpcIconManager.md)

```csharp
public static class IconManagerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[IconManagerHelper](CAMIPC.DotnetHelper.IconManagerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_IconManagerHelper_SaveInspectorIcon_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcIconManager__System_String_System_Int32_System_String_"></a> SaveInspectorIcon\(ComWrapper<ICamIpcIconManager\>, string, int, string\)

Save into a PNG file the icon of an image file of a parameter of an operation or of a value of an
enumeration, the one the inspector of the parameters of the operation draws in the current theme. The icon is
square, on a transparent background. An image file without a vector icon gives its picture as the list of
values of an enumeration draws it. Throws, and the file is not written, when there is no icon for the image
file, the size is out of range or the file name is not full

```csharp
public static void SaveInspectorIcon(this ComWrapper<ICamIpcIconManager> managerCom, string imageFile, int sizePx, string fileName)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcIconManager](CAMIPC.ApplicationMainForm.ICamIpcIconManager.md)\>

Icon manager

`imageFile` [string](https://learn.microsoft.com/dotnet/api/system.string)

Value of the ImageFile attribute: of a parameter, computed for its current value, or of a value of an
enumeration

`sizePx` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Width and height of the icon in pixels, from 1 to 64

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

Full name of the PNG file CAM application writes; an existing file is overwritten

