# logctl

A modern, plugin-based log aggregator CLI and backend system for collecting,
processing, and querying logs from multiple sources.

## Overview

`logctl` is a distributed log aggregation tool designed to:

- Collect logs from multiple sources (stdin, files, CloudWatch, Kafka, etc.)
- Process and filter logs through a flexible plugin architecture
- Store logs in a backend for querying and analysis
- Enable correlation of events across distributed systems

This project serves as both a practical tool and a learning platform for
exploring:

- C# and .NET ecosystem
- Plugin architectures using `McMaster.NETCore.Plugins`
- Backend APIs with ASP.NET Core
- Data-intensive application concepts from "Designing Data-Intensive
  Applications"

## Architecture

```bash
logctl/
├── src/
│   ├── LogCtl.CLI/              # Main CLI application
│   ├── LogCtl.Contracts/         # Plugin interfaces and shared types
│   ├── LogCtl.Core/              # Core business logic
│   ├── LogCtl.Backend/           # ASP.NET Core API backend
│   └── LogCtl.Plugins/           # Plugin implementations
│       ├── StdinPlugin/          # Read from stdin
│       ├── CloudWatchPlugin/     # AWS CloudWatch Logs
│       ├── FilePlugin/           # Local file tailing
│       └── KafkaPlugin/          # Kafka topic consumption
├── tests/
│   ├── LogCtl.CLI.Tests/
│   ├── LogCtl.Core.Tests/
│   └── LogCtl.Plugins.Tests/
├── docs/
├── .github/
│   └── workflows/
└── logctl.sln
```

## Technology Stack

- **.NET 10** - Latest .NET version for cutting-edge features
- **C# 14** - Latest language features
- **McMaster.NETCore.Plugins** - Plugin loading and isolation
- **System.CommandLine** - Modern CLI parsing
- **ASP.NET Core Minimal APIs** - Lightweight backend
- **SQLite** (initial) - Simple, embedded storage
- **gRPC** (future) - Process-isolated plugins

## Development Phases

### Phase 1: Foundation (Week 1) - "Make it work"

**Goal:** Build a working CLI with plugin support that reads from stdin and
writes to a file.

#### 1.1 Project Setup

- [ ] Create solution and project structure
- [ ] Configure .NET 10 / C# 14
- [ ] Add McMaster.NETCore.Plugins NuGet package
- [ ] Add System.CommandLine for CLI parsing
- [ ] Set up basic .gitignore and .editorconfig

#### 1.2 Plugin Contract Design

Define the core plugin interface in `LogCtl.Contracts`:

```csharp
public interface ILogSource
{
    string Name { get; }
    string Description { get; }
    Task<IAsyncEnumerable<LogEntry>> ReadLogsAsync(LogSourceConfig config, CancellationToken ct);
}

public class LogEntry
{
    public DateTimeOffset Timestamp { get; set; }
    public string Message { get; set; }
    public LogLevel Level { get; set; }
    public Dictionary<string, string> Metadata { get; set; }
}

public class LogSourceConfig
{
    public Dictionary<string, string> Parameters { get; set; }
    public List<FilterRule> Filters { get; set; }
}
```

#### 1.3 Stdin Plugin (MVP)

Build the first plugin that reads from stdin:

**Usage:**

```bash
# Pipe logs into logctl
tail -f app.log | logctl ingest --output ./logs/captured.log

# With filtering
kubectl logs pod-name | logctl ingest --filter "ERROR|WARN" --format json

# Stream to stdout AND file (tee behavior)
docker logs container | logctl ingest --output ./logs/app.log --tee
```

**Features:**

- Line-by-line stdin reading
- Basic timestamp detection/parsing
- Log level extraction (INFO, WARN, ERROR, etc.)
- Write to local file
- Grep-like filtering with regex
- Structured log parsing (JSON detection)

#### 1.4 Plugin Loading

Implement plugin discovery and loading:

