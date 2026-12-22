# Pasar Ikan

A marketplace app that lets Indonesian fishermen list their catch and lets buyers find it and call the seller directly. When a seller adds a photo, an on-device image model recognises the fish and fills in its type.

*Pasar ikan* means "fish market" in Indonesian.

![Kotlin](https://img.shields.io/badge/Kotlin-Android-7F52FF?logo=kotlin&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth%20%C2%B7%20Realtime%20DB%20%C2%B7%20Storage-FFCA28?logo=firebase&logoColor=black)
![Min SDK](https://img.shields.io/badge/min%20SDK-23-brightgreen)

<!-- Screenshots: add 2 or 3 phone screenshots here (home, item detail, add item with the fish label). -->

## Features

- **Sign in and seller profiles:** email and password sign-in with Firebase Auth; sellers complete a profile with phone number, shop address and photo before they can list.
- **List your catch:** take a photo or pick one from the gallery, then add price and details. Photos go to Firebase Storage and listings to the Realtime Database.
- **Fish recognition on the device:** a Firebase ML Kit AutoML Vision Edge model (`app/src/main/assets/automl/`) labels the photo as salmon, tuna, sarden (sardine) or kakap (snapper), with no network call needed.
- **Browse and search:** a home screen with an image slider, "show all" lists and keyword search.
- **Contact the seller:** one tap opens the phone dialer with the seller's number.
- **Manage your shop:** the Toko (shop) tab lists your own items so you can edit them.

## How it works

```
Seller photo ──▶ ImageClassifier (ML Kit AutoML, on-device TFLite) ──▶ "Ikan tuna"
     │
     ▼
Firebase Storage (images)   Firebase Realtime Database (users/, items/)
     ▲                                   ▲
     └────────── Buyer app: browse, search, item detail, call seller
```

| Package | What's in it |
| --- | --- |
| `activity/` | Screens: splash, login/register, item input, edit, detail, show all, profile |
| `fragment/` | Home, Toko (shop) and Account tabs |
| `adapter/` | RecyclerView adapters and the image slider |
| `classifier/` | `ImageClassifier`, a wrapper around the AutoML image labeler (adapted from Google's sample, Apache 2.0) |
| `models/` | `User`, `Item` and `Image` data classes |

## Tech stack

Kotlin · Android Views with Navigation Component · Firebase Auth, Realtime Database and Storage · Firebase ML Kit AutoML Vision Edge · Glide · AutoImageSlider

## Running it

1. Open the project in Android Studio.
2. Create your own Firebase project, add an Android app with the package `id.co.personal.pasarikan`, and replace `app/google-services.json` with yours.
3. Turn on Email sign-in, the Realtime Database and Storage in the Firebase console.
4. Run on a device or emulator with API 23 or newer.

## Status

Built in August 2020 (51 commits, feature work merged through pull requests). It targets SDK 29 and isn't maintained, so expect to update Gradle and the Firebase libraries before it builds on a current Android Studio. Firebase ML Kit for Firebase has since moved to the standalone ML Kit SDK.
