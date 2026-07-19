# PowerShell Enterprise Automation

A growing collection of PowerShell scripts for enterprise IT administration, automation, identity management, Active Directory, and Exchange environments.

This repository is intended to document practical PowerShell automation and provide reusable examples for common administrative and reporting tasks.

## Repository Structure

### Active Directory

PowerShell scripts related to Active Directory administration and identity management.

Current categories include:

- **Users** — User account administration and reporting
- **Groups** — Group and group membership management
- **Service Accounts** — Administration and reporting of service accounts
- **Functional Accounts** — Administration of non-personal functional accounts
- **Reporting** — Active Directory reporting and auditing utilities

### Exchange

PowerShell scripts related to Exchange and mailbox administration.

Current categories include:

- **User Mailboxes** — User mailbox administration and reporting
- **Shared Mailboxes** — Shared mailbox administration
- **Functional Mailboxes** — Functional or purpose-specific mailbox administration
- **Distribution Lists** — Distribution list administration and membership management
- **Reporting** — Exchange-related reporting utilities

### Utilities

General-purpose PowerShell utilities that may support administrative workflows across multiple categories.

## Script Documentation

Where appropriate, scripts in this repository will include PowerShell comment-based help with information such as:

- `.SYNOPSIS`
- `.DESCRIPTION`
- `.PARAMETER`
- `.EXAMPLE`
- `.NOTES`

Individual category documentation may provide additional information about scripts, prerequisites, permissions, and usage.

## Requirements

Requirements vary depending on the script.

Scripts may require components such as:

- Windows PowerShell or PowerShell
- Active Directory PowerShell module
- Exchange Management Shell or applicable Exchange PowerShell modules
- Appropriate administrative permissions

Always review the documentation and source code of a script before running it.

## Security Considerations

Scripts in this repository are intended for learning, demonstration, and administrative automation.

Before using any script in a production environment:

- Review and understand the source code.
- Test the script in a controlled or non-production environment.
- Verify required permissions and use least-privilege principles.
- Avoid hard-coding passwords, credentials, access tokens, or other secrets.
- Validate environment-specific values before execution.
- Use appropriate change-management and approval procedures.

Environment-specific and sensitive organizational information is excluded from the public repository.

## Disclaimer

The scripts in this repository are provided as examples and may require modification before use in a specific environment.

Test scripts thoroughly before using them in production systems. The repository owner is not responsible for unintended changes, data loss, service disruption, or other consequences resulting from the use of these scripts.

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.

## Project Status

This repository is under active development. Scripts and documentation will be added and improved over time as the project grows.