```bash
# Plugins directory structure
~/.logctl/plugins/
├── StdinPlugin/
│   ├── StdinPlugin.dll
│   └── StdinPlugin.deps.json
├── CloudWatchPlugin/
│   └── ...
```

**CLI commands:**

```bash
logctl plugin list                    # List available plugins
logctl plugin info stdin              # Show plugin details
```

### Phase 2: Backend Foundation (Week 2) - "Make it useful"

**Goal:** Build an ASP.NET Core backend to receive, store, and query logs.

#### 2.1 Backend API

Build a minimal API backend:

**Endpoints:**

```bash
POST   /api/v1/logs           - Ingest log entries
GET    /api/v1/logs           - Query logs (paginated, filtered)
GET    /api/v1/logs/{id}      - Get specific log entry
GET    /api/v1/logs/search    - Full-text search
DELETE /api/v1/logs           - Delete logs (with filters)
GET    /api/v1/health         - Health check
```

**Storage:**

- SQLite for initial implementation
- Schema designed for future migration to Postgres
- Time-based partitioning strategy

**Query capabilities:**

```bash
# Query examples
GET /api/v1/logs?since=1h&level=error
GET /api/v1/logs?service=api-gateway&trace_id=abc123
GET /api/v1/logs/search?q=exception
```

#### 2.2 CLI Backend Integration

Extend CLI to push logs to backend:

**Configuration file (`~/.logctl/config.yaml`):**

```yaml
# Log sources configuration
sources:
  - name: local-stdin
    type: stdin
    filters:
      - pattern: "ERROR|WARN"
        type: regex
    
# Output destinations
outputs:
  - type: file
    path: ./logs/output.log
    format: json
    
  - type: backend
    url: http://localhost:5000
    batch_size: 100
    flush_interval: 5s
    
# Global settings
settings:
  log_level: info
  plugin_directory: ~/.logctl/plugins
```

**CLI commands:**

```bash
logctl config init                           # Generate default config
logctl config validate                       # Validate config file
logctl ingest --source stdin --output backend
```

#### 2.3 Query Interface

Add querying capabilities to CLI:

```bash
# Query commands
logctl query --since 1h --level error
logctl query --service api-gateway --trace-id abc123
logctl query --search "NullPointerException"

# Tail mode (follow)
logctl tail --source backend --follow
logctl tail --source cloudwatch --follow --filter "ERROR"

# Export
logctl export --since 24h --format json --output /tmp/logs.json
```

### Phase 3: Real Data Sources (Week 3-4) - "Make it powerful"

**Goal:** Add production-ready data source plugins.

#### 3.1 CloudWatch Plugin

First cloud-native data source:

**Features:**

- AWS authentication (IAM roles, profiles, SSO)
- Log group/stream discovery
- Time-based filtering
- Pagination handling
- Rate limit awareness

**Usage:**

```bash
# Configure AWS credentials
logctl plugin config cloudwatch --profile production

# Tail CloudWatch logs
logctl tail --source cloudwatch \
  --log-group /aws/lambda/my-function \
  --follow

# Query historical logs
logctl query --source cloudwatch \
  --log-group /aws/ecs/my-service \
  --since 6h \
  --filter "ERROR"
```

**Configuration:**

```yaml
sources:
  - name: prod-lambda-logs
    type: cloudwatch
    config:
      aws_profile: production
      region: us-east-1
      log_groups:
        - /aws/lambda/api-*
        - /aws/lambda/worker-*
      filters:
        - pattern: "ERROR|FATAL"
```

#### 3.2 Local File Plugin

File system log tailing:

**Features:**

- Watch mode (`tail -f` behavior)
- Glob pattern support (`/var/log/*.log`)
- Log rotation detection
- Multiple file watching
- Inotify/FSWatch integration

**Usage:**

