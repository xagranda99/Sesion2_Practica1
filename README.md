# Sesion2_Practica1 — Native iOS with Swift & UIKit

![Swift](https://img.shields.io/badge/Swift-100%25-orange) ![iOS](https://img.shields.io/badge/iOS-UIKit-black) ![Xcode](https://img.shields.io/badge/Xcode-Project-blue) ![Status](https://img.shields.io/badge/Status-Portfolio%20Project-success)

> A native iOS project built with **Swift and Xcode**, covering core **UIKit** interface construction and navigation patterns.

## Overview

`Sesion2_Practica1` is a focused iOS practice project that demonstrates how a native Apple-platform app is structured in Xcode: an app entry point, view controllers, interface layout, and screen-to-screen navigation using UIKit conventions. It is kept intentionally small so the fundamentals are easy to read, run, and extend.

## Features

- Native iOS app written in **Swift**
- **UIKit**-based interface and view-controller lifecycle
- Xcode project structure with a dedicated `.xcodeproj`
- Navigation patterns suitable as a foundation for larger UIKit apps
- Clean separation between app code (`Sesion2_Practica1/`) and project configuration

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Swift |
| UI framework | UIKit |
| IDE / build | Xcode |
| Platform | iOS |

## Architecture

```mermaid
flowchart TD
    A[App Launch] --> B[App / Scene Delegate]
    B --> C[Initial View Controller]
    C --> D[UIKit Views & Controls]
    C --> E[Navigation]
    E --> F[Detail / Secondary Screens]
    D --> G[User Interaction]
    G --> C
```

The app follows the classic UIKit model: the system launches the app delegate, a root view controller owns the interface, user events flow back into the view controller, and navigation pushes or presents the next screen.

## Screenshots

> 📸 **Screenshot placeholders** — replace the paths below with real captures in a `docs/screenshots/` folder.

| Home | Navigation | Detail |
|---|---|---|
| `docs/screenshots/home.png` | `docs/screenshots/navigation.png` | `docs/screenshots/detail.png` |
| _Coming soon_ | _Coming soon_ | _Coming soon_ |

## Getting Started

### Prerequisites

- macOS with **Xcode** installed
- An iOS Simulator or a physical iOS device

### Run locally

```bash
git clone https://github.com/xagranda99/Sesion2_Practica1.git
cd Sesion2_Practica1
open Sesion2_Practica1.xcodeproj
```

In Xcode, select a simulator or device and press **⌘R** to build and run.

## Project Structure

```text
Sesion2_Practica1/
├── Sesion2_Practica1.xcodeproj/   # Xcode project configuration
└── Sesion2_Practica1/             # Swift source, assets & interface files
```

## What I Learned

- How Xcode organizes a native iOS target
- The UIKit view-controller lifecycle and event handling
- Building and navigating between screens the Apple-native way

## Roadmap

- [ ] Add real screenshots and a short demo GIF
- [ ] Add unit tests for core logic
- [ ] Explore a SwiftUI version of the same screens

## Author

**Xavier Granda Paz** — [@xagranda99](https://github.com/xagranda99)

## License

Educational / portfolio project. No license file is included; please contact the author before reuse.
