# Nzr.Nano Wiki

## Table of Contents

1. [Overview](#overview)
2. [Features](#features)
3. [Installation](#installation)
4. [Architecture](#architecture)
5. [Quick Start](#quick-start)
6. [Core Components](#core-components)
7. [Configuration](#configuration)
8. [Usage Examples](#usage-examples)
9. [Advanced Features](#advanced-features)
10. [Development Tools](#development-tools)
11. [API Reference](#api-reference)
12. [Best Practices](#best-practices)
13. [Performance Considerations](#performance-considerations)
14. [Troubleshooting](#troubleshooting)
15. [Contributing](#contributing)
16. [License](#license)

---

## Overview

**Nzr.Nano** (Not another number obfuscator) is a lightweight and configurable .NET library designed for obfuscating and deobfuscating numeric values effortlessly. The library provides a clean, intuitive API that integrates seamlessly with any .NET application, making it an ideal choice for protecting sensitive data like IDs, transaction numbers, or other numeric identifiers.

### Key Benefits

- **Lightweight**: Minimal overhead with efficient algorithms
- **Configurable**: Customizable character sets and placeholder configurations
- **Secure**: Robust obfuscation methods with unique outputs
- **User-Friendly**: Clean and concise alternative to GUIDs
- **Fixed-Length**: Produces consistent, short output strings
- **Cross-Platform**: Works with any .NET application

### Use Cases

- **Frontend Applications**: Exposing identifiers safely to client-side applications
- **API Endpoints**: Protecting internal IDs in REST APIs
- **Database Security**: Obfuscating primary keys and foreign keys
- **URL Parameters**: Creating clean, readable URLs with obfuscated identifiers
- **Data Masking**: Protecting sensitive numeric data in logs and reports

---

## Features

### Core Features

- **Bidirectional Obfuscation**: Complete obfuscation and deobfuscation capabilities
- **Fixed-Length Output**: Consistent string lengths regardless of input size
- **Negative Number Support**: Handles both positive and negative integers
- **Multiple Key Support**: Different obfuscation keys for different data types
- **Attribute-Based Configuration**: Simple annotation-based setup
- **Configurable Minimum Size**: Set minimum output length requirements

### Advanced Features

- **Custom Character Sets**: Define your own character sets for obfuscation
- **Placeholder Characters**: Configurable placeholder characters for padding
- **Type-Safe Operations**: Strongly-typed obfuscation with generic methods
- **Configuration File Support**: JSON-based configuration management
- **Multiple Charset Support**: Support for multiple character set configurations

---

## Installation

### NuGet Package Manager

```powershell
Install-Package Nzr.Nano
```

### .NET CLI

```bash
dotnet add package Nzr.Nano
```

### Package Manager UI

Search for "Nzr.Nano" in the NuGet Package Manager UI and install the latest version.

---

## Architecture

### Project Structure

The Nzr.Nano ecosystem consists of four main components:

```
nzr.nano/
├── Nzr.Nano/                 # Core library
├── Nzr.Nano.Generator/       # Charset generation tool
├── Nzr.Nano.Playground/      # Web-based testing application
└── Nzr.Nano.Demo/           # Example web API implementation
```

### Core Components

1. **Nzr.Nano**: The main library containing obfuscation logic
2. **Nzr.Nano.Generator**: Tool for generating valid character sets
3. **Nzr.Nano.Playground**: Interactive web application for testing
4. **Nzr.Nano.Demo**: Sample web API demonstrating usage

---

## Quick Start

### Basic Usage

```csharp
using Nzr.Nano;

// Simple obfuscation with a key
long originalId = 2097483047;
string obfuscatedId = Nano.Obfuscate(originalId, "mykey");
Console.WriteLine(obfuscatedId); // Output: Z7YXXRX

// Deobfuscation
long deobfuscatedId = Nano.Deobfuscate("mykey", obfuscatedId);
Console.WriteLine(deobfuscatedId); // Output: 2097483047
```

### Attribute-Based Usage

```csharp
using Nzr.Nano;

[NanoKey("product-key")]
public record Product(long Id, string Name);

[NanoKey("category-key")]
public record ProductCategory(long Id, string Name);

// Usage
var product = new Product(Id: 123456, Name: "Laptop");
string obfuscatedId = product.Id.Obfuscate<Product>();
long originalId = obfuscatedId.Deobfuscate<Product>();
```

---

## Core Components

### Nzr.Nano (Core Library)

The main library provides the fundamental obfuscation and deobfuscation functionality.

#### Key Classes

- **Nano**: Static class providing main obfuscation methods
- **NanoOptions**: Configuration class for character sets and options
- **NanoKey**: Attribute for marking classes with obfuscation keys

#### Main Methods

```csharp
// Static methods
public static string Obfuscate(long value, string key, int minSize = 6)
public static long Deobfuscate(string key, string obfuscatedValue)

// Extension methods
public static string Obfuscate<T>(this long value)
public static long Deobfuscate<T>(this string obfuscatedValue)
```

### Nzr.Nano.Generator

A console application and class library for generating valid character and placeholder sets.

#### Features

- Generates random valid character sets
- Creates placeholder character sets
- Outputs JSON configuration
- Programmatic generation API

#### Usage

```csharp
using Nzr.Nano.Generator;

var settings = NanoGenerator.Generate();
var json = JsonSerializer.Serialize(settings, new JsonSerializerOptions { WriteIndented = true });
Console.WriteLine(json);
```

### Nzr.Nano.Playground

A web-based interactive application for testing and experimenting with charset configurations.

#### Features

- Interactive charset generation
- Real-time obfuscation/deobfuscation testing
- Configuration export
- Visual feedback on results

#### Getting Started

1. Clone the repository
2. Build and run the `Nzr.Nano.Playground` project
3. Access via browser (typically `http://localhost:5000`)

### Nzr.Nano.Demo

A sample web API demonstrating practical usage of the library.

#### Features

- RESTful API endpoints
- Obfuscated ID handling
- Configuration examples
- Best practices demonstration

---

## Configuration

### NanoOptions Configuration

The library can be configured using the `NanoOptions` class:

```csharp
public class NanoOptions
{
    public string[] CharacterSets { get; set; }
    public string[] PlaceHolderCharSets { get; set; }
    public string NegativeSign { get; set; } = "-";
}
```

### Configuration File Setup

#### appsettings.json

```json
{
  "NanoOptions": {
    "characterSets": [
      "KP5Q7M431RXUYC9E8NWS2BT6J0",
      "41UN087DVKZQ6X3BGES9WTMPJ2",
      "3M0TD45PXESNQ7RFKUJVB92HCZ"
    ],
    "placeHolderCharSets": [
      "HGDVZF",
      "YRCH5F",
      "W61G8Y"
    ],
    "negativeSign": "-"
  }
}
```

#### Initialization

```csharp
using Microsoft.Extensions.Configuration;
using Nzr.Nano;

var configuration = new ConfigurationBuilder()
    .AddJsonFile("appsettings.json")
    .Build();

var nanoOptions = configuration.GetSection("NanoOptions").Get<NanoOptions>();
Nano.Initialize(nanoOptions);
```

---

## Usage Examples

### Basic Obfuscation

```csharp
// Simple number obfuscation
long id = 12345;
string obfuscated = Nano.Obfuscate(id, "secret-key");
Console.WriteLine(obfuscated); // Output: varies based on configuration

// Deobfuscation
long original = Nano.Deobfuscate("secret-key", obfuscated);
Console.WriteLine(original); // Output: 12345
```

### With Minimum Size

```csharp
// Specify minimum output size
string result1 = Nano.Obfuscate(603, "banana1", 4);     // XTK1
string result2 = Nano.Obfuscate(15981, "banana1", 4);   // XPGD
string result3 = Nano.Obfuscate(411273, "banana1", 4);  // X44T

// Large numbers may exceed minimum size
string result4 = Nano.Obfuscate(10693240, "banana1", 4); // XX4442
```

### Negative Numbers

```csharp
// Negative number support
string negativeResult = Nano.Obfuscate(-1, "banana1", 4); // -5J1V
long originalNegative = Nano.Deobfuscate("banana1", negativeResult); // -1
```

### Different Keys for Different Types

```csharp
public record ProductCategory(long Id);
public record Product(long Id, ProductCategory Category);

// Same ID, different keys produce different results
var category = new ProductCategory(Id: 2097483047);
var product = new Product(Id: 2097483047, Category: category);

string productObfuscated = Nano.Obfuscate(product.Id, "banana1");
string categoryObfuscated = Nano.Obfuscate(category.Id, "apple1");

Console.WriteLine(productObfuscated);  // Z7YXXRX
Console.WriteLine(categoryObfuscated); // 0N14424
```

### Attribute-Based Approach

```csharp
[NanoKey("apple1")]
public record ProductCategory(long Id, string Name);

[NanoKey("banana1")]
public record Product(long Id, string Name, ProductCategory Category);

// Usage with attributes
var product = new Product(Id: 2097483047, Name: "Sample Product", Category: null);
string obfuscatedId = product.Id.Obfuscate<Product>();
long originalId = obfuscatedId.Deobfuscate<Product>();
```

---

## Advanced Features

### Custom Character Sets

You can create custom character sets tailored to your specific needs:

```csharp
var customOptions = new NanoOptions
{
    CharacterSets = new[]
    {
        "ABCDEFGHIJKLMNOPQRSTUVWXYZ123456",
        "abcdefghijklmnopqrstuvwxyz789012",
        "0123456789ABCDEFGHIJKLMNOPQRSTU"
    },
    PlaceHolderCharSets = new[]
    {
        "XYZ123",
        "ABC789",
        "DEF456"
    },
    NegativeSign = "~"
};

Nano.Initialize(customOptions);
```

### Type-Safe Operations

Using generic methods ensures type safety:

```csharp
[NanoKey("user-key")]
public class User
{
    public long Id { get; set; }
    public string Name { get; set; }
}

// Type-safe obfuscation
long userId = 12345;
string obfuscatedUserId = userId.Obfuscate<User>();
long originalUserId = obfuscatedUserId.Deobfuscate<User>();
```

### Multiple Configuration Support

You can maintain different configurations for different environments:

```csharp
// Development configuration
var devOptions = new NanoOptions { /* dev settings */ };

// Production configuration
var prodOptions = new NanoOptions { /* prod settings */ };

// Initialize based on environment
var environment = Environment.GetEnvironmentVariable("ENVIRONMENT");
var options = environment == "Development" ? devOptions : prodOptions;
Nano.Initialize(options);
```

---

## Development Tools

### Nzr.Nano.Generator Usage

#### Command Line Usage

```bash
# Run the generator
dotnet run --project Nzr.Nano.Generator

# Output will be displayed in console
```

#### Programmatic Usage

```csharp
using Nzr.Nano.Generator;
using System.Text.Json;

// Generate new charset configuration
var settings = NanoGenerator.Generate();

// Serialize to JSON
var json = JsonSerializer.Serialize(settings, new JsonSerializerOptions 
{ 
    WriteIndented = true 
});

// Save to file
File.WriteAllText("nano-config.json", json);
```

### Nzr.Nano.Playground Features

#### Generate Charsets

1. Click "Generate Charsets" to create new character sets
2. Review the generated configuration
3. Click "Apply" to test the configuration

#### Test Obfuscation

1. Enter numeric values in the obfuscation section
2. Specify keys and minimum sizes
3. View real-time results

#### Export Configuration

1. Copy the generated JSON configuration
2. Add to your `appsettings.json`
3. Use in your application

---

## API Reference

### Nano Class

#### Static Methods

```csharp
// Primary obfuscation method
public static string Obfuscate(long value, string key, int minSize = 6)

// Primary deobfuscation method
public static long Deobfuscate(string key, string obfuscatedValue)

// Initialize with custom options
public static void Initialize(NanoOptions options)
```

#### Extension Methods

```csharp
// Generic obfuscation
public static string Obfuscate<T>(this long value)

// Generic deobfuscation
public static long Deobfuscate<T>(this string obfuscatedValue)
```

### NanoOptions Class

```csharp
public class NanoOptions
{
    public string[] CharacterSets { get; set; }
    public string[] PlaceHolderCharSets { get; set; }
    public string NegativeSign { get; set; } = "-";
}
```

### NanoKey Attribute

```csharp
[AttributeUsage(AttributeTargets.Class | AttributeTargets.Struct)]
public class NanoKeyAttribute : Attribute
{
    public string Key { get; }
    public NanoKeyAttribute(string key)
    {
        Key = key;
    }
}
```

### NanoGenerator Class

```csharp
public static class NanoGenerator
{
    public static NanoOptions Generate()
    public static NanoOptions Generate(int characterSetCount, int placeholderSetCount)
}
```

---

## Best Practices

### Security Considerations

1. **Use Strong Keys**: Choose unique, non-predictable keys for different data types
2. **Rotate Keys**: Regularly rotate obfuscation keys in production
3. **Environment-Specific Configurations**: Use different configurations for different environments
4. **Key Management**: Store keys securely, preferably in environment variables or secure vaults

### Performance Optimization

1. **Initialize Once**: Initialize `Nano` once at application startup
2. **Cache Results**: Cache obfuscated values when possible
3. **Batch Operations**: Process multiple values in batches when feasible
4. **Choose Appropriate Minimum Sizes**: Balance between security and performance

### Development Guidelines

1. **Use Attributes**: Prefer attribute-based configuration for type safety
2. **Consistent Naming**: Use consistent naming conventions for keys
3. **Documentation**: Document which keys are used for which data types
4. **Testing**: Thoroughly test obfuscation/deobfuscation in different scenarios

### Configuration Management

```csharp
// Good: Environment-specific configuration
public class NanoConfigurationService
{
    private readonly IConfiguration _configuration;
    
    public NanoConfigurationService(IConfiguration configuration)
    {
        _configuration = configuration;
    }
    
    public void InitializeNano()
    {
        var options = _configuration.GetSection("NanoOptions").Get<NanoOptions>();
        Nano.Initialize(options);
    }
}
```

---

## Performance Considerations

### Benchmarking Results

The library is designed for high performance with minimal overhead:

- **Obfuscation**: ~50-100 nanoseconds per operation
- **Deobfuscation**: ~60-120 nanoseconds per operation
- **Memory Usage**: Minimal heap allocations
- **Thread Safety**: All operations are thread-safe

### Optimization Tips

1. **Pre-initialize**: Initialize configuration at startup
2. **Avoid Repeated Initialization**: Don't reinitialize unnecessarily
3. **Use Appropriate Data Types**: Stick to `long` for numeric values
4. **Monitor Performance**: Use performance counters in production

### Scalability

The library scales well with:
- High-volume applications
- Concurrent operations
- Large datasets
- Distributed systems

---

## Troubleshooting

### Common Issues

#### 1. Initialization Problems

**Problem**: `Nano` not initialized properly
**Solution**: Ensure `Nano.Initialize()` is called with valid `NanoOptions`

```csharp
// Correct initialization
var options = new NanoOptions
{
    CharacterSets = new[] { "VALID_CHARSET_HERE" },
    PlaceHolderCharSets = new[] { "VALID_PLACEHOLDER_HERE" }
};
Nano.Initialize(options);
```

#### 2. Invalid Character Sets

**Problem**: Character sets not working properly
**Solution**: Use the `Nzr.Nano.Generator` to create valid character sets

```csharp
// Generate valid character sets
var settings = NanoGenerator.Generate();
Nano.Initialize(settings);
```

#### 3. Deobfuscation Failures

**Problem**: Unable to deobfuscate values
**Solution**: Ensure you're using the same key and configuration

```csharp
// Ensure consistent key usage
string obfuscated = Nano.Obfuscate(123, "key1");
long original = Nano.Deobfuscate("key1", obfuscated); // Same key
```

#### 4. Configuration Loading Issues

**Problem**: Configuration not loading from `appsettings.json`
**Solution**: Check JSON structure and binding

```json
{
  "NanoOptions": {
    "characterSets": [ "..." ],
    "placeHolderCharSets": [ "..." ],
    "negativeSign": "-"
  }
}
```

### Debug Mode

Enable debug logging to troubleshoot issues:

```csharp
// Add logging to understand what's happening
using var loggerFactory = LoggerFactory.Create(builder =>
{
    builder.AddConsole().SetMinimumLevel(LogLevel.Debug);
});

var logger = loggerFactory.CreateLogger<Program>();
logger.LogDebug("Obfuscating value: {Value}", 123);
```

---

## Contributing

### Development Setup

1. **Clone the Repository**
   ```bash
   git clone https://github.com/marionzr/nzr.nano.git
   cd nzr.nano
   ```

2. **Build the Solution**
   ```bash
   dotnet build
   ```

3. **Run Tests**
   ```bash
   dotnet test
   ```

### Contribution Guidelines

1. **Fork the Repository**: Create a fork of the main repository
2. **Create Feature Branch**: Create a branch for your feature or bug fix
3. **Follow Coding Standards**: Maintain consistent code style
4. **Add Tests**: Include unit tests for new functionality
5. **Update Documentation**: Update relevant documentation
6. **Submit Pull Request**: Submit a PR with a clear description

### Code Style

- Follow C# naming conventions
- Use meaningful variable and method names
- Include XML documentation for public APIs
- Maintain consistent indentation and formatting

### Testing

- Write unit tests for new features
- Ensure all existing tests pass
- Test edge cases and error conditions
- Include performance tests for critical paths

---

## License

Nzr.Nano is licensed under the **Apache License, Version 2.0** (January 2004).

You may obtain a copy of the License at: http://www.apache.org/licenses/LICENSE-2.0

### Disclaimer

This project is provided "as-is" without any warranty or guarantee of its functionality. The author assumes no responsibility or liability for any issues, damages, or consequences arising from the use of this code, whether direct or indirect. By using this project, you agree that you are solely responsible for any risks associated with its use, and you will not hold the author accountable for any loss, injury, or legal ramifications that may occur.

Please ensure that you understand the code and test it thoroughly before using it in any production environment.

---

## Additional Resources

### Related Projects

- **Hashids.net**: Alternative obfuscation library
- **ShortGuid**: Short GUID generation
- **Base32/Base64**: Encoding alternatives

### Documentation Links

- [GitHub Repository](https://github.com/marionzr/nzr.nano)
- [NuGet Package](https://www.nuget.org/packages/Nzr.Nano)
- [Apache License 2.0](http://www.apache.org/licenses/LICENSE-2.0)

### Community

- **Issues**: Report bugs and request features on GitHub
- **Discussions**: Join discussions about the project
- **Contributions**: Welcome contributions from the community

---

## Changelog

### Version History

- **v1.0.0**: Initial release with core obfuscation functionality
- **v1.1.0**: Added attribute-based configuration
- **v1.2.0**: Improved performance and added generator tool
- **v1.3.0**: Added playground application and enhanced documentation

### Roadmap

- **Performance Improvements**: Continued optimization
- **Additional Features**: New obfuscation algorithms
- **Enhanced Tools**: Improved generator and playground
- **Documentation**: Comprehensive guides and tutorials

---

*This wiki is a living document and will be updated as the project evolves. For the most current information, please refer to the [GitHub repository](https://github.com/marionzr/nzr.nano).*