This repository contains demo code representing a tiny application based on the [`doix`](https://github.com/do-/node-doix) framework.

Although doing nothing useful, it can be easily extended to make some sense.

This guide shows basic concepts and ways to customize, step by step.

# Setup

## Prerequisites

To run the demo, you will need:
* [`git`](https://git-scm.com/downloads) 1.x+
* [`node.js`](https://nodejs.org/en/download) 18.x+
* [`npm`](https://www.npmjs.com/) access (any household Internet connection should do).

## Installation

* `git clone` the repository;
* run `npm i` in this directory;
* copy [`conf/config.json.orig`](https://github.com/do-/node-doix-template-app/blob/f5f7d0c8ef3e3fe91811ec2ed31a9e9366f37e82/conf/config.json.orig) somewhere (say, `/path/to/your/config.json`);
* edit your local copy, set the `logs` property to an existing writeable directory path.

## Run

`node index.js /path/to/your/config.json`

Now, you read logs, code and further explanations.