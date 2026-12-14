---
page_type: sample
languages:
- csharp
products:
- dotnet
description: "Key store for Double Key Encryption"
urlFragment: ""
---

# Source code repository for the Double Key Encryption (DKE) service for Microsoft 365

Use this repository to download the DKE service. Once you download, install, and set up the DKE service, you keep your keys under your control. This way, your keys are never exposed to Microsoft. Follow the instructions at https://aka.ms/dke to get started.

## .NET requirements

This project targets .NET 10 LTS. To build the sample, install .NET SDK 10.0.404 or later.

For framework-dependent deployments, use ASP.NET Core Runtime 10.0.15 or later in the .NET 10 release. If you host the sample in IIS, install the corresponding .NET 10 Hosting Bundle.

See [CHANGELOG.md](CHANGELOG.md) for changes and compatibility notes.

## Hosting on IIS: host hardening

The DKE service is an ASP.NET Core application. It is not affected by CVE-2026-142748 (NemesIIS), which targets classic ASP.NET on .NET Framework.

When the service is hosted on IIS on Windows Server, the DKE endpoint must be reachable from the internet. Harden the host accordingly:

- Apply the December 2026 .NET Framework security update and reboot. Windows Server ships .NET Framework for compatibility, and an unpatched host exposes the stock Default Web Site and classic ASP.NET handlers to NemesIIS.
- Remove or disable the stock Default Web Site and any classic ASP.NET `.aspx` handlers that the DKE site does not need.
- Keep the DKE site on the minimum set of bindings, behind a WAF where possible.
- Do not store private keys or secrets in plaintext `appsettings.json` on a host that can be compromised. Use a secret store, and rotate the private key if it was stored in clear in `appsettings.json` and the host may have been exposed.
- Monitor IIS logs for the request patterns associated with this exploitation, such as `(X(`, `WinSxS`, `aspnet_webadmin`, `.aspx`, and `..?`.

This is deployment guidance. It does not change the DKE protocol or the sample code.

## Warning

IMPORTANT NOTICE: This project includes code for encryption libraries. You are responsible for complying with all applicable international and national laws that apply to this software, including the U.S. Export Administration Regulations, as well as end-user, end use and destination restrictions by U.S. and other governments.

## Contents

| File or folder       | Description                                                                             |
|----------------------|-----------------------------------------------------------------------------------------|
| `src`                | Contains the DKE service source code.                                                   |
| `.gitignore`         | Identifies what to ignore at commit time.                                               |
| `CODE_OF_CONDUCT.md` | Outlines expectations for participation in Microsoft-managed open source communities.   |
| `README.md`          | This README file.                                                                       |
| `LICENSE`            | The license for the DKE service software.                                               |
| `SECURITY.md`        | Describes how to contact Microsoft to report a security vulnerability.                  |

## Contributing

This project welcomes contributions and suggestions. Most contributions require you to agree to a
Contributor License Agreement (CLA) declaring that you have the right to, and actually do, grant us
the rights to use your contribution. For details, visit https://cla.opensource.microsoft.com.

When you submit a pull request, a CLA bot will automatically determine whether you need to provide
a CLA and decorate the PR appropriately (e.g., status check, comment). Simply follow the instructions
provided by the bot. You will only need to do this once across all repos using our CLA.

This project has adopted the [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/).
For more information see the [Code of Conduct FAQ](https://opensource.microsoft.com/codeofconduct/faq/) or
contact [opencode@microsoft.com](mailto:opencode@microsoft.com) with any additional questions or comments.

[Coding Guidelines](https://blogs.msdn.microsoft.com/brada/2005/01/26/internal-coding-guidelines/)
[Capitalization Conventions](https://docs.microsoft.com/dotnet/standard/design-guidelines/capitalization-conventions)
