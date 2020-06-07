## CompileFromFileAsync()

`CompileFromFileAsync()` uses `CompileFromStreamAsync()` internally and manages the lifecycle of the `StreamReader`, disposing it when reading the file has completed.

```cs
public void CompileFromFileSample()
{
    RazorEngine razorEngine = new RazorEngine();
    var compiledTemplate = razorEngine.CompileFromFileAsync(@"C:\MyTemplate.cshtml");
    
    ...   
}
```

## CompileFromStreamAsync()

`CompileFromStreamAsync()` allows (_you_) the developer to manage the lifecycle of the `StreamReader`, making it possible to load templates from additional sources (i.e. Resources).

The only caveat to using `CompileFromStreamAsync()` is that the position of the underlying Stream will be set to 0 (zero) and the buffer cleared.

```cs
public void CompileFromStreamSample()
{
    using (streamReader = new StreamReader(@"C:\MyTemplate.cshtml"))
    {
        RazorEngine razorEngine = new RazorEngine();
        var compiledTemplate = razorEngine.CompileFromStreamAsync(streamReader);
        
        ...
    }
}
```

---

## Code flow

```cs
razorEngine.CompileFromFileAsync(string fileName, ...)
    razorEngine.CompileFromStreamAsync(StreamReader streamReader, ...) 
        razorEngine.CompileAsync(string contennt, ...)
```