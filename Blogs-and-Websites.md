# Blogs and Websites

A curated list of articles and implementation guides focused specifically on Installomator.

## Overview

* [Deployment and Integration](#deployment-and-integration)
* [Marriott Library / University of Utah](#marriott-library--university-of-utah)
* [Scripting OS X](#scripting-os-x)
* [Technical Workflows](#technical-workflows)
* [The BigMacAdmin Blog](#the-bigmacadmin-blog)
* [Submit a Resource](#submit-a-resource)

## Deployment and Integration

| Year | Article | Publisher | Description |
| --- | --- | --- | --- |
| 2025 | [Streamlined Application Deployment for Schools with Jamf School](https://www.jamf.com/blog/application-deployment-jamf-school-installomator/) | Jamf | Describes deploying and updating applications with Installomator through Jamf School. |
| 2025 | [Part 2: Customize Your Onboarding Experience with Jamf Setup Manager](https://www.jamf.com/blog/part-2-customize-your-onboarding-experience-with-jamf-setup-manager/) | Jamf | Shows how Jamf Setup Manager uses Installomator actions during automated enrollment. |
| 2025 | [macOS App Notification Bug in the Latest Installomator Release](https://blog.intunepckgr.com/2025/04/03/macos-app-notification-bug-in-latest-installomator-release/) | Pckgr | Troubleshoots Installomator notifications in an Intune-based application workflow. |
| 2024 | [Setup Manager Offers Streamlined Device Enrollment for Mac](https://www.jamf.com/blog/apple-device-enrollment-jamf-setup-manager/) | Jamf | Introduces Setup Manager workflows that can run Installomator labels during device enrollment. |
| 2024 | [Effortless macOS App Updates with Pckgr's Update Only Feature](https://blog.intunepckgr.com/2024/10/01/effortless-macos-app-updates-with-pckgrs-update-only-feature/) | Pckgr | Shows how to update existing macOS applications without installing them on devices where they are absent. |
| 2024 | [Easily Deploy macOS Applications to Intune with Pckgr](https://blog.intunepckgr.com/2024/09/19/easily-deploy-macos-applications-to-intune-with-pckgr/) | Pckgr | Walks through deploying Installomator-backed application scripts to Microsoft Intune. |
| 2024 | [Installing Apps Using Installomator in Workspace ONE UEM](https://github.com/mjsanders/installomator_wso) | Maurits Sanders | Covers script and payload-free package workflows, Intelligent Hub presentation, updates, and troubleshooting. |
| 2024 | [How to Configure Baseline for Jamf Pro](https://hcsonline.com/support/resources/white-papers/how-to-configure-baseline-for-jamf-pro) | HCS Technology Group | Configures a Baseline enrollment workflow that installs applications from Installomator labels. |
| 2023 | [Installomator: The One Installer Script to Rule Them All](https://kb.filewave.com/books/software-deployment-recipes-macos/page/installomator-the-one-installer-script-to-rule-them-all-macos-pkg) | FileWave | Provides a practical guide to deploying Installomator and running labels through FileWave. |
| Undated | [Install Application(s) Using Installomator](https://documentation.n-able.com/remote-management/userguide/Content/automated-tasks/mac-install-app-using-installomator.htm) | N-able | Documents an automated task for installing or updating one or more applications with Installomator labels. |

## Marriott Library / University of Utah

| Year | Article | Description |
| --- | --- | --- |
| 2026 | [Building Your Own Installomator, Part 1: Why Fork It, and a Quick Start](https://apple.lib.utah.edu/building-your-own-custom-installomator/) | Explains when an organization-specific fork is useful and introduces building and distributing a custom Installomator package. |
| 2026 | [Building Your Own Installomator, Part 2: Branches, Cadence, and Choosing a Workflow Level](https://apple.lib.utah.edu/building-your-own-installomator-part-2-branches-cadence-and-choosing-a-workflow-level/) | Discusses branch selection, update cadence, and workflow options for maintaining an internal build. |
| 2026 | [Building Your Own Installomator, Part 3: Hands-On, Pulling and Curating Labels](https://apple.lib.utah.edu/building-your-own-installomator-part-3-hands-on-pulling-and-curating-labels/) | Walks through selectively importing and maintaining label fragments with Git or GitHub Desktop. |
| 2026 | [Building Your Own Installomator, Part 4: Building and Deploying Your Package](https://apple.lib.utah.edu/building-your-own-installomator-part-4-building-and-deploying-your-package/) | Covers assembling a custom script, building the installer package, and deploying it with Jamf Pro. |
| 2026 | [Installomator Blocking Processes: When to Quit, Prompt, Wait, or Walk Away](https://apple.lib.utah.edu/installomator-blocking-processes-when-to-quit-prompt-wait-or-walk-away/) | Explains `blockingProcesses` and `BLOCKING_PROCESS_ACTION` behavior for applications that are open during an update. |
| 2026 | [Installomator: Post-Install Policies, Triggers, and Follow-Up Actions](https://apple.lib.utah.edu/installomator-post-install-policies-triggers-and-follow-up-actions/) | Explores follow-up policies and actions that can run after Installomator completes an installation. |
| 2025 | [Solving Dropbox Post-Install Issues with Installomator and Jamf Pro](https://apple.lib.utah.edu/solving-dropbox-post-install-script-issues-with-installomator-and-jamf-pro/) | Documents a Jamf Pro post-install workflow for resolving Dropbox helper issues after an Installomator deployment. |

## Scripting OS X

| Year | Article | Description |
| --- | --- | --- |
| 2025 | [Installomator v10.8](https://scriptingosx.com/2025/03/installomator-v10-8/) | Release overview covering the expansion to more than 1,000 labels and improvements to contribution automation. |
| 2025 | [Installomator v10.7](https://scriptingosx.com/2025/01/installomator-v10-7/) | Release overview covering new and updated labels, contribution templates, and automated testing work. |
| 2024 | [Installomator v10.6](https://scriptingosx.com/2024/08/installomator-v10-6/) | Discusses the project's label backlog, maintenance challenges, and plans for additional automation. |
| 2023 | [Installomator v10.3 and v11.0beta1](https://scriptingosx.com/2023/02/installomator-v10-3-and-v11-0beta1/) | Explains the parallel stable and beta release strategy used to deliver label fixes while testing core changes. |
| 2022 | [Installomator v10.0](https://scriptingosx.com/2022/11/installomator-v10-0/) | Release overview introducing swiftDialog integration and highlighting the growth of the label catalog. |
| 2022 | [Installomator v9.0](https://scriptingosx.com/2022/02/update-installomator-v9-0/) | Covers major changes to debug modes, minimum OS checks, logging, blocking behavior, and label variables. |
| 2021 | [Installomator v0.7](https://scriptingosx.com/2021/10/installomator-update-v0-7/) | Documents the stable release of label fragments, App Store app detection, and updated blocking-process behavior. |
| 2021 | [Installomator v0.7b1](https://scriptingosx.com/2021/08/installomator-v0-7b1-prerelease/) | Explains the move to label fragments, the assembly workflow, and changes to installed-app discovery. |
| 2020 | [Using Installomator with Jamf Pro](https://scriptingosx.com/2020/06/using-installomator-with-jamf-pro/) | Details a Jamf Pro implementation using policies, smart groups, Self Service, patch reporting, and Installomator labels. |
| 2020 | [Introducing Installomator](https://scriptingosx.com/2020/05/introducing-installomator/) | Introduces Installomator's deployment model, security checks, limitations, and relationship to AutoPkg. |

## Technical Workflows

| Year | Article | Publisher | Description |
| --- | --- | --- | --- |
| 2026 | [Wiring Cask Metadata into Installomator Using Patcher's API](https://liquidzoo.io/blog/installomator-without-a-label/) | Liquid Zoo | Uses Patcher's API and `valuesfromarguments` to deploy software that does not yet have an Installomator label. |
| 2026 | [swiftDialog Inspect Mode for Installomator](https://snelson.us/2026/02/swiftdialog-inspect-mode-for-installomator-1-0-0a1/) | Dan K. Snelson | Demonstrates real-time monitoring of Installomator installations with swiftDialog 3 Inspect Mode. |
| 2026 | [Keeping macOS Apps Updated with App Auto-Patch and Intune](https://www.oddsandendpoints.co.uk/posts/macos-app-auto-patch-intune/) | Odds and Endpoints | Walks through configuring Installomator-backed App Auto-Patch with Microsoft Intune. |
| 2026 | [App Auto Patch: Automating macOS App Updates](https://www.ict-group.cz/en/app-auto-patch-automating-macos-app-updates) | ICT-GROUP | Describes packaging Installomator and deploying App Auto-Patch through Microsoft Intune. |
| 2025 | [App Auto-Patch 3: 17-minute Quick-start for Jamf Pro](https://snelson.us/2025/04/app-auto-patch-3-17-minute-quick-start-for-jamf-pro/) | Dan K. Snelson | Provides a concise Jamf Pro setup guide for the Installomator-backed App Auto-Patch workflow. |
| 2024 | [App Auto-Patch 2.0.5](https://techitout.xyz/2024/01/06/app-auto-patch-2-0-5-via-swiftdialog-2-3-2/) | Tech IT Out | Details App Auto-Patch improvements to Installomator label matching, options, version checks, and deferrals. |
| 2024 | [Installomator Mate](https://hennig.nu/appar/installomatormate) | hennig.nu | Introduces a graphical interface for finding labels, configuring options, and exporting Installomator scripts. |
| 2022 | [Reset User-deferred Jamf Pro Policies](https://snelson.us/2022/12/reset-user-deferred-jamf-pro-polices/) | Dan K. Snelson | Shows how to clear policy-specific deferrals in a Jamf Pro and Installomator workflow. |
| 2022 | [Jamf Pro Self Service Racing Stripes with Installomator and swiftDialog](https://snelson.us/2022/11/installomator-racing-stripes/) | Dan K. Snelson | Enhances Installomator Self Service policies with branded progress, notifications, app reveal, and inventory updates. |
| 2022 | [Auto-reveal App after Self Service Installation](https://snelson.us/2022/07/auto-reveal-app-after-self-service-installation/) | Dan K. Snelson | Uses Jamf Pro policy names to reveal applications installed through Installomator. |

## The BigMacAdmin Blog

| Year | Article | Description |
| --- | --- | --- |
| 2024 | [Using Installomator with a Pinned Application Version](https://bigmacadmin.wordpress.com/2024/08/12/pinning-application-versions-with-installomator/) | Shows how to override label values at runtime and select older application versions based on the installed macOS version. |
| 2024 | [Dialogomator: A GUI for Trying Out Installomator Labels](https://bigmacadmin.wordpress.com/2024/07/05/dialogomator-a-gui-for-trying-out-installomator-labels/) | Introduces a swiftDialog interface for listing, testing, and running Installomator labels. |
| 2023 | [Nudge and Installomator: TeamID Update and valuesfromarguments Example](https://bigmacadmin.wordpress.com/2023/02/08/nudge-and-installomator-teamid-update-and-valuesfromarguments-example/) | Demonstrates using `valuesfromarguments` to override a label while waiting for an upstream Team ID update. |

## Submit a Resource

Know of another useful Installomator article or implementation guide? Please submit a pull request with the title, publisher, publication year, a brief description, and a public link.

* [Submit a pull request](https://github.com/Installomator/Installomator/pulls)

Recommended details:

| Year | Article | Publisher | Description | Link |
| --- | --- | --- | --- | --- |
| 2026 | Article title | Publisher name | One brief sentence describing its relevance to Installomator. | [Article](https://example.com) |
