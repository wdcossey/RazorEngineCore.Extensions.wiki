RazorEngineCore.Extensions supports a limited number of `@Html` tags using a custom `RazorEngineCoreHtmlWriter` class.

Additional tags may be added in future or requested via [Issues](https://github.com/wdcossey/RazorEngineCore.Extensions/issues).

Current supported tags:
* `@Html.Raw(object)`
* `@Html.Raw(string)`
* `@Html.Encode(object)`
* `@Html.Encode(string)`
* `@Html.AttributeEncode(object)`
* `@Html.AttributeEncode(string)`

## @Html.Raw()

Input: 

```
@Html.Raw("<div>string</div>")   
```
Output:
```
<div>string</div> 
```

## @Html.Encode()

Input: 
```
@Html.Encode("<div>string</div>")   
```
Output:
```
&amp;lt;div&amp;gt;string&amp;lt;/div&amp;gt;
```

## @Html.AttributeEncode()

Input: 
```
@Html.AttributeEncode("<div>string</div>")   
```
Output:
```
&amp;lt;div&gt;string&amp;lt;/div&gt;
```