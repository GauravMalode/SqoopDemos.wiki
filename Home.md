Welcome to the SqoopDemos wiki!
1.Using sqoop copy data available in mysql products table to folder /user/cloudera/products on hdfs as text file. columns should be delimited by pipe '|'

sqoop import \
--connect "jdbc:mysql://localhost/retail_db" \
--username root \
--P \
--table products \
--as-textfile \
--target-dir /user/training/products \
--fields-terminated-by '|';