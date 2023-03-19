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


- Overall:

|         |batch0      |batch1      |batch2      |batch3      |batch4      |batch5      |batch6      |batch7       |batch8       |batch9       |
|---------------|------------|------------|------------|------------|------------|------------|------------|-------------|-------------|-------------|
|nquads         |5220158.0   |11943444.0  |18037035.0  |24587132.0  |30689322.0  |37466452.0  |44284278.0  |51295174.0   |57477556.0   |63739069.0   |
|size           |1039693420.0|2398634640.0|3632620984.0|4954876025.0|6186864283.0|7557497672.0|8935617443.0|10356308285.0|11607328985.0|12876160900.0|
|size_simplified|991.53 MB   |2.23 GB     |3.38 GB     |4.61 GB     |5.76 GB     |7.04 GB     |8.32 GB     |9.65 GB      |10.81 GB     |11.99 GB     |


- Vendor dataset:

|         |batch0     |batch1     |batch2     |batch3      |batch4      |batch5      |batch6      |batch7      |batch8      |batch9      |
|---------------|-----------|-----------|-----------|------------|------------|------------|------------|------------|------------|------------|
|nquads         |1286796.0  |2686540.0  |3879987.0  |5337135.0   |6680977.0   |7905470.0   |9142675.0   |10336969.0  |11542209.0  |12776987.0  |
|size           |243520766.0|511711300.0|740304381.0|1019471482.0|1276922095.0|1511516560.0|1748665441.0|1977472053.0|2208482672.0|2445026463.0|
|size_simplified|232.24 MB  |488.01 MB  |706.01 MB  |972.24 MB   |1.19 GB     |1.41 GB     |1.63 GB     |1.84 GB     |2.06 GB     |2.28 GB     |

- RatingSite dataset:

|         |batch0     |batch1      |batch2      |batch3      |batch4      |batch5      |batch6      |batch7      |batch8      |batch9       |
|---------------|-----------|------------|------------|------------|------------|------------|------------|------------|------------|-------------|
|nquads         |3933362.0  |9256904.0   |14157048.0  |19249997.0  |24008345.0  |29560982.0  |35141603.0  |40958205.0  |45935347.0  |50962082.0   |
|size           |796172654.0|1886923340.0|2892316603.0|3935404543.0|4909942188.0|6045981112.0|7186952002.0|8378836232.0|9398846313.0|10431134437.0|
|size_simplified|759.29 MB  |1.76 GB     |2.69 GB     |3.67 GB     |4.57 GB     |5.63 GB     |6.69 GB     |7.8 GB      |8.75 GB     |9.71 GB      |