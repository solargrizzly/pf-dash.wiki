Need to determine a way to grab financial institution data for all of my accounts. Obviously want this to be automated.
Options:
* Directly from each financial institution
* * Many institutions (Morgan Stanley, Chase) use Oauth v2.0 for access APIs, but these institutions do not allow for personal use. Need to go through developer account and get approval to use it. From folks who have tried, approval is hard to get if you're not a paying customer. Bummer
* Plaid
* * Plaid has a developer mode, but some major institutions require the Production version in order to access account data.
* * Looks like there may be a path to getting production version for individual personal use, but it requires submitting a questionnaire to the sales team and seems like maybe they don't really care about individual developers. I get it. 
* * Reddit post with details: https://www.reddit.com/r/mintuit/comments/17iq9gx/plaid_api_production_version_for_personal_use/
* Teller
* * Team from the UK that has a similar product to Plaid (at least on the surface). Per CEO on the above reddit post ^, can use free for personal use.

