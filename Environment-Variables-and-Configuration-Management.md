## Program.cs file, explain the configuration processes and environment variables.
```csharp
<pre>
<code>
// ...

// App Configuration
string? connectionString = builder.Configuration.GetConnectionString("DefaultConnection");
if (string.IsNullOrEmpty(connectionString))
{
    throw new InvalidOperationException("Connection string is missing.");
}

// ...

// Add the DbContext to the DI container.
builder.Services.AddDbContext<AppDbContext>(options =>
{
    options.UseSqlServer(connectionString, sqlServerOptionsAction: sqlOptions =>
    {
        sqlOptions.CommandTimeout(30); // Set the timeout for database commands
    })
    .LogTo(Console.WriteLine); // Add this line after the .UseSqlServer call
});

// ...

// Configure the HTTP request pipeline.
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI(c => c.SwaggerEndpoint("/swagger/v1/swagger.json", "Your API Name v1"));
    app.UseDeveloperExceptionPage();  // Add this line.
}
else
{
    app.UseExceptionHandler("/Home/Error");
    app.UseHsts();
}

// 
</code>
</pre>
