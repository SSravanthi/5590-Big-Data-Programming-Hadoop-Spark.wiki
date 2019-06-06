**# ICP 2**

**_Given Tasks:_**

1. Counting the frequency of words in the given input with MapReduce algorithm

2. Counting the frequency of odd number and even numbers in the given input with MapReduce algorithm

_**Features:**_

For the given tasks, to run the program, IntelIJ is used and java program with hadoop map reduce.

**Pre-requisites:**

* Virtual Box

* Cloudera

* Intelij - Maven

### _Approach to solve the tasks:_

In Hadoop mapreduce, mapper will do the filtering and transform of the objects, data is categorized into blocks and arranged as key, values (pair)
Map writes the result to local files system
Reduce will take the result from map and plays with the data in shuffle, sorting and reducing. Writes the result output to the HDFS.

**## Task 1 : Counting the frequency of words in the given input with MapReduce algorithm**

Code:

### _Import the dependencies for java and hadoop_

`import java.io.IOException;`
`import java.util.StringTokenizer;`

`import org.apache.hadoop.conf.Configuration;`
`import org.apache.hadoop.fs.Path;`
`import org.apache.hadoop.io.IntWritable;`
`import org.apache.hadoop.io.Text;`
`import org.apache.hadoop.mapreduce.Job;`
`import org.apache.hadoop.mapreduce.Mapper;`
`import org.apache.hadoop.mapreduce.Reducer;`
`import org.apache.hadoop.mapreduce.lib.input.FileInputFormat;`
`import org.apache.hadoop.mapreduce.lib.output.FileOutputFormat;`

Create a class wordcount, tokenizermapper extends to the object it takes the text and returns with intwritable.

`public class WordCount {`

    `public static class TokenizerMapper`
            `extends Mapper<Object, Text, Text, IntWritable>{`

        `private final static IntWritable one = new IntWritable(1);`
        `private Text word = new Text();`

        `public void map(Object key, Text value, Context context`
        `) throws IOException, InterruptedException {`
            `StringTokenizer itr = new StringTokenizer(value.toString());`
            `while (itr.hasMoreTokens()) {`
                `word.set(itr.nextToken());`
                `context.write(word, one);`
            `}`
        `}`
    `}`

    `public static class IntSumReducer`
            `extends Reducer<Text,IntWritable,Text,IntWritable> {`
        `private IntWritable result = new IntWritable();`

        `public void reduce(Text key, Iterable<IntWritable> values,`
                           `Context context`
        `) throws IOException, InterruptedException {`
            `int sum = 0;`
            `for (IntWritable val : values) {`
                `sum += val.get();`
            `}`
            `result.set(sum);`
            `context.write(key, result);`
        `}`
    `}`

    `public static void main(String[] args) throws Exception {`
        `Configuration conf = new Configuration();`
        `Job job = Job.getInstance(conf, "word count");`
        `job.setJarByClass(WordCount.class);`
        `job.setMapperClass(TokenizerMapper.class);`
        `job.setCombinerClass(IntSumReducer.class);`
        `job.setReducerClass(IntSumReducer.class);`
        `job.setOutputKeyClass(Text.class);`
        `job.setOutputValueClass(IntWritable.class);`
        `FileInputFormat.addInputPath(job, new Path(args[0]));`
        `FileOutputFormat.setOutputPath(job, new Path(args[1]));`
        `System.exit(job.waitForCompletion(true) ? 0 : 1);`
    `}`
`}`


![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP2/Documentation/WordCount_code%20snapshot.PNG)


**Input for word count:**

Example word/data: 

Peter Piper picked a peck of pickled peppers.
A peck of pickled peppers Peter Piper picked.
If Peter Piper picked a peck of pickled peppers?
Where's the peck of pickled peppers Peter Piper picked?

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP2/Documentation/WordCount%20Input.PNG)


Output for Word Count: 

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP2/Documentation/WordCount_Output.PNG)


Task 2: Counting the frequency of odd number and even numbers in the given input with MapReduce algorithm

Code for EvenOdd:

Import all dependencies

