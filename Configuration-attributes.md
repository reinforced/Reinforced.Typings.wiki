All attributes are located under Reinforced.Typings.Attributes namespace and has good XMLDOC. Feel free to use it. All atributes are inheritance-friendly and contains overrideable properties. Here is full list with descriptions and purposes. In table below "Required" means that if you wont place mentioned attribute above member then it will NOT be exported.

##<a name="_toc"></a> Table of contents
- [TsInterface](#TsInterface)
- [TsClass](#TsClass)
- [TsProperty](#TsProperty)
- [TsFunction](#TsFunction)
- [TsEnum](#TsEnum)
- [TsValue](#TsValue)
- [TsParameter](#TsParameter)
- [TsGeneric](#TsGeneric)
- [TsBaseParam](#TsBaseParam)
- [TsIgnore](#TsIgnore)
- [TsAddTypeReference](#TsAddTypeReference)
- [TsFile](#TsFile)
- [TsReference](#TsReference)

##<a name="TsInterface"></a> TsInterface (_required_)
*Result in .ts:* TypeScript interface

*Applicable to:* C# class, C# interface, C# struct

Properties: 

| Property name | Type | Default | Description |
|---------------|------|---------------|-------------|
| AutoI | bool | true | Controls automatical placement on I letter before interface name (e.g. if true then `MyClass` in C# will be translated to `IMyClass` in TypeScript and left unchanged in case of false)|
| AutoExportMethods | bool | true | Controls automatic export of all interface/class methods. If false then you will have to manually arrange `[TsFunction]` above methods being exported |
| AutoExportProperties | bool | true | Similar to `AutoExportMethods` but for properties |
| IncludeNamespace | bool | true | If `true` then exported member will be placed to corresponding `module`. Otherwise will be left in root namespace |
| Name | string | null | Overrides name |
| Namespace | string | null | Overrides namespace (`module`) |
[Back to TOC](#_toc)

##<a name="TsClass"></a> TsClass (_required_)
*Result in .ts:* TypeScript class

*Applicable to:* C# class, C# struct

Properties: 

| Property name | Type | Default | Description |
|---------------|------|---------------|-------------|
| AutoExportMethods | bool | true | Controls automatic export of all interface/class methods. If false then you will have to manually arrange `[TsFunction]` above methods being exported |
| AutoExportProperties | bool | true | Similar to `AutoExportMethods` but for properties |
| AutoExportFields | bool | true | Similar to `AutoExportProperties` but for fields |
| AutoExportConstructors | bool | false | Enables automatic export of class constructor |
| IncludeNamespace | bool | true | If `true` then exported member will be placed to corresponding `module`. Otherwise will be left in root namespace |
| Name | string | null | Overrides name |
| Namespace | string | null | Overrides namespace (`module`) |
| DefaultMethodCodeGenerator | Type | null | Specifies code generator for each class method (see Code generation part for details) |
[Back to TOC](#_toc)

##<a name="TsProperty"></a> TsProperty (_not required_)
*Result in .ts:* TypeScript interface/class field

*Applicable to:* C# class/struct/interface property or field

Properties: 

| Property name | Type | Default | Description |
|---------------|------|---------------|-------------|
| Type | string | null | Overrides member typename in resulting TypeScript. Helpful when property type is not present in your project. E.g. - `JQquery` object. |
| StrongType | Type | null | Similar to `Type`, but you can specify .NET type using `typeof`. It is useful e.g. for delegates. |
| Name | string | null | Overrides name |
| ForceNullable | bool | false | Forces property to be nullable. E.g. `field:boolean` becomes `field?:boolean` when you specify `[TsProperty(ForceNullable = true)]` in attribute configuration |
| ShouldBeCamelCased | bool | false | When `true` then member name will be automatically converted to `camelCase` |
[Back to TOC](#_toc)

##<a name="TsFunction"></a> TsFunction (_not required_)
*Result in .ts:* TypeScript interface/class function (in case of class method body will be exported as `return null;` if method is non-void. Otherwise empty body will be exported)

*Applicable to:* C# class/structure method (warning! access modified will be persisted!)

Properties: 

| Property name | Type | Default | Description |
|---------------|------|---------------|-------------|
| Type | string | null | Overrides member typename in resulting TypeScript. Helpful when property type is not present in your project. E.g. - `JQquery` object. |
| StrongType | Type | null | Similar to `Type`, but you can specify .NET type using typeof. It is useful e.g. for delegates. |
| Name | string | null | Overrides name |
| ShouldBeCamelCased | bool | false | When `true` then member name will be automatically converted to `camelCase` |
[Back to TOC](#_toc)

##<a name="TsEnum"></a> TsEnum (_required_)
*Result in .ts:* TypeScript enumeration

*Applicable to:* C# enumeration

Properties: 

| Property name | Type | Default | Description |
|---------------|------|---------------|-------------|
| IncludeNamespace | bool | true | If `true` then exported member will be placed to corresponding `module`. Otherwise will be left in root namespace |
| Name | string | null | Overrides name |
| Namespace | string | null | Overrides interface namespace (module) |
[Back to TOC](#_toc)

##<a name="TsValue"></a> TsValue (_not required_)
*Result in .ts:* TypeScript	enumeration value

*Applicable to:* C# enumeration value

Properties: 

| Property name | Type | Default | Description |
|---------------|------|---------------|-------------|
| Name | string | null | Overrides name |
[Back to TOC](#_toc)

##<a name="TsParameter"></a> TsParameter (_not required_)
*Result in .ts:* TypeScript function parameter

*Applicable to:* C# method parameter

Properties: 

| Property name | Type | Default | Description |
|---------------|------|---------------|-------------|
| Type | string | null | Overrides member typename in resulting TypeScript. Helpful when property type is not present in your project. E.g. - `JQquery` object. |
| StrongType | Type | null | Similar to `Type`, but you can specify .NET type using `typeof`. It is useful e.g. for delegates. |
| Name | string | null | Overrides name |
| DefaultValue | string | null | Specifies defaul parameter value. Helps to turn `f(arg:boolean)` to `f(arg:boolean = false)` |
| ShouldBeCamelCased | bool | false | When `true` then member name will be automatically converted to `camelCase` |
[Back to TOC](#_toc)

##<a name="TsGeneric"></a> TsGeneric  (_not required_)
*Result in .ts:* TypeScript function/class generic parameter

*Applicable to:* C# method/class generic parameter

Properties: 

| Property name | Type | Default | Description |
|---------------|------|---------------|-------------|
| Type | string | null | Overrides generic parameter typename in resulting TypeScript. Helpful when property type is not present in your project. E.g. - `JQquery` object. |
| StrongType | Type | null | Similar to `Type`, but you can specify .NET type using `typeof`. It is useful e.g. for delegates. |
[Back to TOC](#_toc)

##<a name="TsBaseParam"></a> TsBaseParam  (_partially required_)
*Result in .ts:* `super(...)` call

*Applicable to:* C# class constructor

RT can export classes including constructors. In case of inherited classes and explicit calling of base constructor using `:base(...)` there is no way to retrieve information about base call using reflection. To handle those cases correctly RT has `[TsBaseParam]` attribute. It defines single constructor and it consumes array of strings representing raw TypeScript expressions. They will be used during export and substituted to `super(...)` call in order they follows. 

In case of no inheritance you can enable `AutoExportConstructors` within `[TsClass]`. Constructors will be exported correctly with empty bodies. So there are no more special attributes for constructors.

Properties:

| Property name | Type | Default | Description |
|---------------|------|---------------|-------------|
| Values | string[] | null | Array of strings representing TypeScript expressions. They will be used for `super(...)` call generation in case of TypeScript class exporting |
[Back to TOC](#_toc)

##<a name="TsIgnore"></a> TsIgnore (_not required_)
*Result in .ts:* member will not be exported

*Applicable to:* anything

This attribute has no properties

[Back to TOC](#_toc)

##<a name="TsAddTypeReference"></a> TsAddTypeReference (_not required_)
*Result in .ts:* `///<reference ...>` directive

*Applicable to:* class

This attribute only makes sense in case of [[Export to multiple files|Configuring-multiple-files-export]]

| Property name | Type | Default | Description |
|---------------|------|---------------|-------------|
| RawPath | string | null | Path to file that will be written in `///<reference path="...">` directive that will be placed on top of file containing current class |
| Type | Type | null | Path to _file that contains specified type_ that will be written in `///<reference path="...">` directive that will be placed on top of file containing current class |
[Back to TOC](#_toc)

##<a name="TsFile"></a> TsFile (_not required_)
*Result in .ts:* none

*Applicable to:* class

This attribute only makes sense in case of [[Export to multiple files|Configuring-multiple-files-export]]

| Property name | Type | Default | Description |
|---------------|------|---------------|-------------|
| FileName | string | null | Path to file where to put generated code for current class |
[Back to TOC](#_toc)

##<a name="TsReference"></a> TsReference (_not required_)
*Result in .ts:* `///<reference ...>` directive in each file

*Applicable to:* **assembly**

| Property name | Type | Default | Description |
|---------------|------|---------------|-------------|
| Path | string | null | Path to file that will be written in `///<reference path="...">` directive that will be placed on top of **every generated file**  |

This attribute should be used like `[assembly:TsReference("path_to_file.d.ts")]` at any place

[Back to TOC](#_toc)

