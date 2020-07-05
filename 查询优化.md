1.入口函数
sql_optimizer.cc: JOIN::optimize()
（1）初步优化，primary optimization
optimize_cond 处理condition

change_cond_ref_to_const 处理传递表达式 A=B and B=1

remove_eq_conds 消除常量表达式 1=1，0=1

处理常量计算，比如 A=1+2

处理constant table，比如id int primay key, 而查询语句中有where id=5,那么会直接找到这行记录，做为一个常量表，
SELECT Table1.unique_not_null_column, Table2.any_column
    FROM Table1, Table2
    WHERE Table1.unique_not_null_column = Table2.any_column
    AND Table1.unique_not_null_column = 5;
那么会优化为
SELECT Table1.unique_not_null_column, Table2.any_column


    FROM Table1, Table2
    WHERE 5 = Table2.any_column
    AND 5 = 5;

（2）优化join，此处join不是语法join，而是access type，包括以下几种，参考sql_opt_exec_shared.h: enum join_type定义

首先要决定join type，包括以下几种，best to worst

system: a system table which is a constant table

const: a constant table

eq_ref: a unique or primary index with an equality relation

ref: an index with an equality relation, where the index value cannot be NULL

ref_or_null: an index with an equality relation, where it is possible for the index value to be NULL

range: an index with a relation such as BETWEEN, IN, >=, LIKE, and so on.

index: a sequential scan on an index

ALL: a sequential scan of the entire table


join type可以用来选择driver expression，比如
SELECT *
FROM Table1
WHERE indexed_column = 5 AND unindexed_column = 6；
显然indexed_column要称为dirver expression


常见执行计划类型：
sequential scan/table scan：Read every row in the table
indexed search：Via the index, look up the rows which have indexed_column = 5，For each row, examine the value in unindexed_column to see if it meets the condition.


寻找最佳plan的逻辑如下：
认为增加table只会让cost增加
使用深度遍历，递归查找，不断更新best_plan_so_far和best_plan_so_far_cost
如果当前路径cost已经大于当前的best plan，则停止当前路径递归
The order of scanning will depend on the order that the tables appear in the FROM clause遍历的顺序会以在FROM中出现的顺序


remaining_tables = {t1, ..., tn}; /* all tables referenced in a query */

procedure find_best(
   partial_plan in,      /* in, partial plan of tables-joined-so-far */
   partial_plan_cost,    /* in, cost of partial_plan */
   remaining_tables,     /* in, set of tables not referenced in partial_plan */
   best_plan_so_far,     /* in/out, best plan found so far */
   best_plan_so_far_cost)/* in/out, cost of best_plan_so_far */
{
   for each table T from remaining_tables
   {
     /* Calculate the cost of using table T. Factors that the
        optimizer takes into account may include:
          Many rows in table (bad)
          Many key parts in common with tables so far (very good)
          Restriction mentioned in the WHERE clause (good)
          Long key (good)
          Unique or primary key (good)
          Full-text key (bad)
        Other factors that may at some time be worth considering:
          Many columns in key
          Short average/maximum key length
          Small table file
          Few levels in index
          All ORDER BY / GROUP columns come from this table */
     cost = complex-series-of-calculations;
     /* Add the cost to the cost so far. */
     partial_plan_cost+= cost;

     if (partial_plan_cost >= best_plan_so_far_cost)
       /* partial_plan_cost already too great, stop search */
       continue;

     partial_plan= expand partial_plan by best_access_method;
     remaining_tables= remaining_tables - table T;
     if (remaining_tables is not an empty set)
     {
       find_best(partial_plan, partial_plan_cost,
                 remaining_tables,
                 best_plan_so_far, best_plan_so_far_cost);
     }
     else
     {
       best_plan_so_far_cost= partial_plan_cost;
       best_plan_so_far= partial_plan;
     }
   }
}


range join的处理
IN查询和OR对Mysql无差别，不用可以把IN查询改写为OR
不以%开头的LIKE表达式会进行index range search，比如column1 LIKE 'x%'，而column1 LIKE '%x'就不会了，there is no range search if the first character in the pattern is a wildcard.
BETWEEN表达式和<>无差别，column1 BETWEEN 5 AND 7与column1 >= 5 AND column1 <= 7，对Mysql一样

covering index覆盖索引的处理
SELECT column1 FROM Table1;如果colum1上有index，那么直接去index查询，而不是在table（聚簇索引）上查询
在实际应用业务里可以考虑据此优化，比如
SELECT column1, column2 FROM Table1;或者SELECT column1 FROM Table1 WHERE column2 = XXXX;
只有CREATE INDEX ... ON Table1 (column1, column2);有如下联合索引时才会使用
In other words, all columns in the select list must be in the index. (The order of the columns in the index does not matter.)
这种情况下，可以考虑简历column1和column2的联合索引，会大大加快查询速度




























make_join_plan 

update_ref_and_keys

estimate_rowcount()   -> get_quick_record_count() 

refine_best_rowcount()

get_best_combination()




(1)estimate_rowcount函数
遍历join涉及到的每一张表
首先选择cost_model
对于系统表和const常数会特别处理
估计found rows，以及读取这些found rows的时间

tab->worst_seeks=
      min(cost_model->page_read_cost((double) tab->found_records / 10),
          (double) tab->read_time * 3);
粗略看是，比较按照索引查找的代价，和全表扫描的代价*3，如果索引查找代价比全表扫描还高，那自然会选择全表扫描
get_quick_record_count估计每个表的查询记录数

Cost_model_table::page_read_cost
首先计算bufferpool中page的比例in_mem= m_table->file->table_in_memory_estimate();
根据比例分别计算出pages_in_mem和pages_on_disk
据此计算出单个page的cost= buffer_block_read_cost(pages_in_mem) + io_block_read_cost(pages_on_disk);

ha_innobase::scan_time()（或者handler::scan_time()）
计算出全表扫描需要的seeks次数，在innodb的实现里，返回的就是聚簇索引的size
在innobase的实现里，为了平衡引擎层对全表扫描的偏爱，在返回scan_time时没有将聚簇索引的size除以10

用scan_time()乘以单次page扫描的cost，就得到了全表扫描的cost，也就是上面的tab->read_time


get_quick_record_count（）估计结果行数


（2）Optimize_table_order(thd, this, NULL).choose_table_order()
根据是否有straight join分为两个分支，一个是optimize_straight_join，一个greedy_search，
straight是Mysql对join的扩展，可以指定表载入的顺序，
如果指定了当然按照指定顺序，载入每一个表的最优执行计划，
greedy_search根据期望值，来查找最优计划

（3）在表join顺序定下来后，refine_best_rowcount（）
重新调整表的best_rowcount estimation

（4）get_best_combination（）获得最佳执行计划

多表join 选择会比单表查询选择影响更大，所以mysql投入了更多精力以确保单个query中，多张表以一个最优的顺序和访问路径（也称为access paths）

多张表的访问顺序，以及访问每张表的方式，组合起来称为QEP（query execution plan),查询优化的目的就是为了在所有可能的QEP中，寻找最理想的QEP

每一个QEP都会被关联一个cost对象，主要反映了根据该QEP执行query所需要的资源，主要考量因素是执行计算时所访问的行数，当我们计算了每一个可能QEP的cost，就可以比较他们从而选择cost最小的QEP

Mysql用bottom-up的方式寻找最佳执行计划，首先对于单张表寻找所有的执行计划，然后考虑两张表，以此类推，直到构建出一个完整的执行计划








