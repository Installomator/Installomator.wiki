# Tools and Projects

A curated list of tools and projects that use Installomator, depend on its labels, or provide workflows built around it.

## Overview

* [Application Management and Patching](#application-management-and-patching)
* [Label and Workflow Tools](#label-and-workflow-tools)
* [Enrollment and Onboarding](#enrollment-and-onboarding)
* [Submit a Project](#submit-a-project)

## Application Management and Patching

| Project | Description |
| --- | --- |
| [App Auto-Patch](https://github.com/App-Auto-Patch/App-Auto-Patch) | An MDM-agnostic patching workflow that discovers installed applications, matches them to Installomator labels, and uses Installomator with swiftDialog to provide automated updates and user deferrals. |
| [Intuneomator](https://github.com/gilburns/Intuneomator) | A macOS application for managing application deployments in Microsoft Intune using Installomator's label catalog. |
| [Patcher](https://github.com/liquidz00/Patcher) | A patching and reporting tool that matches Jamf Pro patch titles against Installomator's label catalog. |
| [Patchomator](https://github.com/Mac-Nerd/patchomator) | A management script that discovers installed applications, maps them to Installomator labels, and invokes Installomator to apply updates. |
| [Pckgr](https://intunepckgr.com) | An application deployment service whose macOS repository uses Installomator-based scripts to install and update applications through Microsoft Intune. |
| [Third-Party-Patcher](https://github.com/gilburns/Third-Party-Patcher) | An MDM-agnostic, daemon-based patching system that uses Installomator labels to discover applications, stage installers, apply updates, and provide user prompts through swiftDialog. |

## Label and Workflow Tools

| Project | Description |
| --- | --- |
| [Installomator Mate](https://hennig.nu/appar/installomatormate) | A graphical interface for searching Installomator labels, configuring settings, and exporting scripts for use in deployment workflows. |

## Enrollment and Onboarding

| Project | Description |
| --- | --- |
| [Baseline](https://github.com/SecondSonConsulting/Baseline) | An MDM-agnostic zero-touch or light-touch workflow that can install configured Installomator labels alongside packages and scripts. |
| [Jamf Setup Manager](https://github.com/jamf/Setup-Manager) | A macOS enrollment tool for Jamf Pro and Jamf School that supports Installomator labels as setup actions. |
| [macOS Setup Scripts](https://github.com/JesseWebDotCom/macos-setup-scripts) | A standalone fresh-Mac setup workflow that uses Installomator for application installation and App Auto-Patch for ongoing updates. |
| [SYM-Lite](https://github.com/setup-your-mac/SYM-Lite) | A swiftDialog-based selection and reporting interface that can execute Installomator labels, Homebrew items, and Jamf Pro policy triggers. |

## Submit a Project

Know of another maintained tool or project with a direct Installomator integration? Please submit a pull request with the project name, a brief description of how it uses Installomator, and a link to its public documentation or source repository.

* [Submit a pull request](https://github.com/Installomator/Installomator/pulls)

Recommended details:

| Project | Category | Description | Installomator Integration | Link |
| --- | --- | --- | --- | --- |
| Project name | Application Management and Patching, Label and Workflow Tools, or Enrollment and Onboarding | One brief sentence describing the project. | One brief sentence describing how it uses Installomator. | [Project documentation](https://example.com) |
