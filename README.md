[Bluesky Posts Search Scraper](https://apify.com/easyapi/bluesky-posts-search-scraper?fpr=data)

# 🔍 Bluesky Post Scraper

This Actor scrapes posts from Bluesky (bsky.app) based on a given keyword search. It utilizes Puppeteer with stealth mode to navigate through search results and extract detailed information about Bluesky posts.

## ✨ Features

- 🔎 Search for Bluesky posts using keywords
- 📝 Extract post content including text, images, and links
- 👤 Collect author information such as name, handle, and avatar
- 📊 Gather engagement metrics (likes, reposts, replies)
- 🌐 Support for multiple languages
- 🔢 Configurable maximum number of results
- 🕵️‍♂️ Uses stealth mode to avoid detection

## 📥 Input

The Actor accepts the following input parameters:

- `keyword` (required): The search term to find posts on Bluesky
- `maxResults` (optional): The maximum number of posts to scrape (default: 100)

## 📤 Output

The Actor outputs a dataset containing the following information for each post:

- 🆔 Post ID
- 👤 Author details (ID, name, username, avatar)
- 📝 Post text content
- 🖼️ Images (if any)
- 🔗 Links (if any)
- 📅 Creation date
- 🌍 Language(s)
- 💬 Reply count
- 🔁 Repost count
- ❤️ Like count
- 🔗 Post URL

## 🚀 Usage

To use this Actor, simply provide a search keyword and optionally set the maximum number of results you want to scrape. The Actor will then navigate through Bluesky's search results, collecting post information until it reaches the specified limit or exhausts all results.

This Actor is perfect for researchers, marketers, or anyone looking to gather information about Bluesky posts based on specific keywords or topics.

## 💡 Use Cases

- 📊 Social Media Analysis: Track discussions and trends on Bluesky
- 🎯 Market Research: Gather insights on product or brand mentions
- 📰 News Monitoring: Keep track of breaking news or specific topics
- 🔬 Academic Research: Collect data for studies on social media behavior

## 🆘 Support

If you encounter any issues or have questions about using this Actor, please don't hesitate to reach out through Apify's support channels.

### Input Example

A full explanation of an input example in JSON.

```
{
  "maxResults": 100,
  "keyword": "blue"
}
```

### Output sample

The results will be wrapped into a dataset which you can always find in the **Storage** tab. Here's an excerpt from the data you'd get if you apply the input parameters above:

And here is the same data but in JSON. You can choose in which format to download your data: JSON, JSONL, Excel spreadsheet, HTML table, CSV, or XML.

```
[
	{
		"id": "bafyreihiv5bg76l6djjkvry5mclpm6jjcfjf3fr7its7oilovdy2bv46i4",
		"authorId": "did:plc:rje4snbb7obj6twr4gji7ssm",
		"authorName": "Foxes In Love",
		"authorUsername": "foxes-in-love.bsky.social",
		"authorAvatar": "https://cdn.bsky.app/img/avatar/plain/did:plc:rje4snbb7obj6twr4gji7ssm/bafkreidlydspwj24b7auarfxxgqcatdfw3ke2d2eocl47v62eve2w7jo2e@jpeg",
		"text": "",
		"images": [
			{
				"thumb": "https://cdn.bsky.app/img/feed_thumbnail/plain/did:plc:rje4snbb7obj6twr4gji7ssm/bafkreia5tw3p5fk3qmnv6avgyza2xeqzcnyaj2552lyyuntfiv6b6ato74@jpeg",
				"fullsize": "https://cdn.bsky.app/img/feed_fullsize/plain/did:plc:rje4snbb7obj6twr4gji7ssm/bafkreia5tw3p5fk3qmnv6avgyza2xeqzcnyaj2552lyyuntfiv6b6ato74@jpeg",
				"alt": "A comic of two foxes, one of whom is blue, the other is green. In this one, Blue turns around to look at Green, who is halting with his tail raised in alarm.\nGreen: Your phone is ringing!\nBlue: No it's not?\n\nBlue pulls back, incredulous, as Green leans in towards him insistently.\nGreen: Yes it is, I can hear it.\nBlue: I don't hear anything.\n\nStill arguing, Blue takes out his phone and looks at it in surprose.\nGreen: Just check anyway, just to be sure.\nBlue: I told you, it isn't - oh, mom is calling!\n\nGreen frowns, sarcastically mimicking Blue's voice as Blue answers the phone.\nGreen: \"Sorry mom, I was too busy telling Green that my phoen isn't ringing.\"\nBlue: Hi mom?",
				"aspectRatio": {
					"height": 1600,
					"width": 1600
				}
			}
		],
		"primaryImage": "https://cdn.bsky.app/img/feed_fullsize/plain/did:plc:rje4snbb7obj6twr4gji7ssm/bafkreia5tw3p5fk3qmnv6avgyza2xeqzcnyaj2552lyyuntfiv6b6ato74@jpeg",
		"createdAt": "2024-10-10T12:22:26.061Z",
		"langs": [
			"en"
		],
		"replyCount": 4,
		"repostCount": 173,
		"likeCount": 1118,
		"url": "https://bsky.app/profile/foxes-in-love.bsky.social/post/3l65tkko77b2i"
	},
	{
		"id": "bafyreifzhk3m3bhb4zpjt6jhzwrfiwnbe5eamtzodxf6t4z36hgp3zmsoy",
		"authorId": "did:plc:5krm4pb5gecb5uawvgr7uxuu",
		"authorName": "90’s anime",
		"authorUsername": "90sanimepics.bsky.social",
		"authorAvatar": "https://cdn.bsky.app/img/avatar/plain/did:plc:5krm4pb5gecb5uawvgr7uxuu/bafkreie6vz5gykxxdf777yiirarw3eyvycbg46to6dknynbxwqrcsl5mfu@jpeg",
		"text": "Anime : Perfect Blue (1997)",
		"images": [
			{
				"thumb": "https://cdn.bsky.app/img/feed_thumbnail/plain/did:plc:5krm4pb5gecb5uawvgr7uxuu/bafkreigd4tnpmoypedhglrvbudgwvsew3rkwqn6b532qxpr67ztgmhqs5m@jpeg",
				"fullsize": "https://cdn.bsky.app/img/feed_fullsize/plain/did:plc:5krm4pb5gecb5uawvgr7uxuu/bafkreigd4tnpmoypedhglrvbudgwvsew3rkwqn6b532qxpr67ztgmhqs5m@jpeg",
				"alt": "",
				"aspectRatio": {
					"height": 640,
					"width": 640
				}
			}
		],
		"primaryImage": "https://cdn.bsky.app/img/feed_fullsize/plain/did:plc:5krm4pb5gecb5uawvgr7uxuu/bafkreigd4tnpmoypedhglrvbudgwvsew3rkwqn6b532qxpr67ztgmhqs5m@jpeg",
		"createdAt": "2024-10-09T07:43:30.824Z",
		"langs": [
			"en"
		],
		"replyCount": 7,
		"repostCount": 41,
		"likeCount": 377,
		"url": "https://bsky.app/profile/90sanimepics.bsky.social/post/3l62toq773b2g"
	},
    ...
]
```

## Related Actors

- 🔍 [Bluesky Posts Search Scraper](https://apify.com/easyapi/bluesky-posts-search-scraper) - Discover trending topics and analyze social media discussions on Bluesky with comprehensive post data extraction.
- 📱 [Twitter/X Video Downloader](https://apify.com/easyapi/twitter-x-video-downloader) - Download high-quality videos from Twitter/X with batch processing capabilities.
- 🔍 [Twitter Lists Search Scraper](https://apify.com/easyapi/twitter-lists-search-scraper) - Find curated Twitter lists by keywords with detailed list information.
- 🔍 [Twitter Top Hashtags Scraper](https://apify.com/easyapi/twitter-top-hashtags-scraper) - Track trending hashtags from 60+ countries worldwide on Twitter.
- 📧 [Twitter Email Scraper](https://apify.com/easyapi/twitter-email-scraper) - Extract email addresses from Twitter profiles matching specific keywords and domains.
- 📱 [Truth Social Scraper](https://apify.com/easyapi/truth-social-scraper) - Extract posts, profiles, and engagement metrics from Truth Social accounts.
- 📱 [Tumblr Posts Scraper](https://apify.com/easyapi/tumblr-posts-scraper) - Scrape blog posts with media content and engagement metrics from Tumblr.
- 🔍 [Tumblr Tags Scraper](https://apify.com/easyapi/tumblr-tags-scraper) - Extract comprehensive tag data and trending posts from Tumblr.
- 🔍 [Reddit Posts Search Scraper](https://apify.com/easyapi/reddit-posts-search-scraper) - Extract Reddit posts with rich metadata and community information.
- 🔍 [Reddit Media Search Scraper](https://apify.com/easyapi/reddit-media-search-scraper) - Extract media posts from Reddit's search results with comprehensive metadata.
- 🔍 [Gab Posts Scraper](https://apify.com/easyapi/gab-posts-scraper) - Extract and analyze posts from Gab.com with comprehensive engagement metrics.
- 📱 [Facebook Post Comments Scraper](https://apify.com/easyapi/facebook-post-comments-scraper) - Extract comments from public Facebook posts with detailed information.
- 📱 [Facebook Group Posts Scraper](https://apify.com/easyapi/facebook-group-posts-scraper) - Scrape posts from public or private Facebook groups with login support.
- 📱 [Instagram Posts Scraper](https://apify.com/easyapi/instagram-posts-scraper) - Extract comprehensive post data from multiple Instagram users.
- 📚 [Medium Posts Search Scraper](https://apify.com/easyapi/medium-posts-search-scraper) - Get detailed article data from Medium's search results with engagement metrics.