`var out = process.stdout;`
`var numOfLinesToClear = 0;`
`out.write("1\n");   // prints `1` and new line`
`++numOfLinesToClear;`
`out.write("2\n");`
`out.write("2\n");`
`out.write("2\n");`
`out.write("2\n");`
`++numOfLinesToClear;`
`process.stdout.moveCursor(0,-numOfLinesToClear); //move the cursor to first line`
`setTimeout(function () {`
    `process.stdout.clearLine();`
    `out.cursorTo(0);            // moves the cursor at the beginning of line`
    `out.write("3");             // prints `3``
    `out.write("\n4");           // prints new line and `4``
    `console.log();`
`}, 1000);`