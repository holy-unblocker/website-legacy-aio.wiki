Deploying Holy Unblocker through a terminal is made easy.

## Prerequisites

- NodeJS LTS

website-aio only supports the latest LTS version of NodeJS! You can find scripts for installing LTS versions of NodeJS [here](https://github.com/nodesource/distributions) (Linux). If you're on Windows, see the [official NodeJS website](https://nodejs.org/).

> Don't copy the `$` in any of these commands when pasting in a terminal.

## If you opened this repository in Replit:

- skip the [clone](#clone) step, start at [install](#install)
- use the Replit terminal instead of the console by selecting "Shell" under tools or selecting the "Shell" tab in the Replit terminal

## Clone

```sh
$ git clone https://github.com/holy-unblocker/website-aio.git
> Cloning into website-aio...
$ cd website-aio
```

## Install

```sh
$ npm install
```

> If this takes long, you may attempt to omit dev dependencies:

```sh
$ npm install --omit=dev
```

## Start

Once dependencies are installed, select the "Run" button on Replit or run:

```sh
$ npm start
```

Alternatively, run on a port:

```sh
$ PORT=8000 npm start
```
