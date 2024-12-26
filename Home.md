![Frame 12 (6)](https://github.com/user-attachments/assets/683e76fb-01a5-4762-8479-fb14e8409ede)

<div align="center">

# Welcome to the Mobile Wallet Project Wiki
The Mobile Wallet project is a kotlin multiplatform application designed to provide flexible and comprehensive digital wallet functionality across multiple platforms.

![Kotlin](https://img.shields.io/badge/Kotlin-7f52ff?style=flat-square&logo=kotlin&logoColor=white)
![Kotlin Multiplatform](https://img.shields.io/badge/Kotlin%20Multiplatform-4c8d3f?style=flat-square&logo=kotlin&logoColor=white)
![Compose Multiplatform](https://img.shields.io/badge/Jetpack%20Compose%20Multiplatform-000000?style=flat-square&logo=android&logoColor=white)
![badge-android](http://img.shields.io/badge/platform-android-6EDB8D.svg?style=flat)
![badge-ios](http://img.shields.io/badge/platform-ios-CDCDCD.svg?style=flat)
![badge-desktop](http://img.shields.io/badge/platform-desktop-DB413D.svg?style=flat)
![badge-js](http://img.shields.io/badge/platform-web-FDD835.svg?style=flat)
[![PR Checks](https://github.com/openMF/mobile-wallet/actions/workflows/pr-check.yml/badge.svg)](https://github.com/openMF/mobile-wallet/actions/workflows/pr-check.yml)
[![Join the chat at https://mifos.slack.com/](https://img.shields.io/badge/Join%20Our%20Community-Slack-blue)](https://mifos.slack.com/)

</div>

## Project Overview
Mobile Wallet is an open-source digital financial solution designed to provide a comprehensive, cross-platform mobile banking and payment application. Developed under the Mifos Initiative, this project aims to create a flexible and accessible digital wallet platform using Apache Fineract API.

## Quick Navigation

### Getting Started
1. [Set up an Environment](https://github.com/openMF/mobile-wallet/wiki/Set-up-an-environment)
2. [Project Setup](https://github.com/openMF/mobile-wallet/wiki/Project-Setup)
3. [Committing Your Changes](https://github.com/openMF/mobile-wallet/wiki/Committing-Your-Changes)

### Development Guidelines
- [Commit Style Guide](https://github.com/openMF/mobile-wallet/wiki/Commit-style-guide)
- [Squashing Commits](https://github.com/openMF/mobile-wallet/wiki/Squashing-Your-Commits)

### Technical Documentation
- [Architecture Overview](https://github.com/openMF/mobile-wallet/wiki/Architecture-Overview)
- [Modularization Overview](https://github.com/openMF/mobile-wallet/wiki/Modularization-Overview)

## Project Modules

```yaml
project-root/ Mobile Wallet
│
├── buildLogic/            # Shared build configuration(Gradle)
│
├── core/                  # Core business logic module
│   ├── common/            # Common code shared across platforms(KMP)
│   ├── model/             # Model classes and data structures(KMP)
│   ├── data/              # Data models and repositories(KMP)
│   ├── network/           # Networking and API clients(KMP)
│   ├── domain/            # Domain-specific logic(KMP)
│   ├── ui/                # UI components and screens(CMP)
│   ├── designsystem/      # App-wide design system(CMP)
│   └── datastore/         # Local data storage(KMP)
│
├── feature/               # CMP Feature Specific module
│   ├── accounts/          # CMP account specific module
│   ├── auth/              # CMP auth specific module
│   ├── editpassword/      # CMP editpassword specific logic
│   ├── faq/               # CMP faq specific logic
│   ├── finance/           # CMP finance specific logic
│   ├── history/           # CMP history specific logic
│   ├── home/              # CMP home specific logic
│   ├── invoices/          # CMP invoices specific logic
│   ├── kyc/               # CMP kyc specific logic
│   ├── make-transfer/     # CMP make-transfer specific logic
│   ├── merchants/         # CMP merchnats specific logic
│   ├── notification/      # CMP notification specific logic
│   ├── payments/          # CMP payments specific logic
│   ├── profile/           # CMP profile specific logic
│   ├── qr/                # CMP qr specific logic
│   ├── receipt/           # CMP receipt specific logic
│   ├── request-money/     # CMP request-money specific logic
│   ├── savedcards/        # CMP saved-cards specific logic
│   ├── send-money/        # CMP send-money specific logic
│   ├── settings/          # CMP settings specific logic
│   └── upi-setup/         # CMP upi-setup specific logic
│
├── mifospay-android/      # Android Application module
├── mifospay-ios/          # iOS Application module
├── mifospay-desktop/      # Desktop application module
├── mifospay-web/          # Web application module
│
├── mifospay-shared/       # Shared Kotlin Multiplatform code
```

## Contributing
Thank you for being so interested in contributing to the Mifos Mobile project by Mifos! We welcome all contributions and encourage you to follow these guidelines to ensure a smooth and efficient collaboration process.

To get started, please refer to the [Contribution Guide](https://github.com/openMF/mobile-wallet/wiki/Contribution-Guide) for detailed instructions on how to contribute to the project.

The [Open Source Guides](https://opensource.guide/) website has a collection of resources for individuals, communities, and companies who want to learn how to run and contribute to an open source project. Contributors and people new to open source alike will find the following guides especially useful:

- [How to Contribute to Open Source](https://opensource.guide/how-to-contribute/)
- [Building Welcoming Communities](https://opensource.guide/building-community/)

## Join Us on Slack
Mifos boasts an active and vibrant contributor community, Please join us on [slack](https://join.slack.com/t/mifos/shared_invite/zt-2f4nr6tk3-ZJlHMi1lc0R19FFEHxdvng). Once you've joined the mifos slack community, please join the `#mifos-mobile` channel to engage with mobile-wallet development. If you encounter any difficulties joining our Slack channel, please don't hesitate to open an issue. This will allow us to assist you promptly or send you an invitation.

[![Slack](https://img.shields.io/badge/Slack-4A154B?style=flat-square&logo=slack&logoColor=white)](https://join.slack.com/t/mifos/shared_invite/zt-2wvi9t82t-DuSBdqdQVOY9fsqsLjkKPA)
[![Jira](https://img.shields.io/badge/jira-%230A0FFF.svg?style=flat-square&logo=jira&logoColor=white)](https://mifosforge.jira.com/jira/software/c/projects/MW/issues/?filter=allissues&jql=project%20%3D%20%22MM%22%20ORDER%20BY%20created%20DESC)


## License
This project is open-source and available under Mozilla Public License Version 2.0 (MPL-2.0).