```bash
# Tail single file
logctl tail --source file --path /var/log/app.log --follow

# Glob patterns
logctl tail --source file --path "/var/log/nginx/*.log" --follow

# Multiple files
logctl tail --source file \
  --path /var/log/app.log \
  --path /var/log/worker.log \
  --follow
```

#### 3.3 Advanced Querying

Enhanced query capabilities:

**Features:**

- Correlation by trace ID
- Time-based aggregations
- Log level statistics
- Multi-source queries

**Usage:**

```bash
# Correlate across sources
logctl correlate --trace-id abc123 \
  --sources cloudwatch,file,backend

# Aggregations
logctl stats --since 24h --group-by level
logctl stats --since 1h --group-by service

# Compare time windows
logctl compare --baseline "2024-01-01 to 2024-01-07" \
               --current "2024-01-08 to 2024-01-14" \
               --metric error_rate
```

### Phase 4: DDIA Concepts (Ongoing)

**Goal:** Apply concepts from "Designing Data-Intensive Applications" to build a production-grade system.

#### 4.1 Storage Layer Evolution

**Partitioning:**

- Time-based partitioning (daily/hourly)
- Service-based partitioning
- Hot/cold storage tiers

**Indexing:**

- B-tree indices on timestamp
- Inverted indices for full-text search
- Covering indices for common queries

**Compaction:**

- Archive old logs to S3
- Compression (gzip, zstd)
- Retention policies

**Schema evolution:**

```sql
-- Example partitioned table structure
CREATE TABLE logs_2024_01_15 (
  id TEXT PRIMARY KEY,
  timestamp DATETIME NOT NULL,
  level TEXT NOT NULL,
  message TEXT NOT NULL,
  metadata JSON,
  service TEXT,
  trace_id TEXT
);

CREATE INDEX idx_logs_timestamp ON logs_2024_01_15(timestamp);
CREATE INDEX idx_logs_level ON logs_2024_01_15(level);
CREATE INDEX idx_logs_trace ON logs_2024_01_15(trace_id) WHERE trace_id IS NOT NULL;
```

#### 4.2 Replication & Consistency

**Future enhancements:**

- Multi-node backend deployment
- Leader-based replication
- Read replicas for query scaling
- Eventual consistency trade-offs

#### 4.3 Stream Processing

**Kafka Plugin:**

- Consume from Kafka topics
- Consumer group management
- Offset tracking
- Backpressure handling

**Real-time processing:**

- Alerting on pattern matches
- Metrics extraction
- Anomaly detection

### Phase 5: Advanced Features (Future)

#### 5.1 Process-Isolated Plugins (gRPC)

Migrate from in-process to gRPC-based plugins:

**Benefits:**

- Plugin crashes don't kill host
- Language-agnostic plugins (Go, Python, etc.)
- Better security isolation

**Architecture:**

```bash
logctl (host) <--gRPC--> plugin process 1 (Go)
              <--gRPC--> plugin process 2 (C#)
              <--gRPC--> plugin process 3 (Python)
```

#### 5.2 Distributed Backend

- Multi-region deployment
- Distributed consensus (Raft)
- Query federation
- Global log aggregation

#### 5.3 UI Dashboard

- Web-based log viewer
- Real-time streaming
- Query builder
- Visualizations

## Configuration Reference

### Global Configuration

**Location:** `~/.logctl/config.yaml`

