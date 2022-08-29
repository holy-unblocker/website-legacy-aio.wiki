Deploying Holy Unblocker through a terminal is made easy.

> Don't copy the `$` in any of these commands when pasting in a terminal.

## If you opened this repository in Replit:
- skip the [clone](#clone) step, start at [install](#install).
- use the Replit terminal instead of the console by selecting "Shell" under tools or selecting the "Shell" tab in the Replit terminal.


## Clone

```sh
$ git clone https://github.com/e9x/website-aio.git
$ cd website-aio
```

## Install

Install dependencies. (This will automatically initialize/clone and install submodules)

```sh
$ npm install
```

> This process may take up to 10 minutes.

## Build

Once dependencies are installed, you can run the build script in order to compile the website source code and the Rammerhead client.

```sh
$ npm run build
```

> This process may take up to 10 minutes.

## Start

Once this repository is built, you can select the "Run" button on Replit or run:

```sh
$ npm start
```

Alternatively, run on a port:

```sh
$ PORT=8000 npm start
```
