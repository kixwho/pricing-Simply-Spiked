# Business Problem

Simply Spiked Lemonade variety pack retails for $26.99. During a recent promotion, the price is cut to $23.99. Suppose the demand at one store location was 1000 cases every 2 weeks before the promotion, and assume a unit cost of $17.4 per pack. Estimate the new demand after the price cut and compare the profitability.

# Executive Summary



# Back of the napkin math

First, some quick math to get a rough gauge of how much more we'd have to sell to break even on profitability.

    Profit before promotion = 1000 × ($26.99 - $17.4)
                            = $9590

    Breakeven demand after promotion = 9590 ÷ ($23.99 - $17.4)
                                     = 1455 cases

So we need to sell 455 more cases to break even.

    Implied price elasticity = (Relative change in demand) ÷ (Relative change in price)
                             = (455/1000) ÷ (-3/26.99)
                             ≈ -4.1

-4.1 is highly elastic. For reference, foreign travel generally has a price elasticity of around -4. So right off the bat, breaking even looks like a tall order.

# Pitfalls in Price Elasticity of Demand

Most studies of price elasticities present a static, aggregated average. E.g. foreign travel has a price elasticity of -4! I see two major pitfalls.

First, the average hides the opportunity, and it is misleading to take the average as truism for the product category. Alcohol, for example, has markedly different price elasticities across on- and off-trade, with some categories showing 3X the price sensitivity on-prem! Granularity is another factor. Brand-level demand can be considerably more elastic because consumers can switch brands.

(On-trade alcohol consumption takes place at bars, restaurants, hotels etc. Off-trade includes channels such as liquor store or beer stores.)

Outside of alcohol category, Target's widely-criticized location-based pricing strategy highlights the dynamic nature of consumers' willingness-to-pay for the same product. For this reason, I will use a sensitivity table with a range of price elasticities to model the new demand after Simply Spiked's price cut.

Second, a price elasticity is only valid within a bounded range, elasticity-based price optimization will only be valid when the model is properly constrained. As discussed in my [Quadratic Pricing Model](), the model is only useful when the minimum and maximum prices are realistic and consistent with consumer preferences.

To illustrate this pitfall, I've extrapolated the demand model to find an optimal price without bounds. [The model]() recommends pricing Simply Spiked at $48.15, almost 1.8X its original price!

<img width="160" height="52" alt="image" src="https://github.com/user-attachments/assets/d5801da1-340f-49a3-bfc5-b0b65184ac60" />

# Solution
<img width="644" height="402" alt="image" src="https://github.com/user-attachments/assets/c31979ed-1d01-440a-a90e-1688304ea350" />

<img width="655" height="234" alt="image" src="https://github.com/user-attachments/assets/84e149e8-6f41-4006-8a37-ae6edcdbda68" />

<img width="909" height="549" alt="image" src="https://github.com/user-attachments/assets/50055415-4b89-422f-b50a-56a425ed850d" />

A single elasticity estimate can be misleading if it assumes customer behaviour is homogeneous across channels and purchasing contexts.

A promotion can generate incremental volume without generating incremental contribution, even when the product is already positioned at a relatively high retail price.
