# News Scraping

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=news-scraping&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=news-scraping&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=news-scraping&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=news-scraping&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

[<img src="https://img.shields.io/static/v1?label=&message=Playwright&color=brightgreen" />](https://github.com/topics/playwright) [<img src="https://img.shields.io/static/v1?label=&message=Proxy&color=important" />](https://github.com/topics/Proxy)

- [What is news scraping?](#what-is-news-scraping)
- [Fetch HTML Page](#fetch-html-page)
- [Parsing HTML](#parsing-html)
- [Extracting Text](#extracting-text)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

This article discusses everything you need to know about news scraping, including the benefits and use cases of news scraping as well as how you can use Python to create an article scraper.

For a detailed explanation, see our [blog post](https://oxylabs.io/blog/news-scraping?utm_source=github&utm_medium=referral&utm_content=news-scraping&groupid=877).



## What is news scraping?

News scraping is the automated collection of public article data — headline, body text,
author, publication date and source — from news sites, so coverage can be analysed as a dataset
instead of read one page at a time.

The mechanics are the same as any web scraping job: fetch the page, parse the markup, extract
the fields you want. This guide does that with `requests` and Beautiful Soup. What makes news
harder at scale is breadth rather than depth — a monitoring job covers many sites, each with its
own markup and its own rate limits — which is where a managed fetching layer such as
[Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=news-scraping&groupid=877) earns its place.

## Fetch HTML Page

```shell
pip3 install requests
```

Create a new Python file and enter the following code:

```python
import requests
response = requests.get(https://quotes.toscrape.com')

print(response.text) # Prints the entire HTML of the webpage.
```

## Parsing HTML

```shell
pip3 install lxml beautifulsoup4
```

```python
from bs4 import BeautifulSoup
response = requests.get('https://quotes.toscrape.com')
soup = BeautifulSoup(response.text, 'lxml')

title = soup.find('title')
```

## Extracting Text

```python
print(title.get_text()) # Prints page title.
```

### Fine Tuning

```python
soup.find('small',itemprop="author")
```

```python
soup.find('small',class_="author")
```

### Extracting Headlines

```python
headlines = soup.find_all(itemprop="text")

for headline in headlines:
    print(headline.get_text())
```



If you wish to find out more about News Scraping, see our [blog post](https://oxylabs.io/blog/news-scraping?utm_source=github&utm_medium=referral&utm_content=news-scraping&groupid=877).

## Practical use cases

| Use case | What you collect |
| --- | --- |
| Media monitoring | Articles mentioning a brand, product or person as they are published |
| Headline tracking | Headlines across outlets for one story, which is how framing differences surface |
| Sentiment analysis | Article text as an input to a model, rather than a summary of it |
| Trend detection | Topic frequency over time across a set of sources |
| Competitive intelligence | Coverage of competitors, their launches and their executives |
| Dataset building | A structured archive of articles with source, timestamp and body text |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=news-scraping&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Is news scraping legal?

Collecting publicly available article data is generally permissible, but article text is usually copyrighted, and republishing it is a different question from analysing it. Check each source's terms and take your own legal advice.

### How do I handle a different news site?

The fetch step is unchanged; only the selectors move. Find the element that holds the headline and the one that holds the body, then adjust the `find` and `find_all` calls below accordingly.

### What about sites that need JavaScript?

`requests` returns only the first response, so a client-side rendered article will come back empty. Use a headless browser, or have [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=news-scraping&groupid=877) render the page and return the finished HTML.

### Can I collect from many sites at once?

Yes, and you should — news monitoring is breadth-first by nature. Send requests concurrently (see [asynchronous web scraping](https://github.com/oxylabs/asynchronous-web-scraping-python)) and route them through rotating proxies so one source's limits do not stall the run.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=news-scraping&groupid=877) — managed fetching and rendering, and its [documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=news-scraping&groupid=877)
- [News scraping](https://oxylabs.io/blog/news-scraping?utm_source=github&utm_medium=referral&utm_content=news-scraping&groupid=877) — the full write-up of this tutorial
- [Google News Scraper](https://github.com/oxylabs/google-news-scraper) — a dedicated endpoint for Google News results
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=news-scraping&groupid=877)
- [Oxylabs documentation](https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=news-scraping&groupid=877)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=news-scraping&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
