## RunAsync()

### Current extension methods
```cs
Run(object model = null)
RunAsync(object model = null)
Run<TModel>(TModel model = null)
RunAsync<TModel>(TModel model = null)
```

### Setup

```cs
public async Task RunAsyncSample()
{
    RazorEngine razorEngine = new RazorEngine();
    
    var template = await razorEngine.CompileAsync<RazorEngineCorePageModel>("@Model.Name");

    var model = new
    {
        Name = "Alexander"
    };
    
    ...
    
}
```

### Extension use

```cs
    string result = await template.RunAsync(model: model);  
```

### Default use

```cs
    // w/o RazorEngineCore.Extensions
    string result = await template.RunAsync(instance =>
    {
        instance.Model = model; 
    });
```