```yaml
# Version of config format
version: 1

# Global settings
settings:
  log_level: info              # CLI logging verbosity
  plugin_directory: ~/.logctl/plugins
  config_directory: ~/.logctl/configs
  cache_directory: ~/.logctl/cache
  
# Backend connection
backend:
  url: http://localhost:5000
  api_key: ${LOGCTL_API_KEY}   # Environment variable expansion
  timeout: 30s
  retry:
    max_attempts: 3
    backoff: exponential
  
# Default source configurations
sources:
  - name: default-stdin
    type: stdin
    enabled: true
    
  - name: prod-cloudwatch
    type: cloudwatch
    enabled: false
    config:
      aws_profile: production
      region: us-east-1
      log_groups:
        - /aws/lambda/*
        
  - name: local-logs
    type: file
    enabled: true
    config:
      paths:
        - /var/log/app/*.log
      follow: true
      
# Default outputs
outputs:
  - type: backend
    enabled: true
    config:
      batch_size: 100
      flush_interval: 5s
      
  - type: file
    enabled: false
    config:
      path: ./logs/output.log
      format: json
      rotate:
        max_size: 100MB
        max_age: 7d
        
# Filters applied to all sources
filters:
  - name: drop-debug
    type: level
    exclude: [debug, trace]
    
  - name: sensitive-data
    type: regex
    pattern: "password|secret|token"
    action: redact
    replacement: "[REDACTED]"
```

### Plugin Configuration

Each plugin can have its own config file in `~/.logctl/configs/plugins/`:

**Example: `~/.logctl/configs/plugins/cloudwatch.yaml`**

```yaml
plugin: cloudwatch
version: 1

# Default AWS configuration
defaults:
  region: us-east-1
  profile: default
  
# Named profiles for different environments
profiles:
  production:
    region: us-east-1
    profile: prod
    log_groups:
      - /aws/lambda/prod-*
      - /aws/ecs/prod-*
      
  staging:
    region: us-west-2
    profile: staging
    log_groups:
      - /aws/lambda/staging-*
      
# Rate limiting
rate_limit:
  requests_per_second: 10
  burst: 20
```

## CLI Reference

### Commands

```bash
# Ingestion
logctl ingest [options]                  # Ingest logs from source
  --source <plugin>                      # Source plugin (default: stdin)
  --output <destination>                 # Output destination
  --filter <pattern>                     # Filter pattern
  --format <json|text>                   # Output format
  --tee                                  # Write to stdout and output

# Querying
logctl query [options]                   # Query logs
  --source <source>                      # Source to query (default: backend)
  --since <duration>                     # Time window (1h, 30m, 7d)
  --until <time>                         # End time
  --level <level>                        # Filter by log level
  --service <name>                       # Filter by service
  --trace-id <id>                        # Filter by trace ID
  --search <query>                       # Full-text search
  --format <table|json|text>             # Output format
  --limit <n>                            # Max results
  
# Tailing
logctl tail [options]                    # Tail logs in real-time
  --source <source>                      # Source to tail
  --follow                               # Follow mode (don't exit)
  --filter <pattern>                     # Filter pattern
  
# Correlation
logctl correlate [options]               # Correlate logs across sources
  --trace-id <id>                        # Trace ID to correlate
  --sources <source1,source2>            # Sources to search
  --since <duration>                     # Time window
  
# Statistics
logctl stats [options]                   # Log statistics
  --since <duration>                     # Time window
  --group-by <field>                     # Group by field
  --chart                                # ASCII chart output
  
# Export
logctl export [options]                  # Export logs
  --since <duration>                     # Time window
  --format <json|csv|text>               # Export format
  --output <path>                        # Output file
  --compress                             # Compress output
  
# Configuration
logctl config init                       # Initialize config file
logctl config validate                   # Validate config
logctl config show                       # Show current config
logctl config edit                       # Edit config in $EDITOR

# Plugins
logctl plugin list                       # List installed plugins
logctl plugin info <name>                # Show plugin details
logctl plugin install <path>             # Install plugin
logctl plugin uninstall <name>           # Uninstall plugin
logctl plugin config <name> [options]    # Configure plugin

# Backend
logctl backend start                     # Start backend server
logctl backend stop                      # Stop backend server
logctl backend status                    # Check backend status
logctl backend migrate                   # Run database migrations
```

### Environment Variables

