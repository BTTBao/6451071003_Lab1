# Run results

- Titanic: 1,309 rows. Most missing: body 1,188; cabin 1,014; boat 823; home.dest 564; age 263. Traveling alone 790; with family 519. No missing values remain after the notebook's cleanup.
- Bank Marketing: 45,211 rows and 17 fields. Positive subscription `y=yes`: 5,289 (11.70%); after the notebook's replacement of `unknown`, no missing values remain.
- Sensor tracking: 33,340 input rows; 1,918 rows from 2018-01-03 remain after date and missing-value filtering.
- Online Retail / UK: input 541,909 rows. One-hot basket 18,668 invoices by 4,175 products. Apriori and FP-Growth each returned 131 frequent itemsets and 10 rules at 3% support / 50% confidence. Itemset sets matched.
- Online Retail / Germany: 457 invoices x 1,694 products; 59 itemsets and 8 rules at 5% / 50%. France: 392 invoices x 1,562 products; 51 itemsets and 20 rules at 7% / 70%. Apriori and FP-Growth counts matched in both runs.
- Groceries: 9,835 transactions and 169 products. For support 1%, 2%, 4%, 6%, 8%, 10%, both algorithms returned respectively 333, 122, 41, 21, 13, 8 itemsets. Exact processing times are in the executed notebook.
