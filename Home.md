# Welcome to telegram-webapp-sdk

[![Crates.io](https://img.shields.io/crates/v/telegram-webapp-sdk)](https://crates.io/crates/telegram-webapp-sdk)
[![docs.rs](https://img.shields.io/docsrs/telegram-webapp-sdk)](https://docs.rs/telegram-webapp-sdk)
[![CI](https://github.com/RAprogramm/telegram-webapp-sdk/actions/workflows/ci.yml/badge.svg)](https://github.com/RAprogramm/telegram-webapp-sdk/actions/workflows/ci.yml)
[![codecov](https://codecov.io/gh/RAprogramm/telegram-webapp-sdk/graph/badge.svg?token=7FP6HC20BK)](https://codecov.io/gh/RAprogramm/telegram-webapp-sdk)

A type-safe, ergonomic Rust wrapper for the [Telegram Web Apps JavaScript API](https://core.telegram.org/bots/webapps).

## What is telegram-webapp-sdk?

`telegram-webapp-sdk` provides Rust developers with a comprehensive toolkit for building Telegram Mini Apps (WebApps). It offers:

- **Type Safety**: Rust bindings that catch errors at compile time
- **Framework Integration**: First-class support for Yew and Leptos
- **Complete API Coverage**: Wraps the entire Telegram WebApp JavaScript API
- **Developer Experience**: Macros for routing, initialization, and component creation

## Quick Links

- [1. Introduction](1.-Introduction) - What is the SDK and how it works
- [2. Installation & Setup](2.-Installation-&-Setup) - Get started with professional project setup
- [3. Core Concepts](3.-Core-Concepts) - Understand initialization, context, and types
- [10. Demo & Examples Deep Dive](10.-Demo-&-Examples-Deep-Dive) - Complete guide to demo and examples with detailed local installation

## Key Features

### 🎯 Comprehensive API Coverage
- User interactions (contact sharing, phone requests)
- Invoice payments
- Cloud & device storage
- Biometric authentication
- Location services
- Device sensors (accelerometer, gyroscope)
- Haptic feedback
- QR code scanning
- And more...

### 🚀 Framework Support
Works seamlessly with popular Rust web frameworks:
- **Yew** - Component-based UI with hooks
- **Leptos** - Fine-grained reactivity

### 🧩 Powerful Macros
```rust
use telegram_webapp_sdk::{telegram_app, telegram_router};

#[telegram_app(auto_init)]
fn App() -> Html {
    telegram_router! {
        "/" => Home,
        "/profile" => Profile,
    }
}
```

### 🧪 Testing Support
Built-in mock environment for testing without Telegram:
```rust
use telegram_webapp_sdk::mock::init_mock;

init_mock(MockConfig::default());
```

## Project Status

- **Current Version**: 0.3.0
- **MSRV**: Rust 1.90+
- **Telegram WebApp API**: 9.2
- **License**: MIT

## Community

- [GitHub Repository](https://github.com/RAprogramm/telegram-webapp-sdk)
- [Issue Tracker](https://github.com/RAprogramm/telegram-webapp-sdk/issues)
- [Changelog](https://github.com/RAprogramm/telegram-webapp-sdk/blob/main/CHANGELOG.md)

## Breaking Changes in v0.3.0

Version 0.3.0 removes server-side validation from the SDK. This was a security improvement - bot tokens should never be in client code.

For server-side validation, use [`init-data-rs`](https://crates.io/crates/init-data-rs):

```rust
use init_data_rs::{validate, InitData};

async fn authenticate(init_data_str: &str, bot_token: &str)
    -> Result<InitData, Box<dyn std::error::Error>> {
    let init_data: InitData = validate(init_data_str, bot_token, Some(3600))?;
    Ok(init_data)
}
```

See the [migration guide](https://github.com/RAprogramm/telegram-webapp-sdk/blob/main/CHANGELOG.md#030---2025-11-04) for details.
