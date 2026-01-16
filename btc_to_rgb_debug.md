# btc_to_rgb Playwright failure analysis

## Likely root cause
- `page.waitForResponse` uses Playwright's default timeout of **30s** when no explicit timeout is set. This matches the reported `Timeout 30000ms exceeded` error. The 30s default is Playwright's per-call timeout, not necessarily the test timeout.
- The failure happens **after** `confirmAndWaitSwapResponse` already observed the swap POST (`swapResp.status=200`), and after `uwallet.sendBtc` succeeds. The UI state shows "Swap Request Created" with no evidence of another swap POST. That indicates `waitSwapRequestId` is likely being awaited **after the POST already happened**, so it never sees a new matching response within 30s.
- A tokenTicker mismatch is less likely because the swap request already succeeded earlier; a mismatch would more likely fail consistently at the first swap call.

## Minimal, robust fix
Start the `waitForResponse` **before** the action that triggers the swap POST and reuse the response for the request id, or reuse the earlier swap response if it already captured the POST. Example using `Promise.all`:

```ts
const requestId = await Promise.all([
  waitSwapRequestId(page, tokenTicker),
  confirmAndWaitSwapResponse(page),
]).then(([id]) => id);
```

If the swap POST happens only once (at confirmation time), you can also reuse the response from `confirmAndWaitSwapResponse` instead of waiting for another response after `sendBtc`:

```ts
const swapResp = await confirmAndWaitSwapResponse(page);
const payload = await swapResp.json();
const requestId = payload?.request_id;
if (!requestId) throw new Error('No request_id in swap response');
```

Both approaches ensure the test waits for the response **at the correct time**, avoiding the 30s timeout.
