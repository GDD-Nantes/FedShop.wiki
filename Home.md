Welcome to the RSFB wiki!

This wiki will help you understand the RSFB framework.

# Table of contents
1. [Goal](https://github.com/mhoangvslev/RSFB/wiki/Goal)
2. [Bases ideas : Lead to RSFB](https://github.com/mhoangvslev/RSFB/wiki/Bases-ideas-:-Lead-to-RSFB)
3. [Current idea : How RSFB work](https://github.com/mhoangvslev/RSFB/wiki/Current-idea-:-How-RSFB-work)
4. [Extend RSFB](https://github.com/mhoangvslev/RSFB/wiki/Extend-RSFB)

# Produced datasets
- Test datasets will be uploaded in [Release](https://drive.google.com/drive/folders/1q-6asDgolqPcZecanhyeyZDv2B8jOjV9) for details

## Basic statistics

- Number of entities per batch and per class:

|class                                                                   |nb_entities_batch0|nb_entities_batch1|nb_entities_batch2|nb_entities_batch3|nb_entities_batch4|nb_entities_batch5|nb_entities_batch6|nb_entities_batch7|nb_entities_batch8|nb_entities_batch9|
|------------------------------------------------------------------------|------------------|------------------|------------------|------------------|------------------|------------------|------------------|------------------|------------------|------------------|
|http://www4.wiwiss.fu-berlin.de/bizer/bsbm/v01/vocabulary/Review        |38019             |91491             |140311            |191293            |237941            |294250            |350990            |410791            |460314            |510378            |
|http://www4.wiwiss.fu-berlin.de/bizer/bsbm/v01/vocabulary/Offer         |10692             |22388             |32174             |44415             |55637             |65726             |75932             |85814             |95738             |105971            |
|http://www4.wiwiss.fu-berlin.de/bizer/bsbm/v01/vocabulary/Product       |47843             |111555            |168837            |230648            |287426            |352208            |417554            |485339            |543518            |602551            |
|http://www4.wiwiss.fu-berlin.de/bizer/bsbm/v01/vocabulary/ProductFeature|246546            |538797            |807782            |1096861           |1374432           |1659890           |1946383           |2232466           |2505337           |2780151           |
|http://www4.wiwiss.fu-berlin.de/bizer/bsbm/v01/vocabulary/ProductType   |18536             |37552             |56308             |75324             |94167             |113032            |131852            |150600            |169395            |188142            |
|http://www4.wiwiss.fu-berlin.de/bizer/bsbm/v01/vocabulary/Vendor        |10                |20                |30                |40                |50                |60                |70                |80                |90                |100               |
|http://www4.wiwiss.fu-berlin.de/bizer/bsbm/v01/vocabulary/Person        |3617              |8036              |12443             |15811             |20734             |25812             |29650             |33799             |37917             |42606             |
|http://www4.wiwiss.fu-berlin.de/bizer/bsbm/v01/vocabulary/Producer      |26535             |57739             |86666             |117644            |147517            |178088            |208786            |239432            |268764            |298152            |
|http://www4.wiwiss.fu-berlin.de/bizer/bsbm/v01/vocabulary/RatingSite    |10                |20                |30                |40                |50                |60                |70                |80                |90                |100               |

- Overall:

|        |batch0      |batch1      |batch2      |batch3      |batch4      |batch5      |batch6      |batch7       |batch8       |batch9       |
|---------------|------------|------------|------------|------------|------------|------------|------------|-------------|-------------|-------------|
|nquads         |5167810.0   |11821489.0  |17852047.0  |24335533.0  |30374910.0  |37080544.0  |43827566.0  |50764610.0   |56883407.0   |63079914.0   |
|size           |1030345812.0|2376680503.0|3599245860.0|4909444622.0|6130071121.0|7487733386.0|8853008937.0|10260282651.0|11499784390.0|12756837115.0|
|size_simplified|982.61 MB   |2.21 GB     |3.35 GB     |4.57 GB     |5.71 GB     |6.97 GB     |8.25 GB     |9.56 GB      |10.71 GB     |11.88 GB     |

- Vendor dataset:

|        |batch0      |batch1      |batch2      |batch3      |batch4      |batch5      |batch6      |batch7       |batch8       |batch9       |
|---------------|------------|------------|------------|------------|------------|------------|------------|-------------|-------------|-------------|
|nquads         |1276094.0   |2664132.0   |3847783.0   |5292680.0   |6625290.0   |7839684.0   |9066673.0   |10251075.0   |11446381.0   |12670916.0   |
|size           |241700162.0 |507874830.0 |734783847.0 |1011840237.0|1267356900.0|1500214004.0|1735605631.0|1962710135.0 |2192012066.0 |2426793144.0 |
|size_simplified|230.5 MB    |484.35 MB   |700.74 MB   |964.97 MB   |1.18 GB     |1.4 GB      |1.62 GB     |1.83 GB      |2.04 GB      |2.26 GB      |


- RatingSite dataset:

|        |batch0      |batch1      |batch2      |batch3      |batch4      |batch5      |batch6      |batch7       |batch8       |batch9       |
|---------------|------------|------------|------------|------------|------------|------------|------------|-------------|-------------|-------------|
|nquads         |3891716.0   |9157357.0   |14004264.0  |19042853.0  |23749620.0  |29240860.0  |34760893.0  |40513535.0   |45437026.0   |50408998.0   |
|size           |788645650.0 |1868805673.0|2864462013.0|3897604385.0|4862714221.0|5987519382.0|7117403306.0|8297572516.0 |9307772324.0 |10330043971.0|
|size_simplified|752.11 MB   |1.74 GB     |2.67 GB     |3.63 GB     |4.53 GB     |5.58 GB     |6.63 GB     |7.73 GB      |8.67 GB      |9.62 GB      |