`import java.io.IOException;`
`import java.util.StringTokenizer;`

`import org.apache.hadoop.conf.Configuration;`
`import org.apache.hadoop.fs.Path;`
`import org.apache.hadoop.io.IntWritable;`
`import org.apache.hadoop.io.Text;`
`import org.apache.hadoop.mapreduce.Job;`
`import org.apache.hadoop.mapreduce.Mapper;`
`import org.apache.hadoop.mapreduce.Reducer;`
`import org.apache.hadoop.mapreduce.lib.input.FileInputFormat;`
`import org.apache.hadoop.mapreduce.lib.output.FileOutputFormat;`
For Even and odd count take the modulo of 2, such that it takes even when remainder is 0 else takes count 1 when it is not equal to 0

`public class evenodd {`


    `public static class TokenizerMapper`
            `extends Mapper<Object, Text, Text, IntWritable>{`

        `private final static IntWritable one = new IntWritable(1);`
        `private Text word = new Text();`

        `public void map(Object key, Text value, Context context`
        `) throws IOException, InterruptedException {`
            `StringTokenizer itr = new StringTokenizer(value.toString());`
            `while (itr.hasMoreTokens()) {`
                `int w = Integer.parseInt(itr.nextToken().toString());`
                `if (w % 2 == 0)`
                    `word.set("even");`
                `else`
                    `word.set("odd");`

                `context.write(word, one);`
            `}`
        `}`
    `}`

In reducer, it shuffles the output with key, value pairs and sort the pairs to respective data nodes.
Writes the output to the HDFS 


    `public static class IntSumReducer`
            `extends Reducer<Text,IntWritable,Text,IntWritable> {`
        `private IntWritable result = new IntWritable();`

        `public void reduce(Text key, Iterable<IntWritable> values,`
                           `Context context`
        `) throws IOException, InterruptedException {`
            `int sum = 0;`
            `for (IntWritable val : values) {`
                `sum += val.get();`
            `}`
            `result.set(sum);`
            `context.write(key, result);`
        `}`
    `}`

Main function initiates the jobs and calls the map function, reduce function
create two parameters , input output using maven 

    `public static void main(String[] args) throws Exception {`
        `Configuration conf = new Configuration();`
        `Job job = Job.getInstance(conf, "word count");`
        `job.setJarByClass(WordCount.class);`
        `job.setMapperClass(TokenizerMapper.class);`
        `job.setCombinerClass(IntSumReducer.class);`
        `job.setReducerClass(IntSumReducer.class);`
        `job.setOutputKeyClass(Text.class);`
        `job.setOutputValueClass(IntWritable.class);`
        `FileInputFormat.addInputPath(job, new Path(args[0]));`
        `FileOutputFormat.setOutputPath(job, new Path(args[1]));`
        `System.exit(job.waitForCompletion(true) ? 0 : 1);`
    `}`

`}`


![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP2/Documentation/EvenOdd_Code%20Snapshot)

Input for Even Odd:

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP2/Documentation/EvenOdd_Input.PNG)

Output for Even Odd:

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP2/Documentation/EvenOdd_Output.PNG) 


**Configurations/ steps followed:**

* Install intelliJ in cloudera 

* using terminal open the ide by giving - command "./idea.sh" by moving into bin folder of the intelliJ.

* Opened the given source code.

* Updated Pom.xml file with the existing java version in inteliji-maven.

* Created Sample word document as a input file and run the given code for word count.

* Created another java class file for evenodd and write the logic in map phase function to execute the evenodd numbers.

* Now create one sample evenodd input file.

* Pushed the data to Hadoop and executed the code.

**Limitations:**

* Error faced while launching the eclipse and then tried with intelij.

* Errors while executing java version in maven pom.xml file, but solved by updating pom.xml file.

**References:**

1. https://www.youtube.com/watch?v=kF-63_2e1Kk
2. http://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-common/CommandsManual.html
3. https://hadoopi.wordpress.com/2013/05/25/setup-maven-project-for-hadoop-in-5mn/
4. http://bradhedlund.com/2011/09/10/understanding-hadoop-clusters-and-the-network/



