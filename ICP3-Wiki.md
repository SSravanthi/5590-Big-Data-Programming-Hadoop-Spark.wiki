 # **Module-1 : ICP3**

# **Problem Statement:**

* Create a Map-Reduce algorithm that performs a Matrix Multiplication.

* Bonus points: 1.Breadth First Search and Depth First Search in Graph using Map Reduce?

# **Features:**

**code:**

In MatrixMultiply.main(), given input elements array is not greater than or equal to 2 it will show an error.

By creating the configuration object to set dimensions for m,n,p

Creating a java object as job to hold inputformat , outputformat, mapper class , reducer class.

`import org.apache.hadoop.conf.*;`

`import org.apache.hadoop.fs.Path;`

`import org.apache.hadoop.io.*;`

`import org.apache.hadoop.mapreduce.*;`

`import org.apache.hadoop.mapreduce.lib.input.FileInputFormat;`

`import org.apache.hadoop.mapreduce.lib.input.TextInputFormat;`

`import org.apache.hadoop.mapreduce.lib.output.FileOutputFormat;`

`import org.apache.hadoop.mapreduce.lib.output.TextOutputFormat;`

`public class MatrixMultiply {`

    `public static void main(String[] args) throws Exception {`

        `if (args.length != 2) {`

            `System.err.println("Usage: MatrixMultiply <in_dir> <out_dir>");`

            `System.exit(2);`

        `}`

        `Configuration conf = new Configuration();`

        `// M is an m-by-n matrix; N is an n-by-p matrix.`

        `conf.set("m", "1000");`

        `conf.set("n", "100");`

        `conf.set("p", "1000");`

        `@SuppressWarnings("deprecation")`

        `Job job = new Job(conf, "MatrixMultiply");`

        `job.setJarByClass(MatrixMultiply.class);`

        `job.setOutputKeyClass(Text.class);`

        `job.setOutputValueClass(Text.class);`

        `job.setMapperClass(Map.class);`

        `job.setReducerClass(Reduce.class);`

        `job.setInputFormatClass(TextInputFormat.class);`

        `job.setOutputFormatClass(TextOutputFormat.class);`

        `FileInputFormat.addInputPath(job, new Path(args[0]));`

        `FileOutputFormat.setOutputPath(job, new Path(args[1]));`

        `job.waitForCompletion(true);`

    `}`

`}`

In Map.java file, n if condition 2 tuples.1 had created by passing i and k i,e is using dimensions of m,p of values in it and 2 tuple had. 

created by parsing name of matrices,j and values.

In else statement,tuple had created by parsing name of another matrix,j,k,values in it.

`import org.apache.hadoop.conf.*;`

`import org.apache.hadoop.io.LongWritable;`

`import org.apache.hadoop.io.Text;`

`import org.apache.hadoop.mapreduce.Mapper;`

`import java.io.IOException;`

`public class Map`

        `extends org.apache.hadoop.mapreduce.Mapper<LongWritable, Text, Text, Text> {`

    `@Override`

    `public void map(LongWritable key, Text value, Context context)`

            `throws IOException, InterruptedException {`

        `Configuration conf = context.getConfiguration();`

        `int m = Integer.parseInt(conf.get("m"));`

        `int p = Integer.parseInt(conf.get("p"));`

        `String line = value.toString();`

        `// (M, i, j, Mij);`

        `String[] indicesAndValue = line.split(",");`

        `Text outputKey = new Text();`

        `Text outputValue = new Text();`

        `if (indicesAndValue[0].equals("m")) {`

            `for (int k = 0; k < p; k++) {`

                `outputKey.set(indicesAndValue[1] + "," + k);`

                `// outputKey.set(i,k);`

                `outputValue.set(indicesAndValue[0] + "," + indicesAndValue[2]`

                        `+ "," + indicesAndValue[3]);`

                `// outputValue.set(M,j,Mij);`

                `context.write(outputKey, outputValue);`

            `}`

        `} else {`

            `// (N, j, k, Njk);`

            `for (int i = 0; i < m; i++) {`

                `outputKey.set(i + "," + indicesAndValue[2]);`

                `outputValue.set("n," + indicesAndValue[1] + ","`

                        `+ indicesAndValue[3]);`

                `context.write(outputKey, outputValue);`

            `}`

        `}`

    `}`

`}`