```bash
LOGCTL_CONFIG          # Config file path (default: ~/.logctl/config.yaml)
LOGCTL_PLUGIN_DIR      # Plugin directory (default: ~/.logctl/plugins)
LOGCTL_BACKEND_URL     # Backend URL
LOGCTL_API_KEY         # API key for backend
LOGCTL_LOG_LEVEL       # CLI log level (debug|info|warn|error)
```

## Development Guide

### Prerequisites

- .NET 10 SDK
- VS Code with C# DevKit extension
- Docker (for backend testing)
- AWS CLI (for CloudWatch plugin development)

### Getting Started

```bash
# Clone repository
git clone https://github.com/yourusername/logctl.git
cd logctl

# Restore dependencies
dotnet restore

# Build solution
dotnet build

# Run tests
dotnet test

# Run CLI locally
dotnet run --project src/LogCtl.CLI -- --help

# Run backend locally
dotnet run --project src/LogCtl.Backend
```

### Project Structure

```bash
src/LogCtl.CLI/
  ├── Program.cs              # Entry point
  ├── Commands/               # CLI command implementations
  │   ├── IngestCommand.cs
  │   ├── QueryCommand.cs
  │   └── TailCommand.cs
  ├── PluginLoader.cs         # Plugin loading logic
  └── Configuration/          # Config management

src/LogCtl.Contracts/
  ├── ILogSource.cs           # Main plugin interface
  ├── LogEntry.cs             # Log entry model
  ├── LogSourceConfig.cs      # Plugin configuration
  └── Filters/                # Filter interfaces

src/LogCtl.Core/
  ├── Processing/             # Log processing pipeline
  ├── Storage/                # Storage abstractions
  ├── Filtering/              # Filter implementations
  └── Correlation/            # Correlation logic

src/LogCtl.Backend/
  ├── Program.cs              # Minimal API setup
  ├── Endpoints/              # API endpoint definitions
  ├── Services/               # Business logic services
  ├── Data/                   # Data access layer
  └── Migrations/             # Database migrations

src/LogCtl.Plugins/
  ├── StdinPlugin/            # Stdin plugin
  ├── FilePlugin/             # File plugin
  ├── CloudWatchPlugin/       # CloudWatch plugin
  └── KafkaPlugin/            # Kafka plugin
```

### Creating a New Plugin

1. Create new class library project:

```bash
dotnet new classlib -n LogCtl.Plugins.MyPlugin -o src/LogCtl.Plugins/MyPlugin
dotnet sln add src/LogCtl.Plugins/MyPlugin
```

1. Add reference to contracts:

```bash
dotnet add src/LogCtl.Plugins/MyPlugin reference src/LogCtl.Contracts
```

1. Update `.csproj` with plugin settings:

```xml
<PropertyGroup>
  <EnableDynamicLoading>true</EnableDynamicLoading>
</PropertyGroup>

<ItemGroup>
  <ProjectReference Include="..\..\LogCtl.Contracts\LogCtl.Contracts.csproj">
    <Private>false</Private>
    <ExcludeAssets>runtime</ExcludeAssets>
  </ProjectReference>
</ItemGroup>
```

1. Implement `ILogSource` interface:

```csharp
using LogCtl.Contracts;

namespace LogCtl.Plugins.MyPlugin;

public class MyLogSource : ILogSource
{
    public string Name => "myplugin";
    public string Description => "My custom log source";
    
    public async Task<IAsyncEnumerable<LogEntry>> ReadLogsAsync(
        LogSourceConfig config, 
        CancellationToken ct)
    {
        // Implementation
    }
}
```

1. Build and test:

```bash
dotnet build src/LogCtl.Plugins/MyPlugin
dotnet test tests/LogCtl.Plugins.Tests
```

### Testing Strategy

**Unit Tests:**

- Plugin implementations
- Core processing logic
- Filter logic
- Configuration parsing

**Integration Tests:**

- Plugin loading
- End-to-end CLI commands
- Backend API endpoints
- Database operations

**Example:**

