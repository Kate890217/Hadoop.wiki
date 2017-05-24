1、hadoop上传执行命令： hadoop jar Hadoop-1.0-SNAPSHOT-jar-with-dependencies.jar com.test.Hadoop

2、redis清空命令：flushall

3、hbase的操作：
hbase shell

建表：create 'stat1',{NAME => 'result'}
查看表的结构：describe '20170517_2500_845368_sends'
插入数据：put 'word', '18', 'content','123_revs'
删除表：disable_all '201705.*'
 drop_all '201705.*'
