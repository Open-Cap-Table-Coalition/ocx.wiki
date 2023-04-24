## No support for mixed currency

The OCF schema supports mixed currency -- meaning, every Monetary amount in a set of OCF files is an amount paired with a currency code. This was an intentional choice to be as communicative and flexible as possible.

The OCX reference spreadsheet seems to imply support for a single currency, as it only includes USD ($) amounts. There is nothing in the spreadsheet to support currency conversion.

For now, OCF-to-OCX conversion will not support mixed currency. Monetary amounts will be ignored if unused, but if the software encounters two Monetary amounts that must be displayed with different currency, it will produce an error.

### Future considerations for addressing

#### Create another tool for converting currency prior to OCX generation

In the spirit of small re-usable components, a separate tool in the pipeline could process OCF packages (or streams of OCF objects) prior to running OCF-to-OCX conversion. That tool / library could accept a set of currency exchange rates, and generate output with all Monetary amounts normalized on a single currency. One can imagine this being useful elsewhere in the OCT tooling ecosystem.

#### Support currency conversion tables within OCX

One can also imagine a currency exchange rate table nested on the "Context" tab of the OCX file itself. This would be more dynamic than the prior solution, as the user of the spreadsheet could adjust the conversion rates in-place as conversion rates change.

