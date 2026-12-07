# Security Policy

The Penta Minds Research Council (PMRC) takes the security of its websites and their visitors seriously. This policy explains how to report a vulnerability and what to expect afterwards.

It applies to every repository in the PMRC ecosystem: `main`, `research`, `team`, `projects`, `toolkit` and the executive portfolio repositories (`president`, `managing-director`, `executive-directors`, `founder`, `co-founder`).

## 

## Supported versions

Security fixes are applied to the code that is live in production.

|Version|Supported|
|-|-|
|Default branch (live site)|Yes|
|Older branches and forks|No|

## 

## Reporting a vulnerability

**Please do not report security issues through public GitHub issues, pull requests or discussions.**



Send your report by email to [**trust@pentaminds.in**](mailto:trust@pentaminds.in).

Please include:

* A clear description of the issue and its potential impact
* The affected site and URL, or the repository, file and line
* Step-by-step instructions to reproduce it
* Screenshots, logs or proof-of-concept code, where helpful
* Your contact details, if you would like updates

## 

## What to expect

|Stage|Target|
|-|-|
|Acknowledgement of your report|Within 1 working days|
|Initial assessment|Within 2-3 working days|
|Status updates|At least every 7 days until resolved|
|Fix and coordinated disclosure|Agreed with you, based on severity|

Reports are handled by the Infrastructure Division. Credit is given on request once the issue is resolved.

## 

## Scope



**In scope**

* The PMRC websites and portfolio sites at `pentaminds.in` and its subdomains
* Code and configuration in the PMRC repositories
* Contact forms and survey interfaces, including validation and spam protection
* Exposure of credentials, internal email aliases or personal data



**Out of scope**

* Social engineering, phishing or physical attacks against Council members
* Denial-of-service or volumetric testing
* Automated scanning that generates excessive traffic
* Vulnerabilities in third-party services, unless caused by our configuration
* Reports with no demonstrable security impact, such as a missing best-practice header with no exploit

## 

## Responsible testing



Please act in good faith:

* Test only with accounts and data you own or have permission to use.
* Do not access, change or delete data that is not yours.
* Do not disrupt the availability of any site.
* Stop and report as soon as you confirm an issue.
* Allow reasonable time for a fix before any public disclosure.

The Council will not take action against researchers who follow this policy and report in good faith.

## 

## Handling sensitive data

* Never commit secrets, API keys, passwords, tokens or personal data.
* If a secret is committed by mistake, report it at once. It will be revoked and rotated, because removing it from history alone is not enough.
* Survey responses are anonymous research data and must not be exposed or linked to individuals.
* Public pages must not expose internal or functional email aliases.

## 

## Contributor responsibilities

* Review changes for security impact before requesting a merge.
* Validate and sanitise all user input, including contact and survey forms.
* Keep dependencies up to date and review security advisories.
* Load third-party scripts only from trusted sources, pinned to a specific version.

## 

## Other contacts

|Purpose|Address|
|-|-|
|Security reports|[trust@pentaminds.in](mailto:trust@pentaminds.in)|
|General enquiries|[writeus@pentaminds.in](mailto:writeus@pentaminds.in)|
|Support|[support@pentaminds.in](mailto:support@pentaminds.in)|





\---



*Last updated: 07 December 2026*

