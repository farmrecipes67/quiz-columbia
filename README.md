# 🎓 Columbia Insider Quiz

![Columbia Campus](https://drive.google.com/uc?export=view&id=1Mh_iadbkRdpcSNB28etucUzJRNZ2l6wX)

## About This Quiz

Think you know Columbia? This insider quiz tests your knowledge of campus traditions, history, famous alumni, hidden gems, and little-known facts that only true insiders would know.

**10 questions • 5 choices each • How well do you really know Columbia?**

## How to Use

### Questions
Check out [`questions.js`](./questions.js) for the full quiz with all 10 questions and their multiple-choice options.

### Answers
The answer key with explanations is in [`answers.js`](./answers.js) — no peeking until you're done! 👀

## Quick Start

```javascript
const { questions } = require('./questions');
const { answers } = require('./answers');

// Display a question
console.log(questions[0].question);
Object.entries(questions[0].choices).forEach(([key, val]) => {
  console.log(`  ${key}: ${val}`);
});

// Check answer
console.log(`Correct: ${answers[0].correct} - ${answers[0].explanation}`);
```

## Sample Question

> **According to Columbia lore, what happens if you spot the hidden owl on Alma Mater without anyone pointing it out to you?**
> - **A.** You ace all of Lit Hum automatically
> - **B.** You get a free JJ’s Place meal
> - **C.** You become valedictorian
> - **D.** You unlock access to the tunnels
> - **E.** You receive a secret key from Public Safety

<details>
<summary>🔍 Click to reveal answer</summary>

**C** — Campus myth says finding Alma Mater’s hidden owl solo means you’ll be valedictorian (a Barnard variant says you’ll marry a Columbia man).

</details>

## Quiz Topics Covered

- 🏛️ Campus traditions & rituals
- 📜 University history & founding stories
- 🌟 Famous alumni & their connections
- 🗺️ Hidden spots & insider knowledge
- 🎯 Little-known facts & surprising trivia

---

<div align="center">

*Generated with 💜 by [Papersaurus](https://github.com/farmrecipes67) 🦕*

*Quiz content created using AI • Campus image generated with AI*

</div>

<!-- Open Graph Tags for Social Sharing -->
<!-- og:title: Columbia Insider Quiz -->
<!-- og:description: Think you know Columbia? Take this 10-question insider quiz covering campus traditions, history, famous alumni, and little-known facts! -->
<!-- og:image: https://drive.google.com/uc?export=view&id=1Mh_iadbkRdpcSNB28etucUzJRNZ2l6wX -->
<!-- og:type: website -->
