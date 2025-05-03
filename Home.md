This repository contains demo code representing a tiny application based on the [`doix`](https://github.com/do-/node-doix) framework.

Although it does anything useful on its own, it can be easily extended with actual business logic.

This guide shows basic concepts, step by step.

# Setup

## Prerequisites

To run the demo, you will need:
* [`git`](https://git-scm.com/downloads) 1.x+
* [`node.js`](https://nodejs.org/en/download) 18.x+
* the access to [`npm`](https://www.npmjs.com/) (any household Internet connection should do).

## Installation

* `git clone` the repository;
* run `npm i` in this directory;
* copy [`conf/config.json.orig`](https://github.com/do-/node-doix-template-app/blob/f5f7d0c8ef3e3fe91811ec2ed31a9e9366f37e82/conf/config.json.orig) somewhere (say, `/path/to/your/config.json`);
* edit your local copy setting the `logs` to an existing writeable directory path;

## Run

`node index.js /path/to/your/config.json`