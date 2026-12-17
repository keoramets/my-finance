# FinanceFlow

[View live site](https://keoramets.github.io/my-finance/) · [Portfolio](https://keoramets.github.io/julius-portfolio-website/)

A browser-based finance dashboard that brings account balances, monthly income and expenses together in a net worth overview.

[![FinanceFlow homepage](https://raw.githubusercontent.com/keoramets/julius-portfolio-website/bf85e342d9e8867324977ae8ba4236f391b25b3c/docs/previews/my-finance.jpg)](https://keoramets.github.io/my-finance/)

## Try it

Add a fictional account and a sample expense. Mark the expense as paid, return to the dashboard and refresh to see which values persist. Use sample data only.

## Implementation

JavaScript updates the dashboard and saves entries in this browser’s local storage. Clearing site data removes saved entries. [index.html](index.html) contains the interface and logic, with Tailwind CSS loaded from a CDN.

## Run locally

From the repository root, run `python -m http.server 8000` with Python 3 and open [localhost:8000](http://localhost:8000/).
