Test dataset is available for testing the Plasospark tool. Dataset is created from available **Plaso project** test dataset. Files are zipped for better handling and usage with Rest API. 

# Performance of Plasospark tool 
Following table shows the extraction time results compared to original Plaso tool with similar setup.

|  **Test data**  | **Plaso** | **Plasospark** |
|:---------------:|-----------|----------------|
| **test_multi1** |    60s    |      230s      |
| **test_multi2** |    110s   |      188s      |
| **test_multi3** |    40s    |      107s      |
| **test_multi4** |    120s   |      374s      |
| **test_multi5** |    135s   |      438s      |


# Scalability of Plasospark tools 
Following graph shows how the Plasospark scales with available resource in the Spark Cluster. 
![extraction_testing (2)](https://github.com/MiroslaviS/Distributed-Plaso-Spark/assets/22943614/4fa54eb4-2748-4cc4-802a-d43ab9a44bb9)


# Data-skew optimization
Results of optimalization for implemented data-skew optimalization. Test data were causing unbalanced data distribution across Spark partitions. This unbalanced distribution were causing even longer extraction times.
![data_skew_optimization (4)](https://github.com/MiroslaviS/Distributed-Plaso-Spark/assets/22943614/57ac6f2c-b246-4060-aca9-66d4b7c7512a)
![100part_extr_time (3)](https://github.com/MiroslaviS/Distributed-Plaso-Spark/assets/22943614/2a008f23-130e-4e7c-b493-e0696406fc0e)


# Number of extracted events
The number of extracted events is equal to the original Plaso tool in all parsers except Filestat parser. This is caused by the limitation of HDFS **pyarrow** library. 

|      **Parser**     | **Plaso** | **Plasospark** |
|:-------------------:|:---------:|:--------------:|
| **systemd_journal** |    4312   |      3212      |
| **winreg_default**  |    201    |       201      |
| **chrome_cache**    |    217    |       217      |
| **Differences**    |           |                |
| **filestat**        |    531    |       156      |
