```js
const log = require("./modules/log.js");

// Almost 1:1 in usage with the normal console logging methods
// https://nodejs.org/api/console.html

log.fatal("example");
log.error("example");
log.warn("example");
log.info("example");
log.debug("example");
log.trace("example");
log("example"); // Will have a timestamp like the others but no label

// Strings
log.info("qwerty", "asdf", "123");
log.debug(new String("qwerty"), new String("asdf"), new String("123"));

// Undefined
let example;
log.debug(example);

// Booleans
log.debug(false);
log.debug("Is water wet?", true);
log.debug(new Boolean(true), new Boolean(false));

// Numbers
log.debug(1, 2, 3, 4, 5, 6, 7, 8);
log.debug(new Number(4));

// Errors
// https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error
log.error(new Error("I am Error"));

// Arrays, Objects
log.debug([1, 2, "3", 4]);
log.debug({ question: "Is cereal soup?", answer: "Yes." });

// Etc...
log.debug(new Date);
log.debug(/a-z/);
log.debug(Math);
log.debug(JSON);
```