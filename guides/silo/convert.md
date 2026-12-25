# Convert in the Silo

Silo Members can participate in peg maintenance by Converting certain Deposited assets to others within the Silo. You can find more information about Conversions [here](../../peg-maintenance/convert.md).

1. Make sure you are on [app.bean.money](https://app.bean.money/) and [connect your wallet](../getting-started/connect-wallet.md).
2. Navigate to the “Silo” page.
3. At the bottom of the page, there is a table showing the various assets on the [Deposit Whitelist](../../farm/silo/#deposit-whitelist).
4. Choose a Deposit that has finished Germination. Available routes depend on [deltaB](../../protocol/glossary.md#deltab), capacity and the [Convert Whitelist](../../peg-maintenance/convert.md#convert-whitelist).
5. Select “Convert” and enter the amount of the Deposited asset you would like to Convert.
6. Below the input box, select the asset to “Convert to”. Available pairs are listed in the [Current Convert Whitelist](../../peg-maintenance/convert.md#convert-whitelist).
7. Review the estimated output, BDV, retained Grown Stalk and change in [Stalk and Seeds](../../farm/silo/#the-stalk-system). A price move before a direct Convert can reduce the BDV and Grown Stalk carried forward. A Pipeline Convert can lose Grown Stalk when moving against peg or exceeding capacity.
8. Review the slippage tolerance in the form. For Pipeline Converts the app also uses it to protect the quoted retained Grown Stalk. Check the [protocol limits](../../peg-maintenance/convert.md#stalk-penalty) separately.
9. Select “Convert”.
10. Confirm the transaction in your wallet and your hardware wallet, if applicable. You should verify that the transaction is interacting with the [correct contract](../../protocol/contracts.md) before signing it.
11. After confirmation, open the destination asset’s “Deposits” table in the Silo. Excess value may appear as a separate Germinating Deposit.
