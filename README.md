
# Datafac.Template

[![Build-Deploy](https://github.com/datafac/template/actions/workflows/dotnet.yml/badge.svg)](https://github.com/datafac/template/actions/workflows/dotnet.yml)
![NuGet Version](https://img.shields.io/nuget/v/Datafac.Template)
![GitHub License](https://img.shields.io/github/license/Datafac/Template)
![NuGet Downloads](https://img.shields.io/nuget/dt/Datafac.Template)
![GitHub Sponsors](https://img.shields.io/github/sponsors/psiman62)

---

Start of template instructions - when complete, delete eveything below this line and start writing your own readme.

This is a template repo for quickly creating a C# .NET package which builds on GitHub 
and publishes to NuGet.

## In-the-box
- Visual Studio centric .gitignore
- Github workflow to build, test and deploy to Nuget
- NerdBank.GitVersioning
- SponsorCheck - checks for sponsorship of the package at build time - remove if not needed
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
4. Globally rename "Psiman62" to your GitHub account name in *all* files and folders.
   - e.g. Psiman62 to MyGitHubAccount
5. Rename MyClass1.cs to match your first class name.
6. Rename MyClassTests.cs to match your first test class name.
7. Update version.json and this readme.md
8. Generate and update SigningKey.snk
9. Update the license properties in the .csproj file.
10. If you will write tests uning Verify, enter your Verify license
   details in the test project. If not, remove the package reference
   to Verify.
11. Login to your NuGet account, and make sure Trusted Publishing is set up
	for the repository in which this package will be published from. This is 
	required for publishing from GitHub Actions.
12. If SponsorCheck is not required, remove the package reference to SponsorCheck from the .csproj file. If required, 
	make sure you have:
	a) a GitHub account with sponsorship enabled and payment tiers configured
	b) created a GitHub personal access token (PAT) for SponsorCheck to use to read your GitHub profile
	c) saved the PAT in the local secrets store using the command `dotnet user-secrets set "SponsorCheck:GitHubToken" "<your token>"`
	d) added the PAT to the GitHub environment variables named `GitHubToken`

	For more information, refer to [SponsorCheck](https://github.com/SimonCropp/SponsorCheck)
13. Build, test, commit, re-test release in mode and push!

## Coming soon
- Sample Benchmarking project using BenchmarkDotNet.
- Sample data modelling project using DTOMaker.

End of template instructions - when complete, delete eveything above this line and start writing your own readme.

---

## Sponsorship

Sponsorship is now checked at build time.

This package now bundles [SponsorCheck](https://github.com/SimonCropp/SponsorCheck) — a build-time 
check that asks teams using this package to sponsor its ongoing development. SponsorCheck adds no runtime dependency - 
the check runs only during the build.

After upgrading, every build looks for one of the options below. If none is configured the build fails with an error.

### What you need to do

Pick exactly one of the following and add it where the package is referenced (on the `<PackageReference>`, or on the `<PackageVersion>` in `Directory.Packages.props` if you use Central Package Management).

Prefer a guided setup? The [SponsorCheck setup wizard for `DataFac.Template`](https://simoncropp.github.io/SponsorCheck/package/DataFac.Template) reads this package's published configuration from nuget.org and generates the exact snippet and the file it belongs in.

#### Option 1 — Sponsor

Sponsor the author, then declare the account you sponsor under:

```xml
<!-- Without Central Package Management: in the consuming .csproj -->
<PackageReference Include="DataFac.Template" Version="0.5.1" GitHubSponsorAccount="your-account" />

<!-- With Central Package Management: on the matching PackageVersion in Directory.Packages.props -->
<PackageVersion Include="DataFac.Template" Version="0.5.1" GitHubSponsorAccount="your-account" />
```

Sponsor at https://github.com/sponsors/Psiman62

_Started sponsoring only recently?_ If your sponsorship began after this version was published, the bundled list cannot contain you yet — add `SponsorshipStart="yyyy-MM-dd"` alongside the account to attest to the start date until you upgrade to a later release.

#### Option 2 — Private license

If you have a private (B2B) licensing arrangement, set a time-bounded license. The value is `yyyy-MM` (the last covered month) and is valid through the end of that month (UTC). Values more than one year out are rejected, so renewal is a periodic one-line edit:

```xml
<!-- Without Central Package Management: in the consuming .csproj -->
<PackageReference Include="DataFac.Template" Version="0.5.1" SponsorshipLicensedUntil="yyyy-MM" />

<!-- With Central Package Management: on the matching PackageVersion in Directory.Packages.props -->
<PackageVersion Include="DataFac.Template" Version="0.5.1" SponsorshipLicensedUntil="yyyy-MM" />
```

#### Option 3 — Opt out

You can opt out of the check. The build stays green but logs a breach-of-license warning on every build.

```xml
<!-- Without Central Package Management: in the consuming .csproj -->
<PackageReference Include="DataFac.Template" Version="0.5.1" SponsorshipLicenseIgnored="true" />

<!-- With Central Package Management: on the matching PackageVersion in Directory.Packages.props -->
<PackageVersion Include="DataFac.Template" Version="0.5.1" SponsorshipLicenseIgnored="true" />
```

### Reference

Build diagnostics use `SC0xx` codes — see the [verifier diagnostic reference](https://github.com/SimonCropp/SponsorCheck/blob/main/docs/VerifierDiagnosticCodes.md).

