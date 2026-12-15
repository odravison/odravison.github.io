---
title: 'I got tired of confirming my Netflix Household, so I automated it'
description: 'How I used a Gmail filter, a Cloudflare Email Worker and an AWS Lambda running headless Chromium to confirm Netflix Household emails for me, and what got in the way.'
published: true
tags: [aws-lambda, cloudflare-workers, javascript, automation]
---

Hi there! If you have Netflix on a TV, you may know this one: the TV asks you to update your Netflix Household, Netflix sends you an email, you open it, click on "Yes, this was me", a web page opens, and then you click on another button to confirm. The link expires in 15 minutes, so if you don't see the email in time, you start again.

It's two clicks. Any reasonable person would just click. I wrote a Lambda function.

The code is on my GitHub: [netflix-household-autoconfirm](https://github.com/odravison/netflix-household-autoconfirm). In this article I want to talk about the problems I found on the way, because there were more of them than I expected for two clicks.

### Index

1.  [How it works](#how-it-works)
1.  [Gmail doesn't have a webhook](#gmail-doesnt-have-a-webhook)
1.  [Anyone can send me an email](#anyone-can-send-me-an-email)
1.  [My Netflix speaks Portuguese](#my-netflix-speaks-portuguese)
1.  [Do I really need a browser for this?](#do-i-really-need-a-browser-for-this)
1.  [Chrome doesn't fit](#chrome-doesnt-fit)
1.  [A click is not a confirmation](#a-click-is-not-a-confirmation)
1.  [Before you use it](#before-you-use-it)
1.  [The long story, short](#the-long-story-short)

### How it works

```
Netflix email
  -> Gmail filter (forwards only this email)
  -> Cloudflare Email Worker (posts the raw email)
  -> AWS Lambda (checks it and finds the link)
  -> headless Chromium (opens the page and clicks the button)
```

I had one rule from the beginning: it should cost nothing to run. Keep that in mind, because it explains some of the decisions below.

### Gmail doesn't have a webhook

My first idea was simple: when a specific email arrives, call a URL. Gmail has no such setting, so I looked at the alternatives:

*   **Google Apps Script**, running on a timer and searching my inbox. It's free and easy, but it's polling.
*   **Gmail API with Pub/Sub**. It's a real push, but it needs a Google Cloud project, OAuth, and a `watch` that expires after 7 days, so I would need another job just to keep the first one alive.
*   **A Gmail filter that forwards the email** to an address on a domain of mine, where Cloudflare receives it and runs a Worker.

I went with the last one. It reacts in seconds, which is good when the link dies in 15 minutes, and Cloudflare doesn't charge for Email Routing or for this volume of Worker calls. You do need a domain.

There is a funny chicken-and-egg problem here. Gmail only forwards to an address after you confirm it, and it sends the confirmation to that same address, which in my case was a piece of JavaScript. The way out is to point the address to your own inbox first, confirm it, and only then point it to the Worker.

### Anyone can send me an email

At this point I had an email address and a public Lambda URL that, together, make a browser open a link and click on a button. If you work with backend, you probably didn't like that sentence. Me neither.

The Worker only accepts emails forwarded by my own Gmail account, and it calls the Lambda with a shared secret. The Lambda only opens `https` links on `netflix.com` or its subdomains. But the part I find more interesting is how to know if the email really came from Netflix.

Checking the `From` header isn't enough, since anybody can write whatever they want there. What helps is DMARC. When Cloudflare receives the email, it runs the check and writes the result in an `Authentication-Results` header. So the Lambda reads that:

```js
export function passesNetflixDmarc(authResults) {
  if (!/^mx\.cloudflare\.net\b/i.test(authResults)) return false;
  return /\bdmarc=pass\b[^;]*\bheader\.from=([\w-]+\.)*netflix\.com\b/i.test(authResults);
}
```

There is a detail here: an email can have more than one `Authentication-Results` header, and an attacker can include a fake one saying that everything passed. Each server adds its own header on top, so I only trust the first one, which is the one from Cloudflare. I have a test with a forged email just for this case.

### My Netflix speaks Portuguese

The first version looked for the button by its text, in English. My account is in Portuguese, so the email says "Sim, fui eu" and the page says "Confirmar atualização". I only noticed it when I looked at a real email. The link would still be found, but the code would open the page and stay there looking for a button in the wrong language.

Adding the Portuguese words fixes it, but then I'm one Netflix copy change away from breaking it again. Looking at the real email, the link has a much better identification:

```
/account/update-primary-location?...&lkid=UPDATE_HOUSEHOLD_REQUESTED_OTP_CTA
```

So now the code looks for the path and that `lkid` first, and uses the text only as a fallback. The button on the page is the same story, it has a `data-uia="update-household-confirm-cta"` attribute that doesn't depend on the language.

Portuguese had one more surprise for me: "ç" and "ã" can be stored in two different ways in Unicode, as one character or as a letter plus an accent. They look identical on the screen and they are different strings, so the labels are normalized before comparing them.

### Do I really need a browser for this?

Running an entire Chrome to click on one button bothered me. My plan was to replace it with two HTTP requests: get the page, find what the button calls, and call it myself. It would use much less memory and finish much faster.

To find out, I asked Netflix for a new email, opened the link in a clean browser and looked at the network requests while the button was clicked. There is no form and no link behind it. The click sends a `POST` to a GraphQL endpoint, with signature headers, some encrypted fields, and reCAPTCHA in the same flow.

Could it be reproduced? Maybe, with a lot of reverse engineering of something that was put there precisely so people don't do it. I didn't want to go that way, and it would break on the first change they made. So the browser stayed. It does what I would do: opens the page and clicks on the button.

At least I got something from the investigation, because that's how I found those `data-uia` attributes.

### Chrome doesn't fit

Then came the deploy. With Chromium inside, my zip had 80 MB, and Lambda accepts 50 MB in a direct upload. The usual answer is to upload it to S3 first.

It would cost less than one cent. I know. But I had a rule, and at this point it was personal.

The solution was to use `@sparticuz/chromium-min`, which is the same Chromium package for Lambda without the Chromium. On a cold start the function downloads the browser, around 75 MB, from the GitHub release into `/tmp`, and reuses it while the Lambda is warm:

```js
const browser = await puppeteer.launch({
  args: await puppeteer.defaultArgs({ args: chromium.args, headless: 'shell' }),
  executablePath: await chromium.executablePath(CHROMIUM_PACK_URL),
  headless: 'shell',
  defaultViewport: { width: 1280, height: 900 },
});
```

The libraries went to a Lambda Layer with less than 8 MB, and the three files of code are small enough to paste in the AWS console. The price is a slower cold start, and nobody is waiting for this function with a stopwatch. It also means depending on GitHub being up at that moment, which I can live with.

With 2 GB of memory and around 20 seconds per run, my estimate is that the Lambda free tier covers about 10,000 confirmations per month. I hope to need fewer.

### A click is not a confirmation

My first version clicked on the button, logged that it had clicked, and finished happy. But that only tells me there was a click. Netflix could show an error right after it and my log would look the same.

The page doesn't navigate after the click, it changes the content in place. So now the code waits for the success heading to appear, and logs `success: true` only if it does. If it doesn't, the text of the page goes to the log, so I can see what happened.

I also added a `DRY_RUN` mode, which does everything except the click and tells which button it would press. It's on by default, and you have to turn it off explicitly. For code that presses buttons in my account while I'm not looking, I prefer it that way.

Then I turned it off and let it work for real. A Netflix email arrived, and the Lambda confirmed the household by itself, without me touching anything. Two clicks that I didn't have to make!

### Before you use it

Two things you should know:

1.  **It says yes to everything.** If somebody has access to your account and asks for a household update, this will confirm it without asking you. That email is also a security check, and you are giving it up.
1.  **Netflix may not like it.** The Household is meant for the people who live with you, and automating the confirmation doesn't change that rule. Read their terms and decide for yourself.

### The long story, short

I built it with the help of Claude, which was a good pair to discuss the options and write code with, but the problems were the good old ones: an integration that doesn't exist, input you can't trust, a file that is too big, and a log that says "done" when it isn't.

What I take from it:

*   Look at the real data early. One real email taught me more than all my guesses about it.
*   Identify things by what is stable, like a path or an ID, and leave the text for the fallback.
*   Check the result and not only the action.

Did it take longer than clicking on the button for the next few years? Probably. But I used to take toys apart to see what was inside, and this was the same feeling.

If you want to try it, the [repository](https://github.com/odravison/netflix-household-autoconfirm) has the setup steps for Gmail, Cloudflare and AWS. And if you find a better way of doing it, let me know!
