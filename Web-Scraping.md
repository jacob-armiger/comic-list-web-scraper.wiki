## Preamble
When I started this project, I thought the web scraping itself would be the hardest part. I discovered that for the scope of my project the scraping would be relatively easy, and it would be a greater challenge to parse the data I scrape after the fact.  

### What is web scraping?
Web scraping is extracting data from a website by parsing through the website's HTML. Web scraping is often associated with a "web crawler" which is a tool that can navigate websites, but we won't be using that for this project.  

### Getting started
From a high level, there's two basic components to web scraping:
1. Downloading the HTML from a URL
2. Parsing that data to get the info you want  

To get the HTML from a website I used a tool called `requests`. This is a simple-to-use HTML library for Python that allows you to make HTML requests in your python code.  
To parse through the data you've pulled you'll need a tool that can read that data and let you interface with it. For this I'm using `Beautiful Soup 4` and `lxml`. These are are both HTML processors, but I'm able to use both of them. `lxml` is much faster at parsing HTML, but harder to interface with. With this line I can use `lxml`'s parser and `bs4`'s commands for a quick and easy-to-use experience:  

`soup = bs4.BeautifulSoup(page.text, 'lxml')`  

This method is a little overkill for the scope of this project but it was interesting to learn.  

### Notes on Web Scraping
Web Scraping can be a quick and easy solution to extract data from a website, but it is also a very volatile method to get that data. Any changes made to the HTML on a website can break your web scraper due to how the HTML is read and processed([XPath](https://www.w3schools.com/xml/xpath_intro.asp)).  

### Further Reading/Documentation
- [Docs: Requests](https://requests.readthedocs.io/en/master/)
- [Docs: Beautiful Soup 4](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)
- [Docs: lxml](https://lxml.de/index.html)
- [General Web Scraping Info](https://www.parsehub.com/blog/what-is-web-scraping/)
- [Requests usage](https://www.pythonforbeginners.com/requests/using-requests-in-python/)