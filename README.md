> 📡 **free trading signals — daily picks** · [open →](https://194-242-56-10.sslip.io/m/gh)

# renfort-crypto

A crypto position top-up calculator, **100% local**, in French.

- My average price is €100,000 on BTC: how much should I invest, and at what price, to bring it down to €80,000?
- I have €2,000 to invest: what will my new average price be?
- At what price should I sell to simply break even?
- And most importantly: how does adding to my position change my exposure (capital committed, loss if the price falls further)?

**Use the tool: https://patart50.github.io/renfort-crypto/** (nothing to install; it also works offline once loaded).

## In three steps

1. **Your position**: the currency (euro or USDC), the crypto, the quantity held, your average price (fees included), the current price (entered manually, or "Today's price" via Binance if you allow it), and your fees. The EUR/USDC rate (entered manually, or Binance's EURUSDC spot pair) is used to convert your amounts when you change currency.
2. **Your goal**: "Reach an average price" (the amount to invest and the limit price) or "Invest an amount" (your new average price, and the maximum price to reach a target).
3. **Read the result**: key figures, exposure before and after, a table if the price falls, chart. CSV export, summary to copy, or share link.

The "About and limitations" page (footer link) details the formulas and what the tool does not do.

## Principles

- No data leaves the browser. No account, no server.
- Today's price and the EUR/USDC rate can be fetched from Binance's public API **on explicit request**: the tool downloads the public price list without sending the chosen crypto. Otherwise, enter them manually.
- The share link places the parameters after the "#" in the URL, which is never sent to the server; it reveals your position to anyone who receives it.
- No taxes are calculated: adding to a position is a purchase. For tax matters, see [pmpa-crypto](https://github.com/Patart50/pmpa-crypto).
- A calculation aid, not investment advice. Lowering your average price does not, on its own, change the outcome: it depends on the future price and the quantity held.

## Development

```sh
npm install
npm run dev          # serveur de développement
npm test             # tests
npm run check        # vérification des types
npm run build        # site statique dans dist/
```

Specification: [docs/SPEC.md](docs/SPEC.md) · Decisions: [docs/DECISIONS.md](docs/DECISIONS.md)

## Author and support

Created by Arnaud ([Patart50](https://github.com/Patart50)).

The tool is free, with no ads or account. To support its development:

- [GitHub Sponsors](https://github.com/sponsors/Patart50) (credit card, one-time or monthly);
- Bitcoin, Bitcoin network only: `bc1qd5j0yrrxp6wrk5ds0xne97hdrz5fvxjl8q22p4`
- Ethereum and EVM networks (Arbitrum, Optimism, Base…): `0x7e4b6bad06813506b724b5ea3cc9545a7b97eba4`

The same addresses, with QR codes, are in the tool ("Support the project", in the footer). Check the first and last characters of the pasted address before sending.

## License

[AGPL-3.0](LICENSE).

---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)
