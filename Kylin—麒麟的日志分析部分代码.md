Welcome to the dazhiCCODE wiki!
这套代码主要用于日志分析。
日志分析的格式如下：

2016-11-20 00:00:08,051 INFO  [http-bio-7070-exec-65] controller.QueryController:231 : Using project: GRO
2016-11-20 00:00:08,051 INFO  [http-bio-7070-exec-65] controller.QueryController:232 : The original query:  SELECT IH_SUBSIDY_DAILY_FACT.CAL_DT, sum(IH_SUBSIDY_DAILY_FACT. SUBSIDY) FROM IH_SUBSIDY_DAILY_FACT as IH_SUBSIDY_DAILY_FACT INNER JOIN DW_CAL_DT_IH as DW_CAL_DT_IH ON IH_SUBSIDY_DAILY_FACT.CAL_DT = DW_CAL_DT_IH.CAL_DT INNER JOIN CATG_MAPPING_PROC4 as CATG_MAPPING_PROC4 ON IH_SUBSIDY_DAILY_FACT.SITE_ID = CATG_MAPPING_PROC4.SITE_ID AND IH_SUBSIDY_DAILY_FACT.LEAF_CATEG_ID = CATG_MAPPING_PROC4.LEAF_CATEG_ID group by IH_SUBSIDY_DAILY_FACT.CAL_DT
2016-11-20 00:00:08,052 INFO  [http-bio-7070-exec-65] controller.QueryController:358 : The sqlResponse is found in SUCCESS_QUERY_CACHE
2016-11-20 00:00:08,055 INFO  [http-bio-7070-exec-65] service.QueryService:259 : 
==========================[QUERY]===============================
SQL: SELECT IH_SUBSIDY_DAILY_FACT.CAL_DT, sum(IH_SUBSIDY_DAILY_FACT. SUBSIDY) FROM IH_SUBSIDY_DAILY_FACT as IH_SUBSIDY_DAILY_FACT INNER JOIN DW_CAL_DT_IH as DW_CAL_DT_IH ON IH_SUBSIDY_DAILY_FACT.CAL_DT = DW_CAL_DT_IH.CAL_DT INNER JOIN CATG_MAPPING_PROC4 as CATG_MAPPING_PROC4 ON IH_SUBSIDY_DAILY_FACT.SITE_ID = CATG_MAPPING_PROC4.SITE_ID AND IH_SUBSIDY_DAILY_FACT.LEAF_CATEG_ID = CATG_MAPPING_PROC4.LEAF_CATEG_ID group by IH_SUBSIDY_DAILY_FACT.CAL_DT
User: _MIP_READONLY
Success: true
Duration: 0.0
Project: GRO
Realization Names: [ih_subsidy_daily_fact]
Cuboid Ids: []
Total scan count: 1418
Result row count: 1418
Accept Partial: false
Is Partial Result: false
Hit Exception Cache: false
Storage cache used: true
Message: null
==========================[QUERY]===============================

2016-11-20 00:00:42,078 INFO  [http-bio-7070-exec-43] controller.QueryController:231 : Using project: Nous_Lexington
2016-11-20 00:00:42,091 INFO  [http-bio-7070-exec-43] controller.QueryController:232 : The original query:  select session_date, sum(err_cnt) from LEX_MODULE_ERR_EXT_SD group by session_date
2016-11-20 00:00:42,091 INFO  [http-bio-7070-exec-43] controller.QueryController:358 : The sqlResponse is found in SUCCESS_QUERY_CACHE
2016-11-20 00:00:42,098 INFO  [http-bio-7070-exec-43] service.QueryService:259 : 
==========================[QUERY]===============================
SQL: select session_date, sum(err_cnt) from LEX_MODULE_ERR_EXT_SD group by session_date
User: _NOUS_READONLY
Success: true
Duration: 0.001
Project: Nous_Lexington
Realization Names: [LEX_MODULE_ERR_EXT_SD]
Cuboid Ids: []
Total scan count: 89
Result row count: 78
Accept Partial: false
Is Partial Result: false
Hit Exception Cache: false
Storage cache used: true
Message: null
==========================[QUERY]===============================

主要方法就是流式地读取文件。边读边处理。
从日志中读到相应的内容后，将每一个代码的块，表示成形如：{'SQL':  select session_date, sum(err_cnt) from LEX_MODULE_ERR_EXT_SD group by session_date,'User':_NOUS_READONLY,'Success':true, 'Duration': 0.001,.......}

其中，我们队  Project    Realization Names 这个两个字段进行删选，等到Duration 这个字段的平均值，即平均相应时间。

####################################################################################
执行的结果如下：

file names as follows :
20161101  : kylin_query.log.2016-11-01
20161102  : kylin_query.log.2016-11-02
20161103  : kylin_query.log.2016-11-03
20161104  : kylin_query.log.2016-11-04
20161105  : kylin_query.log.2016-11-05
20161106  : kylin_query.log.2016-11-06
20161107  : kylin_query.log.2016-11-07
20161108  : kylin_query.log.2016-11-08
20161109  : kylin_query.log.2016-11-09
20161110  : kylin_query.log.2016-11-10
20161111  : kylin_query.log.2016-11-11
20161112  : kylin_query.log.2016-11-12
20161113  : kylin_query.log.2016-11-13
20161114  : kylin_query.log.2016-11-14
20161115  : kylin_query.log.2016-11-15
20161116  : kylin_query.log.2016-11-16
20161117  : kylin_query.log.2016-11-17
20161118  : kylin_query.log.2016-11-18
20161119  : kylin_query.log.2016-11-19
20161120  : kylin_query.log.2016-11-20

please choose function,
input one letter:  

####a.  choose one file   ####### b.Select a period of time



####c. one recent week   ######## d. one recent month       

the date is form 20161101 to 20161206
a
a
a
pls  a file  index: 
20161101
inputlog/kylin_query.log.2016-11-01
pls input  a  letter , C(ube) or P(roject) .....  
a
a
pls input letter , C or P .....
C
You choose the letter:  C
cube_name as follows:
[gro_bi_*****]
[ih_merchant_*****]
....
pls input the cube_name you want to find: 
LEX_BRWS_****
avg_durationTime95 1.52037288136
durationTime95 6.158
durationTime98 17.373
end








