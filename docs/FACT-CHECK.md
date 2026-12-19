# Source archive fact-check

Review of the uploaded `coin-market-cap.zip` package.

## Confirmed package metadata
- Main plugin file: `coin-market-cap/coin-market-cap.php`
- Plugin header name: `Coins MarketCap`
- Version: `5.8.3`
- Author metadata: `Cool Plugins`
- Header license: `GPL2`
- WordPress readme: requires WordPress 6.0, tested up to 7.0, requires PHP 7.2, stable tag 5.8.3.

## API references found
The PHP source contains endpoint references for CoinMarketCap (`pro-api.coinmarketcap.com`), CoinGecko (`api.coingecko.com/api/v3`) and CoinPaprika (`api.coinpaprika.com/v1`).

A search of the uploaded PHP, JS, JSON and text files did not find `coinexchangeprice.com`. The supplied brief's claim that this archive uses that API is therefore not confirmed.

## Coin-count wording
- WordPress readme: top 1000+ coins.
- Changelog: mentions saving top 2500+ coins.
- Main plugin constant: `CMC_LOAD_COINS` is set to 3000.
- Plugin header: says it can create 2000+ coin single pages.

These references do not guarantee a fixed count of 1,700+ on every installation. Actual results depend on provider access, plan, rate limits and settings.

## Distribution and licensing caution
`coin-market-cap/Licensing/README_License.txt` says PHP code and integrated HTML are GPL, while other parts including CSS, images and design are licensed under purchase terms.

The main plugin file also contains a `pre_http_request` filter that returns synthetic successful responses for the vendor licensing endpoint and writes a hard-coded active license state. This appears to bypass the vendor's license validation. Do not publish the supplied archive as-is. Obtain a clean, authorized source package and verify redistribution rights for every component before distributing source.

This is an observation about the archive, not a legal determination.