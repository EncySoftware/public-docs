# <a id="GeneralUtils_STDefLib_STDef"></a> Class STDef

Namespace: [GeneralUtils.STDefLib](GeneralUtils.STDefLib.md)  
Assembly: GeneralUtils.STDefLib.dll  

Class offers the following built-in general purpose functions and constants: 
1) trigonometric functions;
2) mathematical functions;
3) string functions;
4) other functions

```csharp
public static class STDef
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[STDef](GeneralUtils.STDefLib.STDef.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Fields

### <a id="GeneralUtils_STDefLib_STDef_DegToRad"></a> DegToRad

Converts degrees to radians

```csharp
public const double DegToRad = 0.017453292519943295
```

#### Field Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="GeneralUtils_STDefLib_STDef_DoublePi"></a> DoublePi

Returns 2*Pi

```csharp
public const double DoublePi = 6.283185307179586
```

#### Field Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="GeneralUtils_STDefLib_STDef_HalfPi"></a> HalfPi

Returns Pi/2

```csharp
public const double HalfPi = 1.5707963267948966
```

#### Field Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="GeneralUtils_STDefLib_STDef_RadToDeg"></a> RadToDeg

Converts radians to degrees

```csharp
public const double RadToDeg = 57.29577951308232
```

#### Field Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="GeneralUtils_STDefLib_STDef_TinyZero"></a> TinyZero

Returns 1e-12.

```csharp
public const double TinyZero = 1E-12
```

#### Field Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="GeneralUtils_STDefLib_STDef_Zero"></a> Zero

Returns 1e-6.

```csharp
public const double Zero = 1E-06
```

#### Field Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="GeneralUtils_STDefLib_STDef_Abs_System_Double_"></a> Abs\(double\)

Returns the absolute value of a specified number

```csharp
public static double Abs(double x)
```

#### Parameters

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

Positive or negative number

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

Positive number

### <a id="GeneralUtils_STDefLib_STDef_Abs_System_Int32_"></a> Abs\(int\)

Returns the absolute value of a specified number

```csharp
public static int Abs(int x)
```

#### Parameters

`x` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Positive or negative number

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

Positive number

### <a id="GeneralUtils_STDefLib_STDef_ArcCos_System_Double_"></a> ArcCos\(double\)

Returns the angle whose cosine is the specified number

```csharp
public static double ArcCos(double x)
```

#### Parameters

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

A number representing a cosine, where "x" must be greater than or equal to -1, but less than or equal to 1

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

An angle measured in radians

### <a id="GeneralUtils_STDefLib_STDef_ArcCos_System_Double_GeneralUtils_STDefLib_AngleUnits_"></a> ArcCos\(double, AngleUnits\)

Returns the angle whose cosine is the specified number (in the specified angle type)

```csharp
public static double ArcCos(double x, AngleUnits units)
```

#### Parameters

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

A number representing a cosine, where "x" must be greater than or equal to -1, but less than or equal to 1

`units` [AngleUnits](GeneralUtils.STDefLib.AngleUnits.md)

Angle units (radians or degrees)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

An angle in the specified angle units

### <a id="GeneralUtils_STDefLib_STDef_ArcSin_System_Double_"></a> ArcSin\(double\)

Returns the angle whose sine is the specified number

```csharp
public static double ArcSin(double x)
```

#### Parameters

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

A number representing a sine, where "x" must be greater than or equal to -1, but less than or equal to 1

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

An angle measured in radians

### <a id="GeneralUtils_STDefLib_STDef_ArcSin_System_Double_GeneralUtils_STDefLib_AngleUnits_"></a> ArcSin\(double, AngleUnits\)

Returns the angle whose sine is the specified number (in the specified angle type)

```csharp
public static double ArcSin(double x, AngleUnits units)
```

#### Parameters

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

A number representing a sine, where "x" must be greater than or equal to -1, but less than or equal to 1

`units` [AngleUnits](GeneralUtils.STDefLib.AngleUnits.md)

Angle units (radians or degrees)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

An angle in the specified angle units

### <a id="GeneralUtils_STDefLib_STDef_ArcTan_System_Double_"></a> ArcTan\(double\)

Returns the angle whose tangent is the specified number

```csharp
public static double ArcTan(double x)
```

#### Parameters

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

A number representing a tangent

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

An angle measured in radians

### <a id="GeneralUtils_STDefLib_STDef_ArcTan_System_Double_GeneralUtils_STDefLib_AngleUnits_"></a> ArcTan\(double, AngleUnits\)

Returns the angle whose tangent is the specified number (in the specified angle type)

```csharp
public static double ArcTan(double x, AngleUnits units)
```

#### Parameters

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

A number representing a tangent

`units` [AngleUnits](GeneralUtils.STDefLib.AngleUnits.md)

Angle units (radians or degrees)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

An angle in the specified angle units

### <a id="GeneralUtils_STDefLib_STDef_ArcTan2_System_Double_System_Double_"></a> ArcTan2\(double, double\)

Returns the angle whose tangent is the quotient of two specified numbers

```csharp
public static double ArcTan2(double y, double x)
```

#### Parameters

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

The y coordinate of a point

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

The x coordinate of a point

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

An angle measured in radians

### <a id="GeneralUtils_STDefLib_STDef_ArcTan2_System_Double_System_Double_GeneralUtils_STDefLib_AngleUnits_"></a> ArcTan2\(double, double, AngleUnits\)

Returns the angle whose tangent is the quotient of two specified numbers (in the specified angle type)

```csharp
public static double ArcTan2(double y, double x, AngleUnits units)
```

#### Parameters

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

The y coordinate of a point

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

The x coordinate of a point

`units` [AngleUnits](GeneralUtils.STDefLib.AngleUnits.md)

Angle units (radians or degrees)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

An angle in the specified angle units

### <a id="GeneralUtils_STDefLib_STDef_Chr_System_Int32_"></a> Chr\(int\)

Converts an integer to a character

```csharp
public static string Chr(int x)
```

#### Parameters

`x` [int](https://learn.microsoft.com/dotnet/api/system.int32)

A number to be converted

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

The character

### <a id="GeneralUtils_STDefLib_STDef_Copy_System_String_System_Int32_System_Int32_"></a> Copy\(string, int, int\)

Retrieves a substring from this instance. The substring starts at a specified character position and has a specified length

```csharp
public static string Copy(string s, int start, int count)
```

#### Parameters

`s` [string](https://learn.microsoft.com/dotnet/api/system.string)

Current string

`start` [int](https://learn.microsoft.com/dotnet/api/system.int32)

The zero-based starting character position of a substring in this instance

`count` [int](https://learn.microsoft.com/dotnet/api/system.int32)

The number of characters in the substring

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

A string that is equivalent to the substring of length length that begins at startIndex in this instance

### <a id="GeneralUtils_STDefLib_STDef_Cos_System_Double_"></a> Cos\(double\)

Returns the cosine of the specified angle

```csharp
public static double Cos(double x)
```

#### Parameters

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

An angle, measured in radians

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

The cosine of "x"

### <a id="GeneralUtils_STDefLib_STDef_Cos_System_Double_GeneralUtils_STDefLib_AngleUnits_"></a> Cos\(double, AngleUnits\)

Returns the cosine of the specified angle (in the specified angle type)

```csharp
public static double Cos(double x, AngleUnits units)
```

#### Parameters

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

An angle value

`units` [AngleUnits](GeneralUtils.STDefLib.AngleUnits.md)

Angle units (radians or degrees)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

The cosine of "x"

### <a id="GeneralUtils_STDefLib_STDef_IsEqD_System_Double_System_Double_System_Double_"></a> IsEqD\(double, double, double\)

Returns true if d1==d2 with defined tolerance

```csharp
public static bool IsEqD(double d1, double d2, double tolerance)
```

#### Parameters

`d1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`d2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="GeneralUtils_STDefLib_STDef_IsGeD_System_Double_System_Double_System_Double_"></a> IsGeD\(double, double, double\)

Returns true if a more or equal than b with defined tolerance

```csharp
public static bool IsGeD(double a, double b, double Tol = 0)
```

#### Parameters

`a` [double](https://learn.microsoft.com/dotnet/api/system.double)

`b` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="GeneralUtils_STDefLib_STDef_IsGtD_System_Double_System_Double_System_Double_"></a> IsGtD\(double, double, double\)

Returns true if a more than b with defined tolerance

```csharp
public static bool IsGtD(double a, double b, double Tol = 0)
```

#### Parameters

`a` [double](https://learn.microsoft.com/dotnet/api/system.double)

`b` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="GeneralUtils_STDefLib_STDef_IsLeD_System_Double_System_Double_System_Double_"></a> IsLeD\(double, double, double\)

Returns true if a less or equal than b with defined tolerance

```csharp
public static bool IsLeD(double a, double b, double Tol = 0)
```

#### Parameters

`a` [double](https://learn.microsoft.com/dotnet/api/system.double)

`b` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="GeneralUtils_STDefLib_STDef_IsLtD_System_Double_System_Double_System_Double_"></a> IsLtD\(double, double, double\)

Returns true if a less than b with defined tolerance

```csharp
public static bool IsLtD(double a, double b, double Tol = 0)
```

#### Parameters

`a` [double](https://learn.microsoft.com/dotnet/api/system.double)

`b` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="GeneralUtils_STDefLib_STDef_IsZeroD_System_Double_System_Double_"></a> IsZeroD\(double, double\)

Returns true if d==0 with defined tolerance

```csharp
public static bool IsZeroD(double d, double tolerance)
```

#### Parameters

`d` [double](https://learn.microsoft.com/dotnet/api/system.double)

`tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="GeneralUtils_STDefLib_STDef_Length_System_String_"></a> Length\(string\)

