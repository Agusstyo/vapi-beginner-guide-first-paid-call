# Your First Paid API Call on vAPI

## What is vAPI?

vAPI Network is a marketplace where AI agents and people buy small pieces of data and computing power, one call at a time. Instead of a monthly subscription, you pay a tiny amount of USDC per API call, often less than one cent. A payment system called x402 handles the money automatically, so an agent can find an API, pay for it, and use the result without signing up for anything.

## Before you start

You need the vAPI command-line tool and a wallet holding a little USDC on the Base network. One dollar covers hundreds of test calls, since many APIs cost about $0.001 each. Check your funds first with `vapi balance`.

## Step 1: Find an API

Search the catalog for what you need. For example, `vapi search price` lists APIs that return token prices. Each result shows the price per call and a short description. Pick one whose description and price you understand.

## Step 2: Check the details and price

Inspect the API before paying, using `vapi inspect`. It shows the endpoint, the input it expects, an example request, and the exact price. Read the example carefully: most failed first calls come from wrong input, not failed payment.

## Step 3: Make the paid call

Run `vapi pay` with the API, your input, and a maximum price:

`vapi pay <api> --method POST --body '{"symbol":"BTC"}' --max 0.05`

The tool requests a quote, checks the price against your limit, signs the payment from your wallet, and resends the request with payment attached. The `--max` flag is your safety brake: above your limit, it refuses to pay.

## Step 4: Read the result

Success returns HTTP 200 plus your data, such as a BTC price in dollars. The tool also saves a receipt with the transaction hash, so you can verify settlement on a block explorer. See past calls with `vapi receipts`.

## One tip that saves money

Always set `--max`, and keep it low. A wrong endpoint or repeated retries can quietly spend more than planned; a low cap turns a surprise bill into a simple error. Start at `--max 0.05` or less while learning.

## One common mistake

The most common beginner mistake is paying before reading the example input. With a wrong field name, the API may take payment and return an error or empty data. Avoid it by copying the example from `vapi inspect`, changing only the values, and testing with the cheapest call first.

## You did it

You searched, checked the price, paid a fraction of a cent, and got real data back. That is vAPI in one line: small payments, instant results, a receipt for every call. Next, try a second API, compare prices, and let your agent shop for you.
