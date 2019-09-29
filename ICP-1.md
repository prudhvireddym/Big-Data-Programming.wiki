1. Making a directory in Hadoop using mkdir

`hdfs dfs -mkdir /BDICP1/`

2.Copying both files from lical system into hadoop
 
`hdfs dfs -copyFromLocal /home/cloudera/Downloads/shakespeare.txt BDICP1/shakespeare.txt`
`hdfs dfs -copyFromLocal /home/cloudera/Downloads/word_list.txt /BDICP1/word_list.txt`

3. Appending both files and then using put to put both files

`hdfs dfs -cat /BDICP1/shakespeare.txt /BDICP1/word_list.txt | hdfs dfs -put - /BDICP1/output.txt`