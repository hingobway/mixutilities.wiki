# MixUtilities Developer Wiki

Welcome to the MixUtilities developer page. Here is a rundown of the codebase organization, which is set up to align with standard Tauri project definitions:

- `src/` contains the Next.js files which run the user interface.
- `src-tauri/` contains all Tauri configuration files, including the Rust booststrapping code.
- `src-cpp/` is the most important directory, containing the entire C++ project.

## Preparing your machine to run MixUtilities

> These instructions are only currently tested on macOS.

> **Last updated**: 2023/05/05. Version numbers may be inaccurate if you are reading this significantly later than the listed date here.

Eventually, this application will be served as a single executable, but for now the application must run in developer mode as two separate applications. This allows for the developer to restart either process separately if major changes are made. Here are the system prerequisites for building the application and running developer tools.

### Applications to install

First, you'll need [Rust](https://www.rust-lang.org/) and the C compiler installed to run the application.

```sh
# ensure you have C development tools installed first
$  xcode-select --install

# then run the rust install shell script
$  curl --proto '=https' --tlsv1.2 https://sh.rustup.rs -sSf | sh
```

You'll also need [pnpm](https://pnpm.io), a Javascript package manager to run the UI portion of the application. There are many ways to accomplish this, but on macOS homebrew is likely the easiest.

```sh
$  brew install pnpm  # install javascript package manager
```

### Installing JS packages

The javascript portion of the application uses a number of _npm packages_ to run, including Tauri itself, as well as Tailwind and Next.js which manage the interface. To install these features, simply enter the root project folder and run:

```sh
$  pnpm install
```

> **Note:** red warnings in pnpm installations generally refer to best-practices warnings, and not actual errors. Don't be too concerned by some "error" messages at the end of pnpm installation.

### Installing C packages

The C application also requires a number of packages to run. The first is [portmidi](https://github.com/PortMidi/portmidi), which on macOS can simply be installed with homebrew:

```sh
$  brew install portmidi
```

MixUtilities also makes use of a few [boost](https://boost.org) utilities. To install boost, follow this link...

[https://www.boost.org/users/download/](https://www.boost.org/users/download/)

...and download the source code.

> MixUtilities has most recently been tested with Boost v1.82.0.

Then, extract the source into a folder and make note of the folder's location. Head to the MixUtilities source and open `src-cpp/Makefile`. There, edit the BOOST_ROOT definition to reflect your boost install location:

```
BOOST_ROOT := /usr/local/boost_1_82_0
```

You're done with installation!

## Building and running MixUtilities

As mentioned earlier, you'll need two terminal windows to start the application. First, build the C++ app:
```sh
$  cd src-cpp/    # ensure you're in the C subdirectory
$  make           # build the ./mxu executable
```

You can then start the app:

```sh
$  ./mxu
```

To build and run the Tauri app, ensure your terminal is in the root project directory and run:
```sh
$  pnpm tauri dev    # start development server
```

This will take a minute or two the first time as Tauri generates the UI binaries. After the first run, the app will start much faster.

Look for a green **connected** message in the bottom-right corner of the UI to indicate that C++ and Tauri are succesfully connected to each other!