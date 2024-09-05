## 📋 Description

> The `try...catch` statement is comprised of a `try` block and either a `catch` block, a `finally` block, or both. The code in the `try` block is executed first, and if it throws an exception, the code in the `catch` block will be executed. The code in the `finally` block will always be executed before control flow exits the entire construct.

Source: [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/try...catch)

```javascript
try {
  /* work happens here */
} catch (err) {
     // ^---^ "catch binding" optional since ES2019/Node 10
  /* deal with the error */
} finally {
  /* clean up whether or not there was an error */
}
```

## ✅ Do

### Throw `Error` objects

<details>
<summary>Although <em>anything</em> can be thrown, e.g. <code>throw "oh no!"</code> is legal JS, throwing a proper <code>Error</code> object means the full context can be retained and a proper traceback generated.</summary>

**Don't**:

```javascript
throw "something went wrong";
```

**Do**:

```javascript
throw new Error("something went wrong");
```

</details>

## 🤔 Consider

### Extending `Error`

<details>
<summary>Sometimes we want different things to happen depending on <em>what</em> error occurred. One option for this is creating specific subclasses of <code>Error</code> to represent these states.</summary>

**Do**:

```javascript
// define Error subclass
class MissingResource extends Error {
  constructor(id) {
    super(`Resource not found: ${id}`);
  }
}

// throw the subclass as needed
throw new MissingResource(resourceId);

// handle the subclass explicitly
try {
  // do some stuff
} catch (err) {
  if (err instanceof MissingResource) {
    // handle this specific kind of error
  }
  // handle any other errors
}
```

Example of this pattern in use in the Tech Products Demo app [here](https://github.com/CodeYourFuture/tech-products-demo/blob/206fd0a82d0f27d1cde79aa95c25263b72a23586/server/resources/resourcesController.js#L49-L59).

</details>

### Error codes

<details>
<summary>Another option for discriminating different kinds of error, as used throughout Node.js itself, is to have a specific <code>code</code> property intended for use in code (whereas the <code>message</code> property is intended to be human-readable).</summary>

**Do**:

```javascript
// defined subclass for errors with codes
class CodedError extends Error {
  constructor(code, message) {
    super(message);
    this.code = code;
  }
}

// throw the subclass as needed
throw new CodedError("RESOURCE_MISSING", `Resource not found: ${resourceId}`);

// handle the coded case explicitly
try {
  // do some stuff
} catch (err) {
  if (err.code === "RESOURCE_MISSING") {
    // handle this specific kind of error
  }
  // handle any other errors
}
```

</details>

### Logging errors we can't handle

<details>

<summary>We don't want to leak details of internal issues to end-users of our APIs, but it's still useful for devs to be able to get more data when something goes wrong in production.</summary>

It's common in Express APIs to have a catch-all error handling in the controller, to ensure we send a sensible response to the request in all cases. But we also need to make sure that we'll have enough information when things go wrong, by reviewing the actual logs from the application. That means logging the error before responding, so the details show up in e.g. Papertrail and/or the Kubernetes pod logs.

**Don't**:

```javascript
export const handleRequest = (req, res) => {
  try {
    // ...
  } catch (err) {
    res.status(400).send({ success: false, error: "Something went wrong!" });
  }
};
```


**Do**:

```javascript
export const handleRequest = (req, res) => {
  try {
    // ...
  } catch (err) {
    console.error(err);  // or use a proper logger, if available
    res.status(400).send({ success: false, error: "Something went wrong!" });
  }
};
```

or:

```javascript
export const handleRequest = (req, res, next) => {
  try {
    // ...
  } catch (err) {
    if (/* we can respond here */) {
      // ...
    } else {
      next(err);  // let other middleware handle it
    }
  }
};
```

</details>

## ❌ Don't

### Catch errors we can't handle

<details>
<summary>Sometimes having a <code>try</code> construct at all is unnecessary. Remember that the <em>caller</em> can handle the errors.</summary>

A clear sign of an unnecessary `try` is that the _only_ thing in `catch` is re-throwing the error. In such cases, the `try` can be removed entirely (or the `catch` block can be removed, if `finally` is being used) - it makes it clearer that the code in question will _not_ be attempting to handle any errors and they'll propagate up to the caller.

**Don't**:

```javascript
try {
  // do some things
} catch (err) {
  throw err;  // if this is the _only_ thing here, it's pointless
}
```

**Do**:

```javascript
// do some things
```

or:

```javascript
try {
  // do some things
} catch (err) {
  // do some things with `err`
  throw err;  // optionally re-throw for any case we can't handle
}
```

</details>

### `throw new Error(err)` 

<details>
<summary>Sometimes we can handle <em>some</em> errors, but want to re-throw in other cases. If this is done incorrectly, though, the context of the original problem is lost.</summary>

The first argument to [the `Error` constructor](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error/Error) is the _message_, which should be a string. If an error object is passed instead, it is stringified (e.g. `new Error("oh no!")` -> `"Error: oh no!"`) and all of the context is lost. Instead, if more context is needed, give a proper message and use the _second_ argument to pass a `cause`.

**Don't**:

```javascript
throw new Error(err);
```

**Do**:
```javascript
throw err;  // re-throw with original context
```
or:
```javascript
throw new Error("an additional message", { cause: err });  // add more context
```
or:
```javascript
throw new Error("a separate message");  // explicitly drop original context
throw new Error(err.message);  // drop original context but keep message
```
</details>

## 📚 Resources

- 📖 Error-related ESLint rules:
    - [`no-throw-literal`](https://eslint.org/docs/latest/rules/no-throw-literal)
    - [`no-useless-catch`](https://eslint.org/docs/latest/rules/no-useless-catch)
- 📖 [Node.js errors](https://nodejs.org/docs/latest-v20.x/api/errors.html)