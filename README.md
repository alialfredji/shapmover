# shapmover

A small Node.js command-line exercise: build a table, place a point on it and move it around with commands.

## Quick start

No dependencies to install.

```sh
git clone https://github.com/alialfredji/shapmover.git
cd shapmover
npm start
```

## Usage

The program asks three things in order:

1. Table size as `x, y`.
2. Start position as `x, y`.
3. Moves, as comma separated numbers:
   - `0` quit
   - `1` forward
   - `2` backward
   - `3` rotate 90
   - `4` rotate -90

After each list of moves it prints the current position.
All inputs are comma separated whole numbers from 0 to 255.
Type `--help` or `-h` to see the commands.

`npm run start:dev` restarts on file changes, but needs `nodemon` installed globally.

Status: experiment from 2019, not maintained.
