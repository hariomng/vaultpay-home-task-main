I did below changes:
contracts/VaultPay.sol — all 4 functions are complete:
    createPayment — escrow tUSD, store payment, emit event
    claimPayment — recipient only
    cancelPayment — payer only after deadline, refund
    getPayment — return payment details


Passing tests:
test/VaultPay.test.ts — 6 tests (all passed)
frontend/src/App.tsx — full UI (wallet, balance, faucet, approve, create/claim/cancel, tx status)

Update addresses in config.ts:
Addresses Updated in frontend/src/config.ts