Gets the number of characters in the current string

```csharp
public static int Length(string s)
```

#### Parameters

`s` [string](https://learn.microsoft.com/dotnet/api/system.string)

Current string

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

The number of characters in the current string

### <a id="GeneralUtils_STDefLib_STDef_Ord_System_Char_"></a> Ord\(char\)

Converts a character to an integer

```csharp
public static int Ord(char c)
```

#### Parameters

`c` [char](https://learn.microsoft.com/dotnet/api/system.char)

A character in char-type to be converted

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

Integer value of the character

### <a id="GeneralUtils_STDefLib_STDef_Ord_System_String_"></a> Ord\(string\)

Converts a character to an integer

```csharp
public static int Ord(string s)
```

#### Parameters

`s` [string](https://learn.microsoft.com/dotnet/api/system.string)

A character in string-type to be converted

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

Integer value of the character. If length of "s" ≠ 1, return value = -1

### <a id="GeneralUtils_STDefLib_STDef_Pos_System_String_System_String_System_Int32_"></a> Pos\(string, string, int\)

Reports the zero-based index of the first occurrence of the specified string in this instance. The search starts at a specified character position

```csharp
public static int Pos(string substring, string s, int start = 0)
```

#### Parameters

`substring` [string](https://learn.microsoft.com/dotnet/api/system.string)

The string to seek

`s` [string](https://learn.microsoft.com/dotnet/api/system.string)

Current string

`start` [int](https://learn.microsoft.com/dotnet/api/system.int32)

The search starting position

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

The zero-based index position of value from the start of the current instance if that string is found, or -1 if it is not

### <a id="GeneralUtils_STDefLib_STDef_Refine_System_Double_System_Double_"></a> Refine\(double, double\)

Return zero if Abs(d) less that tolerance, otherwise returns d.

```csharp
public static double Refine(double d, double tolerance)
```

#### Parameters

`d` [double](https://learn.microsoft.com/dotnet/api/system.double)

A double number to be refined

`tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

tolerance value

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="GeneralUtils_STDefLib_STDef_Replace_System_String_System_String_System_String_"></a> Replace\(string, string, string\)

Returns a new string in which all occurrences of a specified string in the current instance are replaced with another specified string

```csharp
public static string Replace(string S, string Sub, string newSub)
```

#### Parameters

`S` [string](https://learn.microsoft.com/dotnet/api/system.string)

The current string in which to replace

`Sub` [string](https://learn.microsoft.com/dotnet/api/system.string)

Old substring to be replaced

`newSub` [string](https://learn.microsoft.com/dotnet/api/system.string)

New substring to be replaced with

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

A string that is equivalent to the current string except that all instances of "Sub" are replaced with "newSub"

### <a id="GeneralUtils_STDefLib_STDef_Round_System_Double_"></a> Round\(double\)

Rounds a double value to the nearest integral value, and rounds midpoint values to the nearest even number

```csharp
public static int Round(double x)
```

#### Parameters

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

A double number to be rounded

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

The integer nearest "x".

### <a id="GeneralUtils_STDefLib_STDef_Round_System_Double_System_Int32_"></a> Round\(double, int\)

Rounds a double value to a specified number of fractional digits, and rounds midpoint values to the nearest even number

```csharp
public static double Round(double x, int digits)
```

#### Parameters

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

A double number to be rounded

`digits` [int](https://learn.microsoft.com/dotnet/api/system.int32)

The number of fractional digits in the return value

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

The number nearest to value that contains a number of fractional digits equal to "digits"

### <a id="GeneralUtils_STDefLib_STDef_STFloatToStr_System_Double_"></a> STFloatToStr\(double\)

Converts the numeric value of this instance to its equivalent string representation

```csharp
public static string STFloatToStr(double d)
```

#### Parameters

`d` [double](https://learn.microsoft.com/dotnet/api/system.double)

Value to be converted

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

The string representation of the value

### <a id="GeneralUtils_STDefLib_STDef_STTryStrToFloat_System_String_System_Double__"></a> STTryStrToFloat\(string, out double\)

Converts the string representation of a number to its float equivalent. A return value indicates whether the conversion succeeded

```csharp
public static bool STTryStrToFloat(string s, out double d)
```

#### Parameters

`s` [string](https://learn.microsoft.com/dotnet/api/system.string)

A string containing a number to convert

`d` [double](https://learn.microsoft.com/dotnet/api/system.double)

When this method returns, contains the float value equivalent of the number contained in "s"

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

"True" if "s" was converted successfully; otherwise, "false".

### <a id="GeneralUtils_STDefLib_STDef_SameText_System_String_System_String_"></a> SameText\(string, string\)

Compares two strings by ordinal value without case sensitivity

```csharp
public static bool SameText(string s1, string s2)
```

#### Parameters

`s1` [string](https://learn.microsoft.com/dotnet/api/system.string)

First string to compare

`s2` [string](https://learn.microsoft.com/dotnet/api/system.string)

Second string to compare

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

"True" if they are equal; otherwise, "False"

### <a id="GeneralUtils_STDefLib_STDef_Sgn_System_Double_"></a> Sgn\(double\)

Returns an integer that indicates the sign of a number

```csharp
public static int Sgn(double x)
```

#### Parameters

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

Positive or negative number

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

A number that indicates the sign of value (-1, 0, 1)

### <a id="GeneralUtils_STDefLib_STDef_Sin_System_Double_"></a> Sin\(double\)

Returns the sine of the specified angle

```csharp
public static double Sin(double x)
```

#### Parameters

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

An angle, measured in radians

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

The sine of "x"

### <a id="GeneralUtils_STDefLib_STDef_Sin_System_Double_GeneralUtils_STDefLib_AngleUnits_"></a> Sin\(double, AngleUnits\)

Returns the sine of the specified angle (in the specified angle type)

```csharp
public static double Sin(double x, AngleUnits units)
```

#### Parameters

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

An angle value

`units` [AngleUnits](GeneralUtils.STDefLib.AngleUnits.md)

Angle units (radians or degrees)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

The sine of "x"

### <a id="GeneralUtils_STDefLib_STDef_Sqr_System_Double_"></a> Sqr\(double\)

Returns the specified number to the second power

```csharp
public static double Sqr(double x)
```

#### Parameters

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

The number to be raised to a power

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

The number raised to the second power

### <a id="GeneralUtils_STDefLib_STDef_Sqrt_System_Double_"></a> Sqrt\(double\)

Returns the square root of a specified number

```csharp
public static double Sqrt(double x)
```

#### Parameters

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

The number whose square root is to be found

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

Value of square root

### <a id="GeneralUtils_STDefLib_STDef_Str_System_Double_"></a> Str\(double\)

Converts the numeric value of this instance to its equivalent string representation

```csharp
public static string Str(double d)
```

#### Parameters

`d` [double](https://learn.microsoft.com/dotnet/api/system.double)

Double value to be converted

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

The string representation of the value

### <a id="GeneralUtils_STDefLib_STDef_Str_System_Int32_"></a> Str\(int\)

Converts the integer value of this instance to its equivalent string representation

```csharp
public static string Str(int n)
```

#### Parameters

`n` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Integer value to be converted

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

The string representation of the value

### <a id="GeneralUtils_STDefLib_STDef_Str_System_Int32_System_Int32_"></a> Str\(int, int\)

Converts the integer value of this instance to its equivalent string representation with the additional option of setting a fixed string width

```csharp
public static string Str(int n, int width)
```

#### Parameters

`n` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Integer value to be converted

`width` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Width ensures that the output line is no less than this width, padded with spaces on the left if necessary

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

The string representation of the value with the additional option of fixed width

### <a id="GeneralUtils_STDefLib_STDef_Str_System_Double_System_Int32_System_Int32_"></a> Str\(double, int, int\)

Converts the double value of this instance to its equivalent string representation with the additional option of setting a fixed string width

```csharp
public static string Str(double d, int IndRound, int width)
```

#### Parameters

`d` [double](https://learn.microsoft.com/dotnet/api/system.double)

Double value to be converted

`IndRound` [int](https://learn.microsoft.com/dotnet/api/system.int32)

The number of fractional digits

`width` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Width ensures that the output line is no less than this width, padded with spaces on the left if necessary

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

The string representation of the value with the additional option of fixed width and round value

### <a id="GeneralUtils_STDefLib_STDef_StringOfChar_System_Char_System_Int32_"></a> StringOfChar\(char, int\)

Generates a sequence of strings containing one duplicate value

```csharp
public static string StringOfChar(char c, int repeatCount)
```

#### Parameters

`c` [char](https://learn.microsoft.com/dotnet/api/system.char)

The value to duplicate the specified number of times

`repeatCount` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Number of duplicates

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

A string containing all duplicates in the specified quantity. Empty string if repeatCount less than 1.

### <a id="GeneralUtils_STDefLib_STDef_Tan_System_Double_"></a> Tan\(double\)

Returns the tangent of the specified angle

```csharp
public static double Tan(double x)
```

#### Parameters

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

An angle, measured in radians

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

The tangent of "x"

### <a id="GeneralUtils_STDefLib_STDef_Tan_System_Double_GeneralUtils_STDefLib_AngleUnits_"></a> Tan\(double, AngleUnits\)

Returns the tangent of the specified angle (in the specified angle type)

```csharp
public static double Tan(double x, AngleUnits units)
```

#### Parameters

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

An angle value

`units` [AngleUnits](GeneralUtils.STDefLib.AngleUnits.md)

Angle units (radians or degrees)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

The tangent of "x"

### <a id="GeneralUtils_STDefLib_STDef_Trunc_System_Double_"></a> Trunc\(double\)

Truncates a double-type value to an integer-type value

```csharp
public static int Trunc(double x)
```

#### Parameters

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

A double number to be truncated

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

Integer value that is the value of "x" rounded toward zero

### <a id="GeneralUtils_STDefLib_STDef_TryStrToInt_System_String_System_Int32__"></a> TryStrToInt\(string, out int\)

Converts the string representation of a number to its integer equivalent. A return value indicates whether the conversion succeeded

```csharp
public static bool TryStrToInt(string s, out int i)
```

#### Parameters

`s` [string](https://learn.microsoft.com/dotnet/api/system.string)

A string containing a number to convert

`i` [int](https://learn.microsoft.com/dotnet/api/system.int32)

When this method returns, contains the integer value equivalent of the number contained in "s"

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

"True" if "s" was converted successfully; otherwise, "false".

