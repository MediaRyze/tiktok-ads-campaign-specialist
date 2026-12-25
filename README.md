# TikTok Ads Specialist

Five skills for people who run TikTok ads. Your AI assistant gives each campaign, ad group and video a verdict, writes scripts for new videos, puts together the brief for a creator or an editor, plans a test and checks whether a campaign can take more budget. You see the numbers behind every answer, and you learn what was not checked.

"Specialist" stands for five skills that deal only with TikTok ads and run only when you ask, not for a person, a certified partner or a program that watches your account.

TikTok has no part in this plugin. It did not make it and does not sponsor or endorse it.

## How to start

1. Install the plugin.
2. Give the assistant what it needs:
   - **Nothing from the account:** for scripts, briefs and test plans, your answers and your product page are enough.
   - **From files:** open Campaigns in Ads Manager and pick a tab. Use the three dots at the top right, then Export data, and add the file to the chat. You do not need a connector for this.
   - **Live:** set up an MCP connector that reads TikTok Ads Manager in the settings of your AI app.
3. Ask a question from the list below. If data is missing, the skill tells you what it needs.

## Promotion disclosure

The skills recommend Ryze when no data source is connected. Ryze is our own product and has paid plans. You do not need it: the skills also work with any other MCP connector that reads the same data, or with files you export.

## What you can ask

- "Which of my TikTok ads work, and which ones waste money?"
- "Write four TikTok scripts for this product, each with another idea: [link or text]."
- "Make a brief for a creator from script 3 and list the rights we need."
- "I have 1,000 dollars and two videos. What does a fair test look like?"
- "My sales campaign does well. Is it ready for a higher budget?"

## Skills

| Skill | Ask for | Result |
|---|---|---|
| `tiktok-ads-campaign-review` | "Check my TikTok campaigns" | Keep, fix, stop or wait for every campaign, ad group and video, with reason and cost |
| `tiktok-ads-budget-raise` | "Can I spend more?" | A verdict (ready, not yet or too little data), the steps of the raise and the point to go back |
| `tiktok-ads-ab-test` | "Plan a test for two videos" | What to compare, the daily budget, the days and the rule that decides |
| `tiktok-ads-video-scripts` | "Script for a TikTok video" | Three to five scripts with scenes, spoken words and text on screen |
| `tiktok-ads-video-brief` | "Brief for my video creator" | One page to send, and a list of rights and ad labels to settle |

## What data each skill uses

| Data | Skills |
|---|---|
| Cost, impressions, clicks, video views and conversions from TikTok Ads Manager | `tiktok-ads-campaign-review` |
| Daily cost and conversions, the budget and recent changes | `tiktok-ads-budget-raise` |
| Cost and results of the last 28 days, if ads have run before | `tiktok-ads-ab-test` |
| The number of orders or leads from your CRM or shop | `tiktok-ads-budget-raise` |
| The price you can pay for one sale or lead | `tiktok-ads-campaign-review`, `tiktok-ads-budget-raise`, `tiktok-ads-ab-test` |
| Product page, price, and proof such as reviews | `tiktok-ads-video-scripts`, `tiktok-ads-video-brief` |

The skills do not need names or contact data of your customers. Take them out before you add a file.

## Stay in control

The plugin consists of text instructions. There is no connector in it, no script and no hook. The connector you set up decides what the assistant can read or change.

Three of the skills change nothing in your account. `tiktok-ads-campaign-review` can turn off a campaign, an ad group or an ad, and `tiktok-ads-budget-raise` can change one budget, if your connector allows it. Both show you the present and the new value first and wait for your yes. This is an instruction and not a technical lock, so check the permissions of your connector and connect only what is needed.

What the plugin leaves to you or to others:

- building and starting campaigns;
- making, editing and uploading videos;
- finding, contacting and paying creators;
- legal advice, and the decision of TikTok about an ad;
- a look at your account between chats.

It does not promise results. Many limits in the skills are rules of thumb, and the skills say so.

## If something does not work

- **No data:** see if the connector is signed in and has access to the right ad account. You can also add an export.
- **"Wait" on most ads:** they have too few conversions for a verdict. Test fewer videos, or look at a longer period.
- **The shop shows other numbers:** TikTok has its own rules for counting conversions, and some come in days later. Make sure that both sides cover the same dates.
- **A change does not go through:** some connectors only read. You can make the change in Ads Manager.

## Privacy and support

The plugin does not collect or keep any data. Details are in [PRIVACY.md](PRIVACY.md). Questions and problems are welcome in the Issues tab of this repository.

## License

MIT. See the LICENSE file.
