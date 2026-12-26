# Convert

Conversions within the [Silo](../farm/silo/) between Bean and LP Deposits serve a major role in peg maintenance.

Conversions from one Deposited asset to another are permissioned by a Convert Whitelist. Conversions can be added or removed from the Convert Whitelist via [Beanstalk governance](../governance/proposals.md).

When a Well is above peg ([deltaB](../protocol/glossary.md#deltab) is positive), a Farmer can Convert Deposited Beans into LP tokens. Adding Beans to the Well moves the price down toward peg.

When a Well is below peg (deltaB is negative), a Farmer can Convert Deposited LP tokens into Beans. Removing Beans from the Well moves the price up toward peg. Both directions are subject to [capacity](#convert-capacity) and [limits on retained BDV and Grown Stalk](#stalk-penalty).

[EBIP-26](https://github.com/BeanstalkFarms/Beanstalk/issues/1210) reopened Conversions between [Unripe Beans and Unripe BEAN:wstETH LP](../farm/barn.md#unripe-assets) after the pause under EBIP-25. Farmers can Convert Unripe Beans to Unripe LP above peg and back below peg. The Pump’s capped reserves must agree with the direction, and the Convert must fit within available capacity.

The underlying trade must return at least 99% of its marginal value at **each** of three pre-trade prices. Beanstalk calculates them from the Well’s current reserves and the Pump’s capped and moving-average reserves. Each observation must contain at least 1,000 Beans. A missing price or a failed check causes the Convert to revert. Beanstalk burns input tokens in proportion to backing used, rounded up, and issues output tokens in proportion to backing received, rounded down.

### Convert Whitelist

A Deposit must finish Germination before it can be Converted. The table lists direct routes. See [Generalized Convert](#generalized-convert) for LP-to-LP and other Pipeline routes.

Additional Conversions may be added to the Convert Whitelist via [Beanstalk governance](../governance/beanstalk/). In order for a Conversion to be added to the Convert Whitelist, Beanstalk requires:

1. The From token address;
2. The To token address;
3. Conditions under which the From token can be converted to the To token; and
4. A function that determines the amount of the To token received for a given amount of the From token.

#### Current Convert Whitelist

<table><thead><tr><th width="217.33333333333331">From token</th><th width="219">To token</th><th>Conditions</th></tr></thead><tbody><tr><td>Any token on the Deposit Whitelist*</td><td>The same token as From token</td><td>After Germination</td></tr><tr><td>Unripe token</td><td>Underlying token</td><td>After Germination</td></tr><tr><td>Unripe Bean</td><td>Unripe BEAN:wstETH LP</td><td>deltaB in the BEAN:wstETH Well > 0, subject to the Unripe checks above</td></tr><tr><td>Unripe BEAN:wstETH LP</td><td>Unripe Bean</td><td>deltaB in the BEAN:wstETH Well &#x3C; 0, subject to the Unripe checks above</td></tr><tr><td>Bean</td><td>Whitelisted Well LP token</td><td>deltaB in the given Well > 0 and sufficient capacity</td></tr><tr><td>Whitelisted Well LP token</td><td>Bean</td><td>deltaB in the given Well &#x3C; 0 and sufficient capacity</td></tr></tbody></table>

\*After Germination, a same-token Convert can update recorded BDV when an LP Deposit gains value. Anyone can lower the BDV of a single eligible Deposit through an Anti λ → λ Convert. An Unripe Deposit retains its original Stem, loses Grown Stalk proportionally and can be Enrooted by its holder if its BDV rises later.

#### Performance

Convert functionality was first added in [BIP-7](https://github.com/BeanstalkFarms/Beanstalk-Governance-Proposals/blob/master/bip/bip-07-convert.md), and generalized to support a Convert Whitelist in [BIP-21](https://github.com/BeanstalkFarms/Beanstalk-Governance-Proposals/blob/master/bip/bip-21-replant.md). Since BIP-7 was committed, Conversions by Stalkholders have played a significant role in peg maintenance.

<figure><img src="../.gitbook/assets/convert.png" alt=""><figcaption><p>This screenshot of the Bean price chart is from September 12, 2022. See <a href="https://app.bean.money/#/analytics">app.bean.money</a> for the latest data.</p></figcaption></figure>

### Generalized Convert

[BIP-50](https://bean.money/bip-50) introduced Pipeline Converts. These allow Farmers to move between LP Deposits or Convert against peg. Review the quoted Grown Stalk before confirming.

#### Stalk Penalty

A Pipeline Convert can lose Grown Stalk on the portion that moves against peg or exceeds available capacity. The legacy contract route permits a loss of up to 100% of Grown Stalk. Farmers can specify a smaller maximum loss. The app applies the chosen tolerance to the quoted Grown Stalk retained. A Convert that exceeds its loss limit reverts.

For a direct Ripe Bean-to-LP or LP-to-Bean Convert, Beanstalk compares marginal output immediately before the trade with marginal output at the Pump’s capped reserves. If the shortfall exceeds 1%, the **full shortfall** reduces both input BDV and Grown Stalk carried forward. This comparison excludes the Convert’s own price impact.

A direct Convert can carry forward up to 0.5% above the higher of the retained input’s recorded and current BDV. A Pipeline Convert uses the recorded input BDV as its limit. Excess value goes into a separate Germinating Deposit, subject to rounding. Only eligible value that carries over and stays active keeps its Rain Roots. These protocol limits apply independently of the slippage tolerance in the form.

#### Convert Capacity

Beanstalk tracks movement toward peg in each direction for individual Wells and across Wells. Capacity recovers gradually across blocks as the Pump’s capped reserves reflect price changes. Records older than four hours no longer count. Offsetting movements between Wells count in the same second. Only the unmatched effect persists afterward.

Direct Well Converts, including Unripe routes, revert if a capacity penalty would apply. A Pipeline Convert can proceed with a loss of Grown Stalk within the selected limit. See [EBIP-26, Sections 1–4](https://github.com/BeanstalkFarms/Beanstalk/issues/1210) for the current rules.
