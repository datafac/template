
# Datafac.Template

A template repo for quickly creating a C# .NET package which builds on GitHub 
and publishes to NuGet.

[![Build-Deploy](https://github.com/datafac/template/actions/workflows/dotnet.yml/badge.svg)](https://github.com/datafac/template/actions/workflows/dotnet.yml)
![NuGet Version](https://img.shields.io/nuget/v/Datafac.Template)
![GitHub License](https://img.shields.io/github/license/Datafac/Template)
![NuGet Downloads](https://img.shields.io/nuget/dt/Datafac.Template)
![GitHub Sponsors](https://img.shields.io/github/sponsors/psiman62)


## In-the-box
- Visual Studio centric .gitignore
- Github workflow to build, test and deploy to Nuget
- NerdBank.GitVersioning
- strong naming
- build status and other badges
- package targets netstandard2.0, net8.0, net10.0
- includes publishing symbols (snupkg)
- XUnitV3 test project using Shoudly, VerifyXUnit and PublicApiGenerator
- unit tests target net481, net10.0, net11.0

## How to use
1. Create a new repo by importing this repo.
2. Globally rename "DataFac" to your organisation name in *all* files and folders.
   - e.g. Datafac to MyOrgName
3. Globally rename "Template" to your new package name in *all* files and folders.
   - e.g. Template to MyPackage
4. Rename MyClass1.cs to match your first class name.
5. Rename MyClassTests.cs to match your first test class name.
6. Update version.json and this readme.md
7. Generate and update SigningKey.snk
8. Update the license properties in the .csproj file.
9. If you will write tests uning Verify, enter your Verify license
   details in the test project. If not, remove the package reference
   to Verify.
10. Login to your NuGet account, and make sure Trusted Publishing is set up
	for the repository in which this package will be published from. This is 
	required for publishing from GitHub Actions.
11. Build, test, commit, re-test release in mode and push!

## Coming soon
- SponsorCheck for verifying that consumers of your package are licensed to use your package.
- Sample Benchmarking project using BenchmarkDotNet.
- Sample data modelling project using DTOMaker.

## How to sponsor
If you find this template useful, please consider sponsoring my work on GitHub 
at https://github.com/sponsors/Psiman62
or buy me a coffee at https://www.buymeacoffee.com/psiman62