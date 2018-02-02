OpenAPI.NET C# Comment Reader utilizes native VS XML annotations to construct the OpenAPI document for the service. 

First, make sure that you have enabled your XML annotations for your project to be dropped as part of the Build output. This XML file is needed as an input to the C# Comment Reader.

To do so, in Visual Studio, right click on your project and Select _Properties_. Then choose the _Build_ tab, scroll down to _Output_ section and ensure that _XML documentation file_ is checked. Set the file path to: `bin\[YourServiceName].XML` or another file path of your choosing.

You can see the buildable code samples that show you how to annotate your code [here] (https://github.com/Microsoft/OpenAPI.NET.CSharpComment/tree/master/test/Microsoft.OpenApi.CSharpComment.Reader.Tests.SampleApis/Controllers). You can also see full tag-by-tag annotation guide below. 

_All tags are optional EXCEPT `<url>` and `<verb>`._

#### `<url>` 
Example: `<url>http://localhost:9000/V1/samples</url>`

|  Part of the tag   | JSON pointer to corresponding OpenAPI document (V3.0) entity  | Remarks |
|:-------------:| -----|-----|
| Relative path in Text | `#/paths` | For example, if the text is `http://localhost:9000/V1/samples`, then only `/V1/samples` is parsed into the path identifier. |

#### `<verb>` 
Example: `<verb>GET</verb>`

|  Part of the tag   | JSON pointer to corresponding OpenAPI document (V3.0) entity  | Remarks |
|:-------------:| -----|-----|
| Text | `#/paths/{path}` |

#### `<group>` 
Example: `<group>Sample V1</group>`

|  Part of the tag   | JSON pointer to corresponding OpenAPI document (V3.0) entity  | Remarks |
|:-------------:| -----|-----|
| Text | `#/paths/{path}/{method}/tags` |

#### `<summary>`
Example: `<summary>API summary<summary>`

|  Part of the tag   | JSON pointer to corresponding OpenAPI document (V3.0) entity  | Remarks |
|:-------------:| -----|-----|
| Text |`#/paths/{path}/{method}/summary` |  |

#### `<remarks>`
Example: `<remarks>API description<remarks>`

|  Part of the tag   | JSON pointer to corresponding OpenAPI document (V3.0) entity  | Remarks |
|:-------------:| -----|-----|
| Text |`#/paths/{path}/{method}/description` |  |

#### `<param>` when `in` attribute is not `body` 
Example: `<param name="sampleHeaderParam1" cref="float" in="header">Header param 1</param>`

Alternate tag(s) allowed: 
* `<queryParam>` (equivalent to `<param in="query">`)
* `<headerParam>` (equivalent to `<param in="header">`)
* `<pathParam>` (equivalent to `<param in="path">`) 

Remarks: If `in` attribute is not given but the parameter name is present in the `<url>` tag, the processor will also automatically populate the `in` attribute for that `<param>` tag as either `path` or `query` as appropriate.

|  Part of the tag   | JSON pointer to corresponding OpenAPI document (V3.0) entity  | Remarks |
|:-------------:| -----|-----|
| Text | `#/paths/{path}/{method}/parameters/{i}/description` | |
| Attribute `name` | `#/paths/{path}/{method}/parameters/{i}/name` | |
| Attribute `in` | `#/paths/{path}/{method}/parameters/{i}/in` | |
| Attribute `cref` | `#/paths/{path}/{method}/parameters/{i}/schema` | The type provided can be a primitive type or a class. The reader will resolve it using the given DLLs and create an appropriate schema object for it. |

#### `<param>` when `in` attribute is `body` 
Example: `<param name="sampleObject" in="body"><see cref="SampleObject1"/>Sample object</param>`

Alternate tag(s) allowed: `<requestType>`

|  Part of the tag   | JSON pointer to corresponding OpenAPI document (V3.0) entity  | Remarks |
|:-------------:| -----|-----|
| Text |`#/paths/{path}/{method}/requestBody/description`| |
| Attribute `type` |`#/paths/{path}/{method}/requestBody/content`| Media type e.g. `application/json`|
| Attribute `cref` of inner node `<see>` |`#/paths/{path}/{method}/requestBody/content/{type}/schema`| The type provided can be a primitive type or a class. The reader will resolve it using the given DLLs and create an appropriate schema object for it. |

#### `<response>`
Example: `<response code="200"><see cref="SampleObject1"/>The sample object updated</response>`

Alternate tag(s) allowed: `<responseType>`

|  Part of the tag   | JSON pointer to corresponding OpenAPI document (V3.0) entity  | Remarks |
|:-------------:| -----|-----|
| Attribute `code` |`#/paths/{path}/{method}/responses` | The HTTP Status code e.g. `200` |
| Attribute `type` |`#/paths/{path}/{method}/responses/{statusCode}/content`| Media type e.g. `application/json`|
| Attribute `cref` of inner node `<see>` |`#/paths/{path}/{method}/responses/{statusCode}/content/{type}/schema`| The type provided can be a primitive type or a class. The reader will resolve it using the given DLLs and create an appropriate schema object for it. |

