# costboard

A product cost and variance dashboard you can open in a browser with no install, no server and no account. One HTML file, one CSV, nothing else.

![CostBoard dashboard](https://github.com/user-attachments/assets/49047a31-486b-4c22-83fc-baa439727cd6)

Factories and finance teams usually get cost reporting in one of two ways: a spreadsheet nobody else can read, or a BI licence. This is the middle ground. It answers the four questions a cost meeting actually asks:

- what did we spend, against what we planned
- which cost element is driving the gap
- what is the unit cost of each product, against its budget
- where do we land over the months, not just this one

## The data on the page is dummy

Every figure is invented for the demo, and the page says so in the header and the footer. There is no real company, product or cost data anywhere in this repository. The five products, six months and 150 cost lines are generated numbers, built to look like a normal industrial cost sheet: material, labor, overhead, energy and packaging, per product, per month, actual against budget.

`sample-cost-data.csv` is the same data in long form, so you can see the shape you need:

```
month,product,element,units,actual_total,budget_total
2026-07,VB-200,material,2934,280758.07,275763.41
```

## Use it

Open `index.html` in any browser. That is the whole installation. It works offline and from a file on disk.

Filter by month and by product with the two dropdowns. Every card, chart and table row recomputes. The insight line under the element chart names the largest single driver and its share of the net variance.

## Put your own numbers in

Open `index.html`, find the line that starts with `const DATA =` near the bottom, and replace the object with yours. Keep the shape:

```js
const DATA = {
  currency: "EGP",
  note: "Your own data",
  months: ["2026-07", "2026-08"],
  elements: ["material", "labor", "overhead", "energy", "packaging"],
  products: [{"id": "VB-200", "name": "Valve body 2\""}],
  rows: [{"month": "2026-07", "product": "VB-200", "element": "material",
          "units": 2934, "actual": 280758.07, "budget": 275763.41}]
};
```

One row per product, per month, per cost element. `units` is the production quantity for that product in that month, and it is what turns a total into a unit cost. Rename or drop elements if your cost sheet is different: the tables and charts follow the `elements` list.

If your costs live in Excel, a pivot table to this long shape and a CSV export is the fastest route. Then paste the rows in.

## What it does not do

It does not connect to an ERP, it does not store anything, and it does not decide whether a variance is good or bad. It also does not do currency conversion: the numbers are whatever currency you put in, and `currency` only labels them.

## Licence

MIT. See `LICENSE`.
