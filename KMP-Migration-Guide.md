# Kotlin Multiplatform (KMP) Migration Guide

## Prerequisites and Important Notes

Before starting the migration process, please note:

- Module dependencies must be migrated in the correct order
- Feature modules should not depend on other feature modules
- Core module access rules:
  - Data modules can only access database and network modules
  - Network module can access datastore but not database
  - Domain module can only access data, common, and model modules (no direct access to network or database)

## Migration Process

### Step-by-Step Migration Instructions

1. **Initial Setup**
   - Apply the plugin and sync the project
   - Apply Platform or Common dependencies to the target module
   - Create `commonMain` directory and add package structure
   - Move all files from `main` directory to `commonMain`

2. **Code Migration**
   - Refactor and fix imports in each file
   - Migrate from Hilt DI to Koin DI Module
   - Create actual/expect declarations for platform-specific implementations

3. **Code Quality Checks**
   - Run Spotless (e.g., `./gradlew :core:model:spotlessApply`)
   - Run Detekt (e.g., `./gradlew :core:model:detekt`)
   - Review all changes thoroughly before committing

## Migration Order Reference

### Core Modules
1. [`:core:model`](https://github.com/openMF/mobile-wallet/commit/a3b4fd3bc3b9a88ab882c7002c4e0f4a01b97aa4)
2. [`:core:common`](https://github.com/openMF/mobile-wallet/commit/d6623f83493a81afee0ddbd5dd4a59ac0deb901d)
3. [`:core:datastore`](https://github.com/openMF/mobile-wallet/commit/f03a2a029735ac201567e4b7794b4f1d6c329b15)
4. [`:core:network`](https://github.com/openMF/mobile-wallet/commit/278da28c33a1130cc3fbda64b91a31d0ac11e6fd)
5. [`:core:designsystem`](https://github.com/openMF/mobile-wallet/commit/d5b7c52e65167959158db5c5545cebe8002f2703) (with CMP)
6. [`:core:ui`](https://github.com/openMF/mobile-wallet/commit/69a04d86398eae83e1d106404048ba276599b401) (with CMP)

### Libraries
- [`:libs:passcode`](https://github.com/openMF/mobile-wallet/commit/a1ca686adca9002f80ca5e301b8e5d252094a008)

### Feature Modules
1. Authentication & Security
   - [`:feature:auth`](https://github.com/openMF/mobile-wallet/commit/ae2b15b88348d11773df71d9b31a1421ef041ded)
   - [`:feature:edit-password`](https://github.com/openMF/mobile-wallet/commit/a4360f2ff81cbf1faa141e3784b99174cf608fe8)
   - [`:feature:kyc`](https://github.com/openMF/mobile-wallet/commit/7a4c54e07e32999e3fe959c683e923399e65117f)

2. Main Features
   - [`:feature:home`](https://github.com/openMF/mobile-wallet/commit/d295cabba81ac9dbba7a6c8b72ba8f594d6f9aa5)
   - [`:feature:profile`](https://github.com/openMF/mobile-wallet/commit/5d84fb58e23c54f1be9f9f691512ed338c7a22d7)
   - [`:feature:settings`](https://github.com/openMF/mobile-wallet/commit/d78a798f673b2ef02efbeaa22cb7306a555c2130)
   - [`:feature:history`](https://github.com/openMF/mobile-wallet/commit/32498f60b83243c3352033f4691fa220e025cc27)

3. Financial Features
   - [`:feature:payments`](https://github.com/openMF/mobile-wallet/commit/0121c2a8972e360b3a89fec4523b387b5af882a1)
   - [`:feature:finance`](https://github.com/openMF/mobile-wallet/commit/723b13b696d53a0925ec17eee7856a9e2e1c8fa6)
   - [`:feature:account`](https://github.com/openMF/mobile-wallet/commit/20ba4eebbab798e842aedf2928977ccf8554ee7b)
   - [`:feature:invoices`](https://github.com/openMF/mobile-wallet/commit/de590f8efe648ee47ca5e4020b48e482baf8ecca)
   - [`:feature:saved-cards`](https://github.com/openMF/mobile-wallet/commit/ff171dd79885fe66f328e3892fddfaec0dd5758a)
   - [`:feature:standing-instruction`](https://github.com/openMF/mobile-wallet/commit/c553d95615d4bd12956f018dd418eb0c265b9e29)

4. Transfer & Payment Features
   - [`:feature:request-money`](https://github.com/openMF/mobile-wallet/commit/2a5f1bf526bd64761fffe64639f79714a2ee66fe)
   - [`:feature:make-transfer`](https://github.com/openMF/mobile-wallet/commit/809e0a3bf5ccc2e38463e7c112d5b2283b43b80c)
   - [`:feature:receipt`](https://github.com/openMF/mobile-wallet/commit/311d0b5dc5e264ce87efcc6fbbe12524e023f8cf)

5. Additional Features
   - [`:feature:notification`](https://github.com/openMF/mobile-wallet/commit/3135f66c1cf5f5c6f5fa177b41618930ea021bfa)
   - [`:feature:faq`](https://github.com/openMF/mobile-wallet/commit/a4360f2ff81cbf1faa141e3784b99174cf608fe8)
   - [`:feature:qr`](https://github.com/openMF/mobile-wallet/commit/f0ff23be8e35f9565fd8ef0d07ce7beeea6deccb)
   - [`:feature:upi-setup`](https://github.com/openMF/mobile-wallet/commit/a246b70250fc7aa09e3500c26faedb42403452ac)

### Final Steps
1. [Perform final cleanup](https://github.com/openMF/mobile-wallet/commit/55ba0623d5a1c5a6d597f6d276eb304538a4abcb)
2. [Set up iOS application](https://github.com/openMF/mobile-wallet/commit/67661de6c276f278b4f3dcdc718ad0d63aa2db59)

## Reference Commits

Initial setup and key migrations:
- [Initial KMP Setup](https://github.com/openMF/mobile-wallet/commit/348ec06ff7979ff7a7761109c746392a61497e25)
- Core Module Migrations: [model](https://github.com/openMF/mobile-wallet/commit/a3b4fd3bc3b9a88ab882c7002c4e0f4a01b97aa4) to [ui](https://github.com/openMF/mobile-wallet/commit/69a04d86398eae83e1d106404048ba276599b401)
- Feature Module Migrations: [auth](https://github.com/openMF/mobile-wallet/commit/ae2b15b88348d11773df71d9b31a1421ef041ded) to [upi-setup](https://github.com/openMF/mobile-wallet/commit/a246b70250fc7aa09e3500c26faedb42403452ac)
- [Final Cleanup](https://github.com/openMF/mobile-wallet/commit/55ba0623d5a1c5a6d597f6d276eb304538a4abcb)
- [iOS Setup](https://github.com/openMF/mobile-wallet/commit/67661de6c276f278b4f3dcdc718ad0d63aa2db59)

## Post-Migration Checklist

1. Verify all modules have been migrated correctly
2. Ensure all tests pass
3. Check platform-specific implementations
4. Review dependency graph
5. Create pull request for review

Remember to consult the official architecture guide for additional information and best practices.