# Birthday Paradox Calculator

[Open the live calculator](https://kennethajensen.github.io/birthday-paradox/)

An interactive calculator that explores how likely people in a group are to share a birthday. It extends the classic birthday paradox beyond pairs to show the probability that at least three or four people share the same birthday, and how those probabilities change as the group grows.

## How this project started

This project was initiated by a question in the CARA Racing Team chat after three of our runners had their birthday on December 14. That shared birthday prompted curiosity about how likely a coincidence like this is, leading to a calculator for exploring shared birthdays in groups of different sizes.

## What you can explore

- Choose a group size from 2 to 300 people using a slider or number input.
- Compare the probabilities that at least two, three, or four people share a birthday.
- See all three probability curves on an interactive chart.
- View the number of possible pairs, triplets, and quadruplets in the group.
- Reset the calculator to its default of 73 people.

## Running the calculator

Open [index.html](index.html) in a web browser. The calculator is a standalone HTML file with embedded CSS and JavaScript; no installation, build step, or server is required. All calculations run locally in the browser.

## Embedding in a Hostinger page

1. Open [hostinger-embed.html](hostinger-embed.html) and copy its entire contents.
2. In the Hostinger Website Builder, add an **Embed code** element to the page and paste the snippet into it.
3. Give the embed element enough vertical space for the calculator (start with 1,300 pixels), then preview and publish the page. Check the published page on desktop and mobile; Hostinger's surrounding element may need its height adjusted even though the inner calculator resizes automatically.

The snippet fetches `index.html` directly from this repository's `main` branch on GitHub and runs it inside an isolated iframe. Updates pushed to `main` appear on subsequent page loads once GitHub's cache refreshes, without replacing the snippet in Hostinger. A loading message is shown while fetching; if fetching fails, a message asks visitors to refresh the page. JavaScript must be enabled.

## How the calculations work

For pairs, the calculator finds the probability that everyone has a different birthday and subtracts it from one. For triples and quadruples, it tracks the probabilities of birthday arrangements as each person joins the group, excluding arrangements that reach the matching-group size being measured. Subtracting the remaining probability from one gives the probability of at least one qualifying birthday match.

The model assumes 365 equally likely birthdays and independent individuals, and excludes leap days. Each result includes larger matching groups: for example, four people sharing a birthday also count toward the probability of at least three sharing one.

The probabilities apply to a shared birthday on **any day of the year**, rather than specifically December 14. Real birthdays are not distributed perfectly evenly, so these results describe an idealized model.