In Reducer java file, By using hashmap creating two matrices as A and B as shuffle phase and adding the sum of products that were taken as input from map phase.

`import org.apache.hadoop.io.Text;`

`import org.apache.hadoop.mapreduce.Reducer;`

`import java.io.IOException;`

`import java.util.HashMap;`

`public class Reduce`

        `extends org.apache.hadoop.mapreduce.Reducer<Text, Text, Text, Text> {`

    `@Override`

    `public void reduce(Text key, Iterable<Text> values, Context context)`

            `throws IOException, InterruptedException {`

        `String[] value;`

        `//key=(i,k),`

        `//Values = [(M/N,j,V/W),..]`

        `HashMap<Integer, Float> hashA = new HashMap<Integer, Float>();`

        `HashMap<Integer, Float> hashB = new HashMap<Integer, Float>();`

        `for (Text val : values) {`

            `value = val.toString().split(",");`

            `if (value[0].equals("m")) {`

                `hashA.put(Integer.parseInt(value[1]), Float.parseFloat(value[2]));`

            `} else {`

                `hashB.put(Integer.parseInt(value[1]), Float.parseFloat(value[2]));`

            `}`

        `}`

        `int n = Integer.parseInt(context.getConfiguration().get("m"));`

        `float result = 0.0f;`

        `float m_ij;`

        `float n_jk;`

        `for (int j = 0; j < n; j++) {`

            `m_ij = hashA.containsKey(j) ? hashA.get(j) : 0.0f;`

            `n_jk = hashB.containsKey(j) ? hashB.get(j) : 0.0f;`

            `result += m_ij * n_jk;`

        `}`

        `if (result != 0.0f) {`

            `context.write(null,`

                    `new Text(key.toString() + "," + Float.toString(result)));`

        `}`

    `}`
`}`

# **Configurations:**

* Install Virtual Box

* Install Cloudera and open in vm

* Install Intelij in cloudera and run by the command.

# **Programming elements:**

* Hadoop MapReduce

* HDFS

* Maven project - Intelij IDE

# **Problem Explaination and Solution:**

A matrix multiply is performing the multiplication of elements by rows and columns, then summation of whole element of array. Suppose we have a axb matrix M, whose element in row i and column j will be denoted m_{ij} and a bxc matrix N whose element in row j and column k is donated by n_{jk} then the product P = MN will be axc matrix P whose element in row i and column k will be donated by P_{ik}, where P(i,k) = m_{ij} * n_{jk}. The value in row i and column k of product matrix P will be:P_{(i,k)} = summation of {m_{ij} * n_{jk}}.

Here, We represent matrix M as a relation M(I,J,V), with tuples (i,j,m_{ij}), and matrix N as a relation N(J,K,W), with tuples (j,k,n_{jk}). Most matrices are sparse so large amount of cells have value zero. When we represent matrices in this form, we do not need to keep entries for the cells that have values of zero to save large amount of disk space. As input data files, we store matrix M and N on HDFS in following format:

## **Input Files:**
**M**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP3/Documentation/input%20file_m.PNG)

**N**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP3/Documentation/input%20file_n.PNG)

### **Procedure:**

MapReduce

* We will write Map and Reduce functions to process input files. 

* Map function will produce key,value pairs from the input data.

* Reduce function uses the output of the Map function and performs the calculations and produces key,value pairs.

* All outputs are written to HDFS.


## **Output:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP3/Documentation/Output.PNG)

# **Limitations:**

Faced errors while running the source code and in pom.xml file, updated the changes in pom.xml file

By removing split method regex (',') ,it displays an error. and writes the input in comma format.

# **References:**

[http://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-common/CommandsManual.html](http://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-common/CommandsManual.html)

[https://hadoopi.wordpress.com/2013/05/25/setup-maven-project-for-hadoop-in-5mn/](https://hadoopi.wordpress.com/2013/05/25/setup-maven-project-for-hadoop-in-5mn/)

[http://www.mathcs.emory.edu/~cheung/Courses/554/Syllabus/9-parallel/matrix-mult.html](http://www.mathcs.emory.edu/~cheung/Courses/554/Syllabus/9-parallel/matrix-mult.html)

[https://lendap.wordpress.com/2015/02/16/matrix-multiplication-with-mapreduce/](https://lendap.wordpress.com/2015/02/16/matrix-multiplication-with-mapreduce/)

