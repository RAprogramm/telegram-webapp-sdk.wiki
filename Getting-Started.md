# Getting Started

This guide will help you create your first Telegram Mini App with `telegram-webapp-sdk`.

## Prerequisites

- Rust 1.90 or later
- A Telegram bot (create one via [@BotFather](https://t.me/BotFather))
- Basic knowledge of Rust and either Yew or Leptos

## Installation

Add the SDK to your `Cargo.toml`:

```toml
[dependencies]
telegram-webapp-sdk = "0.3"
```

### With Yew

```toml
[dependencies]
telegram-webapp-sdk = { version = "0.3", features = ["yew", "macros"] }
yew = "0.21"
```

### With Leptos

```toml
[dependencies]
telegram-webapp-sdk = { version = "0.3", features = ["leptos", "macros"] }
leptos = "0.8"
```

## Your First App (Yew)

Create a minimal Telegram WebApp with Yew:

```rust
use telegram_webapp_sdk::{telegram_app, telegram_page, TelegramWebApp};
use yew::prelude::*;

#[telegram_page(path = "/")]
#[function_component(Home)]
fn home() -> Html {
    let webapp = TelegramWebApp::new();

    // Get user info from Telegram
    if let Some(user) = webapp.init_data_unsafe().user {
        html! {
            <div>
                <h1>{format!("Hello, {}!", user.first_name)}</h1>
                <p>{"Welcome to your first Telegram WebApp!"}</p>
            </div>
        }
    } else {
        html! { <p>{"Loading..."}</p> }
    }
}

#[telegram_app(auto_init)]
#[function_component(App)]
fn app() -> Html {
    telegram_router! {
        "/" => Home,
    }
}

fn main() {
    yew::Renderer::<App>::new().render();
}
```

## Your First App (Leptos)

```rust
use telegram_webapp_sdk::{TelegramWebApp, provide_telegram_context};
use leptos::prelude::*;

#[component]
fn App() -> impl IntoView {
    provide_telegram_context();
    let webapp = TelegramWebApp::new();

    let user_name = move || {
        webapp.init_data_unsafe()
            .user
            .as_ref()
            .map(|u| u.first_name.clone())
            .unwrap_or_else(|| "Guest".to_string())
    };

    view! {
        <div>
            <h1>"Hello, " {user_name}</h1>
            <p>"Welcome to your Telegram WebApp!"</p>
        </div>
    }
}
```

## Build Configuration

### Trunk (Recommended for Yew)

Create `Trunk.toml`:

```toml
[[hooks]]
stage = "build"
command = "sh"
command_arguments = ["-c", "wasm-opt -Oz -o dist/app_bg.wasm dist/app_bg.wasm"]
```

Build and serve:

```bash
trunk serve
```

### For Production

```bash
trunk build --release
```

## Setting Up Your Bot

1. **Create a Web App** in BotFather:
   ```
   /newapp
   ```

2. **Set the Web App URL** to your deployed app (e.g., GitHub Pages, Vercel, or your own server)

3. **Test** by opening your bot and clicking the Web App button

## Environment Variables

For local development, create a `.env` file:

```env
TELEGRAM_BOT_TOKEN=your_bot_token_here
```

> ⚠️ **Never expose bot tokens in client code!** Use server-side validation with [`init-data-rs`](https://crates.io/crates/init-data-rs)

## Testing Locally

### With Mock Environment

```rust
#[cfg(feature = "mock")]
use telegram_webapp_sdk::mock::{init_mock, MockConfig};

#[cfg(feature = "mock")]
init_mock(MockConfig::default());
```

Enable the feature:

```toml
[dependencies]
telegram-webapp-sdk = { version = "0.3", features = ["mock"] }
```

### With ngrok/cloudflared

For testing with real Telegram:

```bash
# Using cloudflared
cloudflared tunnel --url http://localhost:8080

# Or ngrok
ngrok http 8080
```

Then set the HTTPS URL in BotFather.

## Next Steps

- [Common Patterns](Common-Patterns) - Learn typical usage patterns
- [Architecture](Architecture) - Understand how the SDK works
- [Production Best Practices](Production-Best-Practices) - Deploy safely
- [API Documentation](https://docs.rs/telegram-webapp-sdk) - Full API reference

## Troubleshooting

### "Telegram is not defined"

Make sure the Telegram script is loaded in your `index.html`:

```html
<script src="https://telegram.org/js/telegram-web-app.js"></script>
```

### WASM Build Fails

Check your Rust version:

```bash
rustc --version  # Should be 1.90 or later
```

### App Doesn't Initialize

Use `auto_init` attribute:

```rust
#[telegram_app(auto_init)]
```

Or initialize manually:

```rust
use telegram_webapp_sdk::init_sdk;

init_sdk().expect("Failed to initialize SDK");
```
