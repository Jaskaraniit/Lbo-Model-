# Leveraged buyout model

What does an equity investor earn when a company is bought mostly with debt, and can the company really pay that debt back? An Excel model with three cases, built from formulas.

| | Generic | Apple | Financeable |
|---|---|---|---|
| Purchase price | $1,000M | $3,000B | $400M |
| Price / debt, times EBITDA | 25.0x / 15.0x | 23.4x / 11.7x | 10.0x / 5.0x |
| Interest cover in year 1 | 0.8x | 1.7x | 2.5x |
| Can the cash flow pay the planned repayments? | **no** | **no** | yes |
| Return a year, repayments as planned | 4.0% | 10.6% | 15.9% |
| Return a year, debt repaid from cash flow | all equity lost | 2.5% | 18.1% |

**The result.** The first two deals earn their return only on paper: their fixed repayments are larger than what the companies earn. If debt falls only by the cash that is really left over, the generic deal wipes out its owners and Apple returns 2.5% a year. The third case, at ten times EBITDA and half debt, carries itself.

Apple is a thought experiment, far too large for a real buyout.

## Using it

Open [LBO_Model.xlsx](LBO_Model.xlsx). On the sheet Inputs, the yellow cell chooses the case, and every blue number can be changed.

| Sheet | Content |
|---|---|
| Inputs | Assumptions of the three cases, with their origin |
| Sources & Uses | Where the money comes from and goes to |
| Financials | Revenue, EBITDA and cash flow for five years |
| Debt Schedule | Fixed repayment, and repayment from cash flow |
| Exit Analysis | Value at the exit, multiple, rate of return, where the gain comes from |
| Sensitivity | By exit multiple, year of the exit and growth |
| Case Comparison | All three cases, calculated a second time |
| Charts, Checks | Four charts; eleven checks of the model against itself |

## Report

[Lbo_Model.pdf](Lbo_Model.pdf) works through the Apple case on three pages. The [first version](https://github.com/Jaskaraniit/Lbo-Model-/blob/841881e64f7f685042d8db5d012e7a8a0a56a4e6/Lbo_Model.pdf) of June 2025 did not test whether the cash flow can pay the debt, and concluded that the deal gives solid returns. The test changed that conclusion.

## Simplifications

- Interest is charged on the opening debt, which avoids circular formulas.
- The generic case has no tax, capital expenditure or working capital, as in its first version. With them it would look worse.
- Depreciation is set equal to capital expenditure; it only lowers the tax.
- One class of debt, no dividends, no fees at the exit.

An exercise in financial modeling, not investment advice.
