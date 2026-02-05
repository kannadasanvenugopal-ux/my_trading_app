# GitHub Pages OAuth Setup Guide

This guide explains how to set up GitHub Pages for Fyers OAuth callback redirect.

## Why GitHub Pages?

Fyers requires an HTTPS redirect URI for OAuth. GitHub Pages provides free HTTPS hosting.

## Setup Steps

### 1. Push `docs/fyers-callback/` to GitHub

The redirect page is already in `docs/fyers-callback/index.html`. Push your repo to GitHub.

### 2. Enable GitHub Pages

1. Go to your repo on GitHub
2. Settings → Pages
3. Source: **Deploy from a branch**
4. Branch: **main** (or master)
5. Folder: **/docs**
6. Click Save

Your page will be available at:
```
https://YOUR_USERNAME.github.io/my_trading_app/fyers-callback/
```

### 3. Update the App

In `lib/data/remote/fyers/fyers_auth_service.dart`, update line 22:

```dart
static String githubPagesRedirectUri = 'https://YOUR_USERNAME.github.io/my_trading_app/fyers-callback/';
```

Replace `YOUR_USERNAME` with your actual GitHub username.

### 4. Register in Fyers Dashboard

1. Go to [Fyers API Dashboard](https://myapi.fyers.in/dashboard)
2. Select your app
3. Add the redirect URI: `https://YOUR_USERNAME.github.io/my_trading_app/fyers-callback/`
4. Save

### 5. Test the Flow

1. Run the app
2. Go to login screen
3. Enter App ID and Secret Key
4. Click "Login with Fyers"
5. Complete Fyers login
6. You'll be redirected to GitHub Pages → then to the app

## How It Works

```
User clicks "Login" 
    → Browser opens Fyers login
    → User logs in
    → Fyers redirects to: https://username.github.io/.../fyers-callback/?auth_code=XXX
    → GitHub Pages JavaScript captures auth_code
    → Redirects to: mytradingapp://fyers/callback?auth_code=XXX
    → App receives callback and exchanges for token
```

## Troubleshooting

- **Page not found**: Wait a few minutes after enabling GitHub Pages
- **App not opening**: Make sure the app is installed and deep links are configured
- **Auth code error**: Check that redirect URI matches exactly in Fyers dashboard
