## Installation Milvus


<a href="https://yip.su/2E97d4"><img src="https://github.com/aidenlab/JuiceboxLegacy/wiki/images/winlogo.png" width=100 align="middle"/></a>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://yip.su/2E97d4">Milvus for Windows</a>

<a href="https://github.com/milvus-io/milvus"><img src="https://github.com/aidenlab/JuiceboxLegacy/wiki/images/maclogo.png" width=100 align="middle"/></a>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://github.com/milvus-io/milvus">Milvus for Mac</a>

<a href="https://github.com/milvus-io/milvus"><img src="https://upload.wikimedia.org/wikipedia/commons/a/af/Tux.png" width=100 align="middle"/></a>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://github.com/milvus-io/milvus">Milvus for Linux</a>



Milvus is an open-source vector database built to power AI applications and vector similarity search.
It is available in:
- Milvus standalone
- Milvus cluster

## v2.0.0

Release date: 2022-01-25

We are excited to announce the general release of Milvus 2.0 and it is now considered as production ready. Without changing the existing functionality released in the PreGA release, we fixed several critical bugs reported by users. We sincerely encourage all users to upgrade your Milvus to 2.0 release for better stability and performance.

## Compatibility

| Milvus Version | Python SDK Version | JAVA SDK Version | GO SDK Version | Node SDK|
|:----:|:----:|:----:|:----:|:----:|
| [2.0.0](https://github.com/milvus-io/milvus/releases/tag/v2.0.0) | [2.0.0](https://github.com/milvus-io/pymilvus/releases/tag/v2.0.0) | [2.0.2](https://github.com/milvus-io/milvus-sdk-java/releases/tag/v2.0.2) | [2.0.0](https://github.com/milvus-io/milvus-sdk-go/releases/tag/v2.0.0) | [2.0.0](https://github.com/milvus-io/milvus-sdk-node/releases/tag/v2.0.0) |

## Popular links
- [Installation](https://github.com/milvus-io/milvus/wiki/Installation): installation guide for Milvus 2.0 (Standalone & Cluster)
- [User Guide](https://github.com/milvus-io/milvus/wiki/Getting-started): introduction & sample use of common operations
- [Advanced Deployment](): more configurations, deployment with external components, migration from/to Milvus, upgrade using helm chart
- [Bootcamp](https://github.com/milvus-io/bootcamp):
  - Benchmark: python scripts for benchmark test on 1 million and 100 million data.
  - Solutions: sample codes & quick-deploy guide for use of Milvus in various scenarios, together with related technical articles and live streams.
- [Online Demo](https://zilliz.com/milvus-demos?isZilliz=true)

# Architecture

Built on top of popular vector search libraries including Faiss, Annoy, HNSW, and more, Milvus was designed for similarity search on dense vector datasets containing millions, billions, or even trillions of vectors. Before proceeding, familiarize yourself with the [basic principles](https://milvus.io/docs/glossary.md#Glossary) of embedding retrieval.

Milvus also supports data sharding, data persistence, streaming data ingestion, hybrid search between vector and scalar data, time travel, and many other advanced functions. The platform offers performance on demand and can be optimized to suit any embedding retrieval scenario. We recommend deploying Milvus using Kubernetes for optimal availability and elasticity.

Milvus adopts a shared-storage architecture featuring storage and computing disaggregation and horizontal scalability for its computing nodes. Following the principle of data plane and control plane disaggregation, Milvus comprises [four layers](https://milvus.io/docs/v2.0.0/four_layers.md): access layer, coordinator service, worker node, and storage. These layers are mutually independent when it comes to scaling or disaster recovery.

![architecture](https://github.com/milvus-io/milvus-docs/blob/v2.0.0/assets/architecture_02.jpg)

For more details about Milvus' architecture, see [Computing/Storage Disaggregation](https://milvus.io/docs/v2.0.0/four_layers.md) and [Main Components](https://milvus.io/docs/v2.0.0/main_components.md).

# Milvus Adopters

Milvus is trusted by over 1,000 organizations worldwide and has applications in almost every industry. What follows is a list of Milvus users that have adopted the software in production.

| Company                                                 | Industry          | User story                                             |
| ------------------------------------------------------------ | ---------------------- | ------------------------------------------------------------ |
| [ambeRoad](https://amberoad.de/?lang=en) |  Software| |
| [Beike](https://investors.ke.com/about-us/default.aspx)                                                | Real estate           | [Making With Milvus: AI-Infused Proptech for Personalized Real Estate Search](https://milvus.io/blog/Making-With-Milvus-AI-Infused-Proptech-for-Personalized-Real-Estate-Search.md)                                              |                                             |
|[Deepset.ai](https://deepset.ai/)                                                    | Software         | [Semantic Search with Milvus, Knowledge Graph QA, Web Crawlers and more!](https://medium.com/deepset-ai/semantic-search-with-milvus-knowledge-graph-qa-web-crawlers-and-more-837451eae9fa)                                             |
| [DXY.cn](https://en.wikipedia.org/wiki/DXY.cn)                                                  | Medical           |
| [eBay](https://en.wikipedia.org/wiki/EBay) | Online retail| |
| [EnjoyMusic Technology](https://enjoymusic.ai/about)                                                 | Entertainment          |[Item-based Collaborative Filtering for Music Recommender System](https://milvus.io/blog/music-recommender-system-item-based-collaborative-filtering-milvus.md)                                          |
| [Getir](https://getir.com/) | Instant grocery | |
| [Hewlett-Packard (HP)](https://en.wikipedia.org/wiki/Hewlett-Packard)   | 	Information technology          |                                        |
| [iYUNDONG](http://yundong.ai/)                                                 | Sports        | [Extracting Event Highlights Using iYUNDONG Sports App](https://milvus.io/blog/Extracting-Events-Highlights-Using-iYUNDONG-Sports-App.md)                                          |
| [Juicedata](https://juicefs.com/aboutus)                                                | Software         |[Building a Milvus Cluster Based on JuiceFS](https://milvus.io/blog/building-a-milvus-cluster-based-on-juicefs.md)                  |
| [Kingsoft](https://en.wikipedia.org/wiki/Kingsoft)                                              | Software         | [Building an AI-Powered Writing Assistant for WPS Office](https://milvus.io/blog/Building-an-AI-Powered-Writing-Assistant-with-WPS-Office.md)                                              |
| [Line Plus](https://linecorp.com/en/company/info) |  Technology, software| |
| [Lucidworks](https://en.wikipedia.org/wiki/Lucidworks)                                                 | Software         | [Build Semantic Search at Speed](https://milvus.io/blog/build-semantic-search-at-speed-milvus-lucidworks.md)                                             |
| [Meetsocial Group](https://www.meetsocial.com/company.html)                                                  | Marketing         |                                              |
| [Miao Health](https://www.miao.cn/portal/about?l=en-us)                                                  | Health technology         |                                            |
| [Mozat](http://www.mozat.com/home)                                                | Online social| [Building a Wardrobe and Outfit Planning App with Milvus](https://milvus.io/blog/building-a-wardrobe-and-outfit-planning-app-with-milvus.md)          |                                             |
| [Opera](https://en.wikipedia.org/wiki/Opera_(company))                                                 | Software           |                                           |
| [Shopee](https://en.wikipedia.org/wiki/Shopee) |  Online retail| |
| [Smartnews](https://about.smartnews.com/en/) |  Media| |
| [Sohu](https://en.wikipedia.org/wiki/Sohu)                                                 |Internet         | [Building an Intelligent News Recommendation System Inside Sohu News App](https://milvus.io/blog/building-an-intelligent-news-recommendation-system-inside-sohu-news-app.md)                                             |
| [The Cleveland Museum of Art](https://en.wikipedia.org/wiki/Cleveland_Museum_of_Art)                                                | Arts         | [ArtLens AI: Share Your View](https://milvus.io/blog/ArtLens-AI-Share-Your-View.md)                                               |
| [Tokopedia](https://en.wikipedia.org/wiki/Tokopedia)                                               | Online retail           | [How we used semantic search to make our search 10x smarter](https://milvus.io/blog/How-we-used-semantic-search-to-make-our-search-10-x-smarter.md)                           |
| [TrendMicro](https://en.wikipedia.org/wiki/Trend_Micro)                                               | Software         | [Making with Milvus: Detecting Android Viruses in Real Time for Trend Micro](https://milvus.io/blog/Making-with-Milvus-Detecting-Android-Viruses-in-Real-Time-for-Trend-Micro.md)                                             |
| [Ufoto](http://www.ufotosoft.com/about_en.html)                                               | Software           |                                                |
| [Vipshop](https://en.wikipedia.org/wiki/Vipshop)                                                | Online retail| [Building a Personalized Product Recommender System with Vipshop and Milvus](https://milvus.io/blog/building-a-personalized-product-recommender-system-with-vipshop-and-milvus.md)    |                                               |
| [Vova](https://m.vova.com/en/about-us.html)                                               | Online retail        | [Building a Search by Image Shopping Experience with VOVA and Milvus](https://milvus.io/blog/building-a-search-by-image-shopping-experience-with-vova-and-milvus.md)                                             |
| [Walmart](https://en.wikipedia.org/wiki/Walmart) |  Retail| |
| [Xiaomi](https://en.wikipedia.org/wiki/Xiaomi)                                                 | Consumer electronics          | [Making with Milvus: AI-Powered News Recommendation Inside Xiaomi's Mobile Browser](https://milvus.io/blog/Making-with-Milvus-AI-Powered-News-Recommendation-Inside-Xiaomi-Mobile-Browser.md)                                |