```csharp
[Fact]
public async Task StdinPlugin_ReadsLines_CreatesLogEntries()
{
    // Arrange
    var plugin = new StdinLogSource();
    var config = new LogSourceConfig();
    
    // Act
    var entries = await plugin.ReadLogsAsync(config, CancellationToken.None);
    
    // Assert
    // ...
}
```

## CI/CD Pipeline

### GitHub Actions Workflow

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '10.0.x'
          
      - name: Restore dependencies
        run: dotnet restore
        
      - name: Build
        run: dotnet build --no-restore --configuration Release
        
      - name: Test
        run: dotnet test --no-build --configuration Release --verbosity normal
        
      - name: Publish CLI
        run: dotnet publish src/LogCtl.CLI -c Release -o ./publish/cli
        
      - name: Publish Backend
        run: dotnet publish src/LogCtl.Backend -c Release -o ./publish/backend
        
      - name: Upload artifacts
        uses: actions/upload-artifact@v4
        with:
          name: binaries
          path: ./publish
```

### Docker Support

**CLI Dockerfile:**

```dockerfile
# Dockerfile.cli
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src

COPY ["src/LogCtl.CLI/LogCtl.CLI.csproj", "LogCtl.CLI/"]
COPY ["src/LogCtl.Contracts/LogCtl.Contracts.csproj", "LogCtl.Contracts/"]
COPY ["src/LogCtl.Core/LogCtl.Core.csproj", "LogCtl.Core/"]
RUN dotnet restore "LogCtl.CLI/LogCtl.CLI.csproj"

COPY src/ .
RUN dotnet publish "LogCtl.CLI/LogCtl.CLI.csproj" -c Release -o /app/publish

FROM mcr.microsoft.com/dotnet/runtime:10.0
WORKDIR /app
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "LogCtl.CLI.dll"]
```

**Backend Dockerfile:**

```dockerfile
# Dockerfile.backend
FROM mcr.microsoft.com/dotnet/aspnet:10.0
WORKDIR /app
COPY --from=build /app/publish .
EXPOSE 5000
ENTRYPOINT ["dotnet", "LogCtl.Backend.dll"]
```

**Docker Compose:**

```yaml
# docker-compose.yml
version: '3.8'

services:
  backend:
    build:
      context: .
      dockerfile: Dockerfile.backend
    ports:
      - "5000:5000"
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
      - ConnectionStrings__LogDatabase=Data Source=/data/logs.db
    volumes:
      - logctl-data:/data
      
volumes:
  logctl-data:
```

## Learning Resources

### C# & .NET

- [Microsoft Learn - C# Documentation](https://learn.microsoft.com/en-us/dotnet/csharp/)
- [.NET 10 What's New](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-10/overview)
- [Async/Await Best Practices](https://learn.microsoft.com/en-us/archive/msdn-magazine/2013/march/async-await-best-practices-in-asynchronous-programming)

### ASP.NET Core

- [Minimal APIs Overview](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/minimal-apis/overview)
- [Building APIs](https://learn.microsoft.com/en-us/aspnet/core/tutorials/min-web-api)

### Plugin Architecture

- [McMaster.NETCore.Plugins Docs](https://github.com/natemcmaster/DotNetCorePlugins)
- [Creating Plugin Architecture](https://learn.microsoft.com/en-us/dotnet/core/tutorials/creating-app-with-plugin-support)

### Data-Intensive Applications

- "Designing Data-Intensive Applications" by Martin Kleppmann
- [SQLite Performance Tuning](https://www.sqlite.org/optoverview.html)

## Contributing

This is a personal learning project, but feedback and suggestions are welcome!

## License

MIT License - see LICENSE file for details.

## Acknowledgments

- Inspired by tools like Fluentd, Logstash, and Vector
- Built with McMaster.NETCore.Plugins
- Learning from "Designing Data-Intensive Applications" by Martin Kleppmann
