This page is introduction and documentation of the crawled websites and extracted data. During 7 weeks I crawled more than 7 big medical websites such as [msdmanuals](https://www.msdmanuals.com/zh/%E4%B8%93%E4%B8%9A),  [寻医问药](http://www.xywy.com/) and so on, acquired more than 20 GB\'s data including 400,000 question-answer pairs and 50,000 medical knowledge items. Here let me lead you to go through this sweaty data extraction road.  
 
## Crawled Website  

* [默沙东医疗手册](https://www.msdmanuals.com/zh/%E4%B8%93%E4%B8%9A)
* [寻医问药](http://www.xywy.com/)
* [A+医学百科](http://www.a-hospital.com/)
* [艾兰伯曼](http://www.alabmed.com)
* [好大夫在线](http://www.haodf.com/)
* [久久问医](http://ask.9939.com/)
* [飞华健康网](http://www.fh21.com.cn/)  

## The path of Data  

The data is on the `jinliang@10.96.97.197:/data/jinilang`, see the directory tree:  
<pre style="background:#fff;color:#000">.
jinilang
├── a_hospital
│   ├── jiancha
│   └── zhengzhuang
├── alabmed
│   ├── jianyan
│   └── linchuangjianyan
├── ask99
│   └── expert_qa
├── fh21
│   └── jiancha
├── haodf
│   ├── expert_answer
│   └── jibing
├── msdmanuals
│   └── msdmanuals_knowledge
└── xywy
    ├── xywy_drug
    ├── xywy_jiancha
    ├── xywy_jibing
    ├── xywy_muying
    ├── xywy_shoushu
    └── xywy_youwenbida

</pre>  

### A+医学百科 `a_hospital`  

主要爬取了检查类项目和[症状类项目](http://www.a-hospital.com/w/%E7%97%87%E7%8A%B6%E6%9D%A1%E7%9B%AE%E7%B4%A2%E5%BC%95-A)。
<pre style="background:#fff;color:#000">
a_hospital
├── jiancha //A+医学百科检查类项目
│   ├── inspection_html //未解析的原数据
│   └── inspection_related_html //已解析的数据
└── zhengzhuang //A+医学百科症状类项目
    └── zhengzhuang_html //未解析的原数据
</pre>  

在`jiancha`文件夹下， 有`jiancha`和`zhengzhuang`两个文件夹， `jiancha`是用于Randy的化验单项目， 里面全是HTML未解析文件， 分别是检查类项目（`inspection_html`）和检查有关指标（`inspection_related_html`）。  
在`zhengzhuang`文件夹下， 是所有关于症状的HTML未解析文件（`zhengzhuang_html`），鉴于`a_hospital`这个网站封禁IP比较敏感， 所以未有更多爬取信息。  

### 艾兰伯曼 `alabmed`  
主要爬取类艾兰伯曼的[检验类项目](http://www.alabmed.com/list-18-1.html)和[临床指标含义](http://www.alabmed.com/list-19-1.html)。
<pre style="background:#fff;color:#000">
alabmed
├── jianyan //艾兰伯曼检验类项目
│   ├── jianyan_data //已解析的数据
│   └── jianyan_html //未解析的原数据
└── linchuangjianyan //艾兰伯曼检验类临床指标含义
    └── linchuangjianyan_html //未解析数据

</pre>  

### 久久问医 `ask_99`  
主要爬取久久问医的[名医问答](http://ask.9939.com/)信息。 

<pre style="background:#fff;color:#000">ask_99
└── expert_qa //久久问医名医问答对
    ├── expert_qa_data //已解析的数据
    ├── expert_qa_html //未解析的原数据
    └── extract_qa.py //解析Python脚本文件

</pre>  

### 飞华健康网 `fh21`  

飞华健康网主要爬取了[检查类信息](http://hyk.fh21.com.cn/hyc-2013-1.html)
<pre style="background:#fff;color:#000">fh21
└── jiancha //飞华健康网检查类
    ├── jiancha_data //已解析的数据
    └── jiancha_html //未解析的原数据

</pre>  

### 好大夫在线 `haodf`  

好大夫在线主要爬取了[好大夫在线专家问答](http://www.haodf.com/thesis/showtaglist?searchType=tagId&searchParam=4&status=1&page=1)和[好大夫在线疾病类介绍](http://www.haodf.com/jibing/list.htm)
<pre style="background:#fff;color:#000">haodf
├── expert_answer //好大夫在线专家问答
│   ├── expert_answer_data //已解析的数据
│   ├── expert_answer_html //未解析的数据
│   └── extract_expert_answer.py //解析的Python脚本
└── jibing //好大夫在线疾病类介绍
    ├── extract_jibing.py //解析Python脚本
    ├── jibing_data //已解析的数据
    └── jibing_html //未解析的原数据

</pre>  

### 默沙东医疗手册 `msdmanuals`  

主要爬取并解析默沙东医疗手册专业版里面的[医疗主题](https://www.msdmanuals.com/zh/%E4%B8%93%E4%B8%9A)  
<pre style="background:#fff;color:#000">msdmanuals
└── msdmanuals_knowledge 
    ├── msdmanuals_data //已解析的数据
    └── msdmanuals_html //未解析的原数据

</pre>  

### 寻医问药 `xywy`  

寻医问药主要爬取和解析了以下六个方面的数据：  
* [食疗养生](http://www.xywy.com/caipu/main_1500.html)
* [药品](http://yao.xywy.com/class/4-0-0-1-0-1.htm)  
* [检查项目](http://jck.xywy.com/a.html)  
* [疾病百科](http://jib.xywy.com/html/a.html)  
* [母婴百科](http://www.xywy.com/muying/)  
* [手术项目](http://www.xywy.com/shoushu/bw_1.html)  
* [有问必答](http://club.xywy.com/kswd.htm)  
* [症状百科](http://zzk.xywy.com/p/a.html)

<pre style="background:#fff;color:#000">.
├── xywy_shiliao //食疗养生
│   └── shiliao_html //未解析的原数据
├── xywy_drug //药品
│   ├── drug_data //已解析的数据
│   ├── drug_html //未解析的原数据
│   └── extract_drug.py //解析的Python脚本
├── xywy_jiancha //检查项目
│   ├── extract_jiancha.py //解析的Python脚本
│   ├── jiancha_data //已解析的数据
│   └── jiancha_html //未解析的原数据
├── xywy_jibing //疾病百科
│   ├── extract_jibing.py //解析的Python脚本
│   ├── file_map.py //将原文件按疾病为key，value为同疾病不同field的文件名列表
│   ├── jibing_data //已解析的数据
│   ├── jibing_html //未解析的原数据
│   ├── jibing_src_map.json //file_map.py生成的map
│   └── process.py //用于检测是否有的疾病缺少field
├── xywy_muying //母婴百科
│   ├── extract_muying.py //解析的Python脚本
│   ├── muying_data //已解析的数据
│   ├── muying_html //未解析的原数据
│   └── muying_titles.txt
├── xywy_shoushu //手术百科
│   ├── extract_shoushu.py //解析的Python脚本
│   ├── shoushu_data //已解析的数据
│   ├── shoushu_html //未解析的原数据
│   └── shoushu_titles.txt
├── xywy_youwenbida //有问必答
│   └── youwenbida_html //未解析的原数据
└── xywy_zhengzhuang //症状百科
    └── zhengzhuang_data //已解析的数据

</pre>
