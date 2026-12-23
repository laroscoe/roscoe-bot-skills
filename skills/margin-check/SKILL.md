---
name: margin-check
description: Use when checking whether a print-on-demand product, size, price change, discount, bundle, or new blank meets the contribution margin floor. Computes contribution per size from price, POD cost, and payment fees, reads numbers from the store's standing-numbers file, flags anything under the floor, and never invents a cost. Read-only.
---

# Margin check

## Formula and rules
- **Contribution = price − POD base cost − payment fee % × price − fixed payment fee.**
  Example with common card-processor rates (2.9% + $0.30): contribution = price − POD cost − 2.9% × price − $0.30. Use the store's actual fee rates.
- Shipping: if the customer pays shipping at checkout, shipping is not subtracted. If the store pays or subsidizes shipping, subtract the store's shipping cost per item and say so.
- **Contribution % = contribution ÷ price charged.**
- **Floor:** use the contribution floor in the store's standing-numbers file. If none is set, ask the owner. Example only: a 30% floor.
- **Accepted exceptions:** if the standing-numbers file records an accepted exception (a size or product allowed under the floor), apply it only under the conditions recorded there. A discount or cost change removes it unless the record says otherwise.
- **Discounts are proposals.** A discount check shows the margin effect for the owner to approve. It is not an approval, and no discount goes live without the owner's sign-off.
- **Never invent a cost.** If a cost is not in the standing-numbers file and not supplied with a source, say the cost is unknown and that it must be checked in the print provider's dashboard or price list. Don't estimate or borrow a cost from another product.

## Steps
1. **Read the store's standing-numbers file** for the product's prices, POD costs, payment fees, floor, and accepted exceptions. Note the source and date on each figure. If the file flags a figure as unconfirmed or disputed, carry that note into the result.
2. **Pick costs.** Use the standing cost. If someone supplies a different cost, show both and report the difference to the owner instead of choosing one.
3. **Compute per size.** For each size: price charged = list price × (1 − discount). Payment fee = fee % × price charged + fixed fee. Contribution = price charged − POD cost − payment fee. Contribution % = contribution ÷ price charged.
4. **Show per-size math:** list price, price charged, POD cost, payment fee, contribution $, contribution %, and floor status.
5. **Flag** every size under the floor, except a recorded accepted exception under its recorded conditions. For each flag, give the price that would reach the floor:
   price = (POD cost + fixed fee + store-paid shipping) ÷ (1 − fee % − floor).
   Example: with a 2.9% fee, $0.30 fixed fee, 30% floor, and no store-paid shipping, price = (cost + $0.30) ÷ (1 − 0.029 − 0.30).
6. **Report** to the owner with the table, flags, sources, and "Discounts need the owner's sign-off." Don't change prices, discounts, or the store.

## Worked example (fictional numbers)
Floor 30%. Fee 2.9% + $0.30. Tee, list price $25.00, POD cost $15.60.
- Payment fee = 0.029 × 25.00 + 0.30 = $1.03
- Contribution = 25.00 − 15.60 − 1.03 = $8.38 → 33.5%. Above floor.
- Same tee at 10% off: price charged $22.50. Fee = $0.95. Contribution = 22.50 − 15.60 − 0.95 = $5.95 → 26.4%. Under floor.
- Price needed for 30%: (15.60 + 0.30) ÷ 0.671 = $23.70.

## Output
```
### Margin check: <product> (<date>)
Sources: <prices source/date>; <costs source/date>; floor <n>% (<source>)
| Size | List price | Price charged | POD cost | Payment fee | Contribution $ | Contribution % | Floor |
| ... | | | | | | | Pass / Under / Unknown |
Flags: <sizes under the floor and the price needed, or none>
Discounts need the owner's sign-off.
```

## Notes
- Multi-item orders pay the fixed fee once, so per-order contribution is slightly better than the per-item figure. Report per item unless asked.
- Expected returns are not in this formula. If a return allowance is needed, ask the owner for the figure.
- Marketplaces such as Etsy or Amazon charge different fee structures. Use that channel's actual fees and state which channel the check covers.
