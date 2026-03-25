# .NET Management on Linux — Ubuntu Cheat Sheet

> **Recommended installation method**: Microsoft's **apt feed** — gives you official Microsoft builds, proper system integration, and avoids the file system access quirks that come with the Snap `--classic` confinement.

---

## Table of Contents

- [Installation](#installation)
- [SDK & Runtime Info](#sdk--runtime-info)
- [global.json — SDK Version Pinning](#globaljson--sdk-version-pinning)
- [Project Commands](#project-commands)
- [Publishing](#publishing)
- [NuGet Packages](#nuget-packages)
- [.NET Global Tools](#net-global-tools)
- [Troubleshooting](#troubleshooting)

---

## Installation

### Option 1: Microsoft apt Feed (Recommended)

```bash
# Add Microsoft package signing key and feed
wget https://packages.microsoft.com/config/ubuntu/$(lsb_release -rs)/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
rm packages-microsoft-prod.deb

sudo apt update

# Install the SDK (includes runtime)
sudo apt install dotnet-sdk-9.0
sudo apt install dotnet-sdk-8.0    # LTS — install alongside if needed

# Or install only the runtime (for hosting, not development)
sudo apt install aspnetcore-runtime-9.0
sudo apt install dotnet-runtime-9.0    # Without ASP.NET Core
```

> If both the Microsoft feed and the Ubuntu universe feed have .NET packages, the Microsoft feed takes priority. To be explicit, you can pin it:
> ```bash
> echo -e "Package: dotnet* aspnetcore* netstandard*\nPin: origin packages.microsoft.com\nPin-Priority: 1001" | sudo tee /etc/apt/preferences.d/dotnet
> ```

### Option 2: dotnet-install Script (Side-by-Side Versions, No sudo)

Useful for installing multiple SDK versions in your home directory without touching system packages.

```bash
curl -sSL https://dot.net/v1/dotnet-install.sh | bash /dev/stdin --channel 9.0
curl -sSL https://dot.net/v1/dotnet-install.sh | bash /dev/stdin --channel 8.0 --install-dir ~/.dotnet

# Add to ~/.bashrc or ~/.profile:
export DOTNET_ROOT="$HOME/.dotnet"
export PATH="$PATH:$HOME/.dotnet:$HOME/.dotnet/tools"
```

### Option 3: Snap (Not Recommended for Dev Work)

```bash
sudo snap install dotnet-sdk --classic --channel=9.0/stable
```

> Avoid using the Snap install for active development. The `--classic` confinement works, but some tools (e.g., EF Core, test runners) that shell out to the file system can behave unexpectedly inside Snap's mount namespace.

---

## SDK & Runtime Info

```bash
dotnet --version                    # Show active SDK version
dotnet --info                       # Full environment info (SDK, runtime, RIDs, paths)
dotnet --list-sdks                  # All installed SDKs with install paths
dotnet --list-runtimes              # All installed runtimes (ASP.NET Core, .NET Core)
```

### Remove Old SDKs/Runtimes

```bash
# Via apt (if installed via apt feed)
sudo apt remove dotnet-sdk-8.0
sudo apt autoremove

# Via dotnet-install script (manual removal)
rm -rf ~/.dotnet/sdk/<version>
rm -rf ~/.dotnet/shared/Microsoft.NETCore.App/<version>
rm -rf ~/.dotnet/shared/Microsoft.AspNetCore.App/<version>
```

---

## global.json — SDK Version Pinning

Place a `global.json` at the root of your repo or solution to lock the SDK version for everyone on the project.

```bash
dotnet new globaljson                           # Create with current SDK version
dotnet new globaljson --sdk-version 8.0.404    # Create with specific version
```

Example `global.json`:

```json
{
  "sdk": {
    "version": "8.0.404",
    "rollForward": "latestPatch"
  }
}
```

> `rollForward` options: `disable`, `patch`, `feature`, `minor`, `major`, `latestPatch`, `latestFeature`, `latestMinor`, `latestMajor`

---

## Project Commands

### Create

```bash
dotnet new list                                 # List all available project templates
dotnet new <template> -n <ProjectName>          # Create a new project
dotnet new webapi -n MyApi                      # ASP.NET Core Web API
dotnet new mvc -n MyApp                         # MVC web app
dotnet new console -n MyCli                     # Console application
dotnet new classlib -n MyLib                    # Class library
dotnet new xunit -n MyTests                     # xUnit test project
dotnet new sln -n MySolution                    # Create a solution file
dotnet sln add <project>.csproj                 # Add project to solution
dotnet sln list                                 # List projects in solution
```

### Build & Run

```bash
dotnet build                                    # Build (default: Debug)
dotnet build -c Release                         # Build in Release configuration
dotnet build --no-restore                       # Skip implicit restore
dotnet run                                      # Build and run
dotnet run --project <path/to/project.csproj>  # Run a specific project
dotnet run -- --arg1 value                      # Pass args to the app (after --)
dotnet watch run                                # Run with hot reload on file changes
```

### Test

```bash
dotnet test                                     # Run all tests
dotnet test -c Release                          # Run tests in Release
dotnet test --filter "FullyQualifiedName~MyTest"  # Run specific tests by name pattern
dotnet test --logger "console;verbosity=detailed"
dotnet test --collect:"XPlat Code Coverage"    # Collect code coverage
```

### Clean

```bash
dotnet clean                                    # Delete build outputs
dotnet clean -c Release
find . -name "bin" -o -name "obj" | xargs rm -rf  # Nuclear option — delete all bin/obj
```

---

## Publishing

```bash
dotnet publish                                          # Publish (default: Debug, framework-dependent)
dotnet publish -c Release                               # Release configuration
dotnet publish -c Release -r linux-x64                 # Self-contained for linux-x64
dotnet publish -c Release -r linux-x64 --self-contained true
dotnet publish -c Release -r linux-x64 --self-contained false  # Framework-dependent with RID
dotnet publish -c Release -o ./publish                  # Specify output directory

# Single-file executable
dotnet publish -c Release -r linux-x64 --self-contained true -p:PublishSingleFile=true

# Trimmed single-file (smaller, but test trim compatibility)
dotnet publish -c Release -r linux-x64 --self-contained true \
  -p:PublishSingleFile=true -p:PublishTrimmed=true
```

### Common Runtime Identifiers (RIDs)

| RID | Target |
|-----|--------|
| `linux-x64` | 64-bit Linux (most servers/desktops) |
| `linux-arm64` | ARM64 Linux (Raspberry Pi 4, ARM servers) |
| `win-x64` | 64-bit Windows |
| `osx-x64` | macOS Intel |
| `osx-arm64` | macOS Apple Silicon |

---

## NuGet Packages

### Add / Remove Packages

```bash
dotnet add package <PackageName>                        # Add latest version
dotnet add package <PackageName> --version <ver>        # Add specific version
dotnet remove package <PackageName>                     # Remove package reference
dotnet add reference ../OtherProject/OtherProject.csproj  # Add project reference
```

### List & Audit

```bash
dotnet list package                             # List all package references
dotnet list package --outdated                  # Show packages with newer versions
dotnet list package --vulnerable               # Show packages with known CVEs
dotnet list package --deprecated               # Show deprecated packages
dotnet restore                                  # Restore all packages
dotnet restore --force                          # Force re-download
```

### NuGet Cache Management

```bash
dotnet nuget locals all --list                  # Show all cache locations
dotnet nuget locals all --clear                 # Clear all caches
dotnet nuget locals http-cache --clear          # Clear only HTTP cache
dotnet nuget locals global-packages --clear     # Clear global packages cache
```

### Private / Custom NuGet Feed

```bash
# Add a feed (stored in ~/.config/NuGet/NuGet.Config globally, or nuget.config in repo)
dotnet nuget add source <url> --name <FeedName>
dotnet nuget add source <url> --name <FeedName> --username <user> --password <token>

dotnet nuget list source                        # List configured sources
dotnet nuget disable source <FeedName>          # Temporarily disable a feed
dotnet nuget remove source <FeedName>           # Remove a feed
```

---

## .NET Global Tools

Global tools are installed to `~/.dotnet/tools` and available as regular CLI commands.

```bash
dotnet tool install -g <tool-name>              # Install a global tool
dotnet tool install -g dotnet-ef                # Example: EF Core CLI tools
dotnet tool install -g dotnet-outdated          # Check for outdated packages project-wide
dotnet tool install -g csharpier               # C# code formatter

dotnet tool list -g                             # List all installed global tools
dotnet tool update -g <tool-name>               # Update a specific tool
dotnet tool update -g --all                     # Update all global tools (if supported)
dotnet tool uninstall -g <tool-name>            # Remove a global tool
```

### EF Core Migrations (Common Workflow)

```bash
dotnet tool install -g dotnet-ef                # Install EF CLI (once)
dotnet ef migrations add <MigrationName>        # Create a new migration
dotnet ef migrations list                       # List all migrations
dotnet ef database update                       # Apply pending migrations
dotnet ef database update <MigrationName>       # Apply up to a specific migration
dotnet ef database drop                         # Drop the database (careful!)
dotnet ef migrations remove                     # Remove the last unapplied migration
dotnet ef dbcontext scaffold "<conn>" <provider> --output-dir Models  # Reverse-engineer DB
```

---

## Troubleshooting

### SDK Not Found / Wrong Version Active

```bash
dotnet --list-sdks                          # Check what's installed
dotnet --info                               # See which SDK is being resolved and why
cat global.json                             # Check if a global.json is overriding version
echo $DOTNET_ROOT                           # Check if DOTNET_ROOT is set unexpectedly
```

### Multiple .NET Installations Conflict

```bash
# Check all dotnet binaries on PATH
which -a dotnet
ls -la /usr/bin/dotnet
ls -la /usr/local/bin/dotnet
ls -la ~/.dotnet/dotnet
```

If you have both apt-installed and script-installed .NET, the one earlier in `$PATH` wins. Set `DOTNET_ROOT` and put it first in PATH explicitly in your `~/.bashrc`:

```bash
export DOTNET_ROOT=/usr/lib/dotnet           # apt feed install location
export PATH="$DOTNET_ROOT:$PATH"
export PATH="$PATH:$DOTNET_ROOT/tools"
```

### HTTPS / SSL Certificate Issues (Dev)

```bash
dotnet dev-certs https                      # Check dev certificate status
dotnet dev-certs https --trust             # Trust the dev cert (may need manual steps on Linux)
dotnet dev-certs https --clean             # Remove and regenerate
```

> On Linux, `--trust` doesn't automatically install to the OS certificate store. You may need to manually add it to your browser's certificate store or use `nss` tools.

### Restore / Build Failures

```bash
dotnet restore --verbosity detailed         # Verbose restore output
dotnet build --verbosity diagnostic         # Maximum build output
dotnet nuget locals all --clear             # Clear caches if packages are corrupted
```
