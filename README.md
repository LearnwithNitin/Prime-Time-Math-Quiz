# Prime Time Quiz

A free practice quiz for **grade 6 math** on factors, multiples and prime numbers. It has 60 multiple-choice questions in three levels, and a short explanation appears after every answer.

![Prime Time Quiz start screen](preview.png)

**▶ Play it:** `https://learnwithnitin.github.io/Prime-Time-Math-Quiz/` *(after you turn on GitHub Pages, as described below)*

## What's covered

| Level | Questions | Topics |
|---|---|---|
| Easy | 20 | Prime and composite numbers, factors, multiples, factor pairs, divisibility rules for 2, 3 and 5, square numbers, simple exponents |
| Medium | 20 | Prime factorization, greatest common factor (GCF), least common multiple (LCM), exponents, counting factors, divisibility by 9, word problems |
| Hard | 20 | Multi-step GCF and LCM problems, the locker problem, twin primes, the distributive property, order of operations, number puzzles |
| All 60 | 60 | Easy, then Medium, then Hard |

## Features

- Instant feedback with a worked explanation for every question
- The order of the questions and answers is shuffled on each try
- A results screen with a score for each level and a list of missed questions to review
- Best scores are remembered on the device, and there's a "Copy my result" button
- Keyboard shortcuts: **1–4** answer a question and **Enter** goes to the next one
- Works on phones, tablets and computers, and follows the device's light or dark mode
- One self-contained file with no sign-up, no tracking and no build step

## Screenshots

| Start | Question | Result |
|---|---|---|
| ![Start screen](screenshots/start.png) | ![A question after answering](screenshots/question.png) | ![Result screen](screenshots/result.png) |

## Publish it with GitHub Pages

1. Create a new repository on GitHub, for example `prime-time-quiz`.
2. Upload every file from this folder (**Add file → Upload files**), keeping the `screenshots` folder.
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, then click **Save**.
4. After a minute or two, the quiz is live at `https://<your-username>.github.io/prime-time-quiz/`.
5. Replace the "Play it" link near the top of this README with your real address.

To try it without publishing, download the files and open `index.html` in any browser.

## Editing the questions

All the questions are in `index.html`, in the `Q` list near the bottom of the file. Each question looks like this:

```js
{q:"What is the GCF of 48 and 72?", o:["24","12","8","144"], e:"48 = 2⁴ × 3 and 72 = 2³ × 3² ..."}
```

- `q` is the question.
- `o` holds the four options. **The first option is always the correct answer.** The quiz shuffles the options on screen.
- `e` is the explanation shown after the student answers.

For exponents, use superscript characters such as ² ³ ⁴ ⁵.

## Files

```
index.html        The whole quiz (HTML, CSS and JavaScript)
favicon.svg       Browser tab icon
preview.png       1200 × 630 image used when the link is shared
screenshots/      Images used in this README
LICENSE           MIT licence
```

## License

[MIT](LICENSE). You're free to use, copy and adapt it for your classes.
