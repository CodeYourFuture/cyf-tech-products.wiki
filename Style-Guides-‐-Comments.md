
## 📋 Description

A single line comment starts with `//` and continues until the line ends:
```javascript
// single line comment
```
A multi-line comment starts with `/*` and continues until `*/`:
```javascript
/* multi
line
comment */
```

A crucial thing to remember is that comments are **not executed**, so there's generally nothing (except the developer and reviewer) to check that they're correct. It's very common for comments to become out-of-date with the code they refer to as a result, which is why alternatives (e.g. extracting and naming functions) are often considered preferable.

## ✅ Do

### Use JSDoc

<details>
<summary><a href="https://jsdoc.app/">JSDoc</a> is a structured format for multi-line comments that is recognised by many developer tools (including VS Code). We can provide a description, document parameters, describe the return value, and even add useful context like links to external resources.</summary>

For example, the following JSDoc on a function definition:

```javascript
/**
 * Add a number of days to the supplied date.
 *
 * @param {string | Date} startDate - the date to start from
 * @param {number} days - how many days to add
 * @returns {Date} the new date
 */
export function calculateDate(startDate, days) {
  const deadline = new Date(startDate)
  deadline.setDate(deadline.getDate() + days)
  return deadline
}
```

gets rendered when we mouse-over a call to that function as:

<img width="550" alt="Screenshot 2024-04-06 at 10 46 05" src="https://github.com/CodeYourFuture/cyf-tech-products/assets/785939/ed76918f-087f-47b1-a845-63ac374cb492">

</details>

## 🤔 Consider

### Region comments

<details>
<summary>Sometimes a file gets quite long and we want to split it into logical sections. To make this <em>useful</em>, use comments that enable <a href="https://code.visualstudio.com/docs/editor/codebasics#_folding">folding</a> in the editor.</summary>

As of [VS Code 1.88](https://code.visualstudio.com/updates/v1_88#_minimap-section-headers) region comments get used as headers in the minimap too. 

**Don't**:

```javascript
// steps
router.get('/step/:id?', getStep)
router.post('/step/url', insertUrlToStep)
router.put('/step/url', updateUrl)
router.put('/step/progress', editApplicantProgress)
router.put('/step/progress/image', deleteImageFromApplicantProgress)

// user
router.post('/register', createUserForStudent)
router.put('/user', adminOnly, editUser)

//feedback points
router.post('/feedback-point', createFeedbackPoint)
router.put('/feedback-point', editFeedbackPoint)
```

**Do:**

```javascript
// #region steps

router.get('/step/:id?', getStep)
router.post('/step/url', insertUrlToStep)
router.put('/step/url', updateUrl)
router.put('/step/progress', editApplicantProgress)
router.put('/step/progress/image', deleteImageFromApplicantProgress)

// #endregion

// #region user

router.post('/register', createUserForStudent)
router.put('/user', adminOnly, editUser)

// #endregion

// #region feedback points

router.post('/feedback-point', createFeedbackPoint)
router.put('/feedback-point', editFeedbackPoint)

// #endregion
```
<img width="550" alt="Screenshot 2024-04-06 at 11 19 20" src="https://github.com/CodeYourFuture/cyf-tech-products/assets/785939/0c42f257-7d88-49de-a337-26cce9ddb7fb">

</details>

## ❌ Don't

### Repeat the code

<details>
<summary>A comment that simply says what the code does is generally <strong>not</strong> useful - assume the reader is familiar with the language being used.</summary>

For example, from the [MDN style guide](https://developer.mozilla.org/en-US/docs/MDN/Writing_guidelines/Writing_style_guide/Code_style_guide/JavaScript#comments), contrast the comments that restate _what_ vs. the comment that adds _why_:

**Don't**:

```javascript
let total = 0;

// For loop from 1 to 4
for (let i = 0; i < 4; i++) {
  // Add value to the total
  total += arr[i];
}
```

**Do**:

```javascript
let total = 0;

// Calculate the sum of the four first elements of arr
for (let i = 0; i < 4; i++) {
  total += arr[i];
}
```

</details>

### Comment out code

<details>
<summary>Don't leave unused, commented-out code lying around. Just delete it - if we need it back, we can use the version history we have in git/GitHub to recover it.</summary>

**Don't**:

```diff
- console.log('student Id',params.studentId)
+ // console.log('student Id',params.studentId)
```

**Do**:

```diff
- console.log('student Id',params.studentId)
```

</details>

## 📚 References

- 📺 [DON'T Comment Your Code](https://www.youtube.com/watch?v=uHh26-cHU-k)
