## RunAsync()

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
    string result = template.Run(instance =>
    {
        instance.Model = model; 
    });
```

