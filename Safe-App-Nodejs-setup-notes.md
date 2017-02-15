This page contains nodes from my experience getting the [safe_app_nodejs](https://github.com/maidsafe/safe_app_nodejs) repo to build.

## Getting the repo

The repo contains sub modules, so you have to do a recursive clone.

    git clone --recursive git@github.com:maidsafe/safe_app_nodejs.git

## Dependencies

The repo depends on Rust 1.15.1 and the LTS version of node. You can get them however you want. I used nix, but you could just as easily use rustup for rust and nvm for node.

## Building

At the top level you just: `npm install`.

