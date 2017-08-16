# Scrapy & Data Extraction
This documentation mainly covers following information including the popular web crawler tool, [Scrapy](https://docs.scrapy.org/en/latest/intro/overview.html) and data extraction work。

## Introduction to Scrapy
Scrapy is an open source and collaborative framework for extracting the data you need from websites, in a fast, simple, yet extensible way, of course you can turn to the official documentation of Scrapy, nut here I\'d still like to use the Chinese medical website, [寻医问药](http://www.xywy.com/) as instance to lead you go through a simple Scrapy project. Can\'t wait to start? Welcome on board!

The first step is to install Scrapy on your computer, here use `pip` to install Scrapy package.  
`$ pip install scrapy`

Then create a new Scrapy project named `xywy`.  
`$ scrapy startproject xywy`  

Enter the our working directory `xywy`, you shall find a directory structure as follows:  
<pre style="background:#fff;color:#000"><span style="color:#3c4c72;font-weight:700">.</span>
├── scrapy.cfg
├── .scrapy
├   └── httpcache
└── xywy
    ├── __init__.py
    ├── items.py
    ├── middlewares.py
    ├── pipelines.py
    ├── settings.py
    └── spiders
        └── __init__.py
</pre>  

### .scrapy
`.scrapy` folder includes http cahced files like responses and requests.  

### spiders
`spiders` folder contains our web spiders, how to create a spider? don\'t hurry, I\'ll cover it now.  

What we need to do now is to create our first spider, we can name it as `youwenbida` cause we want to crawl the 有问必答 relative text, and we have the [entry website url](http://club.xywy.com/keshi/1.html), use following command to create the first spider!  
`$ scrapy genspider inspection club.xywy.com/keshi/1.html`  

Here `jck.xywy.com/a.html` is the domain name of entry url. Now we write some code into `youwenbida.py`:  

<pre style="background:#fff;color:#000"><span style="color:#06f;font-style:italic"># -*- coding: utf-8 -*-</span>
<span style="color:#0c450d;font-weight:700">import</span> scrapy
<span style="color:#0c450d;font-weight:700">from</span> xywy.items <span style="color:#0c450d;font-weight:700">import</span> <span style="color:#00f;font-weight:700">*</span>
<span style="color:#0c450d;font-weight:700">import</span> chardet


<span style="color:#00f;font-weight:700">class</span> <span style="text-decoration:underline">YouwenbidaSpider</span>(<span style="font-style:italic">scrapy.Spider</span>):
    name <span style="color:#00f;font-weight:700">=</span> <span style="color:#036a07">'youwenbida'</span>
    start_urls <span style="color:#00f;font-weight:700">=</span> [<span style="color:#036a07">'http://club.xywy.com/keshi/1.html'</span>]

    <span style="color:#00f;font-weight:700">def</span> <span style="color:#0000a2;font-weight:700">parse</span>(<span style="font-style:italic">self</span>, <span style="font-style:italic">response</span>):
        <span style="color:#00f;font-weight:700">for</span> url <span style="color:#00f;font-weight:700">in</span> response.selector.xpath(<span style="color:#036a07">'//ul[@class="club_Date clearfix"]/li/a/@href'</span>):
            <span style="color:#00f;font-weight:700">yield</span> response.follow(url.extract(), <span style="color:#318495">self</span>.parse_d1)
        <span style="color:#00f;font-weight:700">for</span> next_page <span style="color:#00f;font-weight:700">in</span> response.selector.xpath(<span style="color:#036a07">'//div[@class="club_page"]/div[@class="subFen"]/a/@href'</span>):
            <span style="color:#00f;font-weight:700">yield</span> response.follow(next_page.extract(), <span style="color:#318495">self</span>.parse)

    <span style="color:#00f;font-weight:700">def</span> <span style="color:#0000a2;font-weight:700">parse_d1</span>(<span style="font-style:italic">self</span>, <span style="font-style:italic">response</span>):
        <span style="color:#00f;font-weight:700">for</span> url <span style="color:#00f;font-weight:700">in</span> response.selector.xpath(<span style="color:#036a07">'//div[@class="club_dic"]/h4/em/a/@href'</span>):
            <span style="color:#00f;font-weight:700">yield</span> response.follow(url.extract(), <span style="color:#318495">self</span>.parse_d2)
        <span style="color:#00f;font-weight:700">for</span> next_page <span style="color:#00f;font-weight:700">in</span> response.selector.xpath(<span style="color:#036a07">'//div[@class="club_page"]/div[@class="subFen"]/a/@href'</span>):
            <span style="color:#00f;font-weight:700">yield</span> response.follow(next_page.extract(), <span style="color:#318495">self</span>.parse_d1)

    <span style="color:#00f;font-weight:700">def</span> <span style="color:#0000a2;font-weight:700">parse_d2</span>(<span style="font-style:italic">self</span>, <span style="font-style:italic">response</span>):
        item <span style="color:#00f;font-weight:700">=</span> XywyItem()
        item[<span style="color:#036a07">'url'</span>] <span style="color:#00f;font-weight:700">=</span> response.url
        item[<span style="color:#036a07">'title'</span>] <span style="color:#00f;font-weight:700">=</span> response.selector.xpath(<span style="color:#036a07">'//h2[@class="fl f16 Uerth2 fn clearfix pl5"]/p[@class="fl dib fb"]/@title'</span>).extract_first()
        encode_type <span style="color:#00f;font-weight:700">=</span> chardet.detect(response.body)
        item[<span style="color:#036a07">'content'</span>] <span style="color:#00f;font-weight:700">=</span> response.body.decode(encode_type[<span style="color:#036a07">'encoding'</span>], <span style="color:#036a07">'ignore'</span>)
        <span style="color:#00f;font-weight:700">yield</span> item

</pre>  
From the above code we can see that we set three fields: `url`, `title`, `content`, these three fields would composite a `Xywyitem()` object whose structure is like a `collections.defaultdict()` object, then after crawling each web page, generated dictionary-like item object will be transferred to `pipeline.py`, there we define how to output the item.
 
 
### items.py
`items.py ` file contains items that are declared using a simple class definition syntax and `Field` objects, here is the code:  
<pre style="background:#fff;color:#000"><span style="color:#0c450d;font-weight:700">import</span> scrapy


<span style="color:#00f;font-weight:700">class</span> <span style="text-decoration:underline">XywyItem</span>(<span style="font-style:italic">scrapy.Item</span>):
    <span style="color:#06f;font-style:italic"># define the fields for your item here like:</span>
    <span style="color:#06f;font-style:italic"># name = scrapy.Field()</span>
    title <span style="color:#00f;font-weight:700">=</span> scrapy.Field()
    url <span style="color:#00f;font-weight:700">=</span> scrapy.Field()
    content <span style="color:#00f;font-weight:700">=</span> scrapy.Field()

</pre>  


### pipeline.py
`pipeline.py` defines the output of each item crawled by spider, you can write the item into file or store in database, you can define your output path using `path` variable, both relative path and absolute path is okay. What\'s more, do remember to point out that using \'utf-8\' encoding way and set `ensure_ascii` to `False` while writing item into file using `json.dumps()`.      
<pre style="background:#fff;color:#000"><span style="color:#06f;font-style:italic"># -*- coding: utf-8 -*-</span>
<span style="color:#0c450d;font-weight:700">import</span> codecs
<span style="color:#0c450d;font-weight:700">import</span> json
<span style="color:#0c450d;font-weight:700">import</span> logging
<span style="color:#06f;font-style:italic"># Define your item pipelines here</span>
<span style="color:#06f;font-style:italic">#</span>
<span style="color:#06f;font-style:italic"># Don't forget to add your pipeline to the ITEM_PIPELINES setting</span>
<span style="color:#00f;font-weight:700">class</span> <span style="text-decoration:underline">XywyPipeline</span>(<span style="font-style:italic"><span style="color:#6d79de;font-weight:700">object</span></span>):
    <span style="color:#00f;font-weight:700">def</span> <span style="color:#0000a2;font-weight:700">process_item</span>(<span style="font-style:italic">self</span>, <span style="font-style:italic">item</span>, <span style="font-style:italic">spider</span>):
        url <span style="color:#00f;font-weight:700">=</span> item[<span style="color:#036a07">'url'</span>]
        name <span style="color:#00f;font-weight:700">=</span> url.split(<span style="color:#036a07">'/'</span>)[<span style="color:#00f;font-weight:700">-</span><span style="color:#0000cd">2</span>] <span style="color:#00f;font-weight:700">+</span> <span style="color:#036a07">'_'</span> <span style="color:#00f;font-weight:700">+</span> url.split(<span style="color:#036a07">'/'</span>)[<span style="color:#00f;font-weight:700">-</span><span style="color:#0000cd">1</span>].split(<span style="color:#036a07">'.'</span>)[<span style="color:#0000cd">0</span>]
        path <span style="color:#00f;font-weight:700">=</span> <span style="color:#036a07">'zhongyao_html/'</span> <span style="color:#00f;font-weight:700">+</span> name <span style="color:#00f;font-weight:700">+</span> <span style="color:#036a07">'.json'</span>
        <span style="color:#00f;font-weight:700">with</span> codecs.open(path, <span style="color:#036a07">'w+'</span>, <span style="font-style:italic">encoding</span><span style="color:#00f;font-weight:700">=</span><span style="color:#036a07">'utf-8'</span>) <span style="color:#00f;font-weight:700">as</span> f:
            f.write(json.dumps(<span style="color:#6d79de;font-weight:700">dict</span>(item), <span style="font-style:italic">ensure_ascii</span><span style="color:#00f;font-weight:700">=</span><span style="color:#585cf6;font-weight:700">False</span>))
            logging.warning(<span style="color:#036a07">'| '</span> <span style="color:#00f;font-weight:700">+</span> name <span style="color:#00f;font-weight:700">+</span> <span style="color:#036a07">' |'</span> <span style="color:#00f;font-weight:700">+</span> <span style="color:#036a07">' has been saved.'</span>)

</pre>  


### setting.py
As for `setting.py`, it defines a bunch of parameters that related to the spider, here we only cover the necessary settings of parameters:  
<pre style="background:#fff;color:#000"><span style="color:#06f;font-style:italic"># Obey robots.txt rules</span>
ROBOTSTXT_OBEY <span style="color:#00f;font-weight:700">=</span> <span style="color:#585cf6;font-weight:700">False</span>

<span style="color:#06f;font-style:italic"># Configure a delay for requests for the same website (default: 0)</span>
DOWNLOAD_DELAY <span style="color:#00f;font-weight:700">=</span> <span style="color:#0000cd">1</span>

<span style="color:#06f;font-style:italic"># Disable cookies (enabled by default)</span>
COOKIES_ENABLED <span style="color:#00f;font-weight:700">=</span> <span style="color:#585cf6;font-weight:700">False</span>

<span style="color:#06f;font-style:italic"># Configure item pipelines</span>
<span style="color:#06f;font-style:italic"># See http://scrapy.readthedocs.org/en/latest/topics/item-pipeline.html</span>
ITEM_PIPELINES <span style="color:#00f;font-weight:700">=</span> {
   <span style="color:#036a07">'xywy.pipelines.XywyPipeline'</span>: <span style="color:#0000cd">300</span>,
}

<span style="color:#06f;font-style:italic"># Enable and configure HTTP caching (disabled by default)</span>
HTTPCACHE_ENABLED <span style="color:#00f;font-weight:700">=</span> <span style="color:#585cf6;font-weight:700">True</span>
HTTPCACHE_EXPIRATION_SECS <span style="color:#00f;font-weight:700">=</span> <span style="color:#0000cd">0</span>
HTTPCACHE_DIR <span style="color:#00f;font-weight:700">=</span> <span style="color:#036a07">'httpcache'</span>
HTTPCACHE_IGNORE_HTTP_CODES <span style="color:#00f;font-weight:700">=</span> []
HTTPCACHE_STORAGE <span style="color:#00f;font-weight:700">=</span> <span style="color:#036a07">'scrapy.extensions.httpcache.FilesystemCacheStorage'</span>

<span style="color:#06f;font-style:italic"># Only logs by logging module would be printed, decline those automatic printing</span>
LOG_LEVEL <span style="color:#00f;font-weight:700">=</span> <span style="color:#036a07">'INFO'</span>

</pre>  

### middlewares.py
`middlewares.py` defines some middlewares for spider and download tools, we can add IP address agent and cookies agent in it, but for the most time when we crawl data, we just use the default middlewares setting, just let it be.  


***
Okay, after setting up above code, we can run our spider!  
`scrapy crawl youwenbida`  
To be more convenient when debugging, it is better to use `logging` module to print necessary information in the terminal.  

Alright, enjoy and have fun with Scrapy!

