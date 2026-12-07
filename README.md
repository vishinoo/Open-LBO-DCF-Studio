# Open LBO & DCF Studio

**Drop in a company filing, get an LBO and a DCF you can defend.** The studio
reads a 10-K or annual report, extracts the financials, builds both models, and
then reviews them the way an associate would: key drivers, key risks, and the
diligence questions that would sharpen the numbers.

Runs entirely in the browser. One file, no install, no server.

## What it does

**Filing → financials.** Upload a PDF (parsed with pdf.js) and Gemini extracts
the income statement and balance sheet into editable tables. Change any figure
and re-apply it to both models. Net debt and working capital can be pulled
straight from the balance sheet.

**LBO.** Entry multiple and fees, sources & uses, multiple debt tranches, an
operating and debt schedule with paydown, exit multiple and horizon, and returns
at exit as **IRR and MOIC**, with a sensitivity grid of IRR and MOIC by entry ×
exit multiple.

**DCF.** A multi-year projection with a linear fade from starting to terminal
growth, **WACC**, and terminal value by either Gordon growth or exit multiple,
with a WACC × terminal-assumption sensitivity table.

**Cross-check and review.** An LBO-vs-DCF reconciliation, then an AI "analyst
review" that writes the takeaways, the risks, and the questions a deal team
would ask next.

**Learn as you build.** Hover explanations and formula notes on every block,
e.g. *Debt paydown = beginning debt − mandatory amortisation − optional cash
sweep*, so the model is never a black box.

## Running it

Open `index.html` in a browser. To use filing extraction and the analyst review,
paste a Gemini API key under **Setup**; it is stored in your browser only and sent
nowhere but Google. Everything else works without a key, and **Sample** loads a
worked example.

## Why I built it

I wanted to understand LBOs and DCFs well enough to build one from a blank page,
not just fill in someone else's Excel template. Writing every formula as code,
from sources & uses to the IRR, was the fastest way to find out which parts I
actually understood.
