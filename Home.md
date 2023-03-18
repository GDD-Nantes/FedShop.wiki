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
|http://www4.wiwiss.fu-berlin.de/bizer/bsbm/v01/vocabulary/RatingSite    |10                |20                |30                |40                |50                |60                |70                |80                |90                |100               |
|http://www4.wiwiss.fu-berlin.de/bizer/bsbm/v01/vocabulary/Review        |38019             |91491             |140311            |191293            |237941            |294250            |350990            |410791            |460314            |510378            |
|http://www4.wiwiss.fu-berlin.de/bizer/bsbm/v01/vocabulary/Vendor        |10                |20                |30                |40                |50                |60                |70                |80                |90                |100               |
|http://www4.wiwiss.fu-berlin.de/bizer/bsbm/v01/vocabulary/Product       |47843             |111555            |168837            |230648            |287426            |352208            |417554            |485339            |543518            |602551            |
|http://www4.wiwiss.fu-berlin.de/bizer/bsbm/v01/vocabulary/Person        |3617              |8036              |12443             |15811             |20734             |25812             |29650             |33799             |37917             |42606             |
|http://www4.wiwiss.fu-berlin.de/bizer/bsbm/v01/vocabulary/Offer         |10692             |22388             |32174             |44415             |55637             |65726             |75932             |85814             |95738             |105971            |
|http://www4.wiwiss.fu-berlin.de/bizer/bsbm/v01/vocabulary/ProductType   |18536             |37552             |56308             |75324             |94167             |113032            |131852            |150600            |169395            |188142            |
|http://www4.wiwiss.fu-berlin.de/bizer/bsbm/v01/vocabulary/Producer      |26535             |57739             |86666             |117644            |147517            |178088            |208786            |239432            |268764            |298152            |
|http://www4.wiwiss.fu-berlin.de/bizer/bsbm/v01/vocabulary/ProductFeature|246546            |538797            |807782            |1096861           |1374432           |1659890           |1946383           |2232466           |2505337           |2780151           |

- Vendor dataset:

|         |batch0     |batch1     |batch2     |batch3     |batch4     |batch5     |batch6     |batch7     |batch8     |batch9     |
|---------------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|
|nquads         |1286796.0  |1399744.0  |1193447.0  |1457148.0  |1343842.0  |1224493.0  |1237205.0  |1194294.0  |1205240.0  |1234778.0  |
|size           |243520766.0|268190534.0|228593081.0|279167101.0|257450613.0|234594465.0|237148881.0|228806612.0|231010619.0|236543791.0|
|size_simplified|232.24 MB  |255.77 MB  |218.0 MB   |266.23 MB  |245.52 MB  |223.73 MB  |226.16 MB  |218.21 MB  |220.31 MB  |225.59 MB  |


- RatingSite dataset:

|         |batch0     |batch1      |batch2      |batch3      |batch4     |batch5      |batch6      |batch7      |batch8      |batch9      |
|---------------|-----------|------------|------------|------------|-----------|------------|------------|------------|------------|------------|
|nquads         |3933362.0  |5323542.0   |4900144.0   |5092949.0   |4758348.0  |5552637.0   |5580621.0   |5816602.0   |4977142.0   |5026735.0   |
|size           |796172654.0|1090750686.0|1005393263.0|1043087940.0|974537645.0|1136038924.0|1140970890.0|1191884230.0|1020010081.0|1032288124.0|
|size_simplified|759.29 MB  |1.02 GB     |958.82 MB   |994.77 MB   |929.39 MB  |1.06 GB     |1.06 GB     |1.11 GB     |972.76 MB   |984.47 MB   |
