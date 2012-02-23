# Apache Jmeter

Apache JMeter is open source software, a 100% pure Java application designed to load test functional behavior and measure performance. It was originally designed for testing Web Applications but has since expanded to other test functions.

Apache JMeter may be used to test performance both on static and dynamic resources (files, Servlets, Perl scripts, Java Objects, Data Bases and Queries, FTP Servers and more). It can be used to simulate a heavy load on a server, network or object to test its strength or to analyze overall performance under different load types. You can use it to make a graphical analysis of performance or to test your server/script/object behavior under heavy concurrent load.

We have developed a Jmeter plugin to apply load to Cassandra.  This plugin acts as a client of Cassandra and can send requests over either Astayanax or Thrift.  The plugin is fully configurable.

Getting started
It is best to create your Cassandra Jmeter experiment on a laptop or desktop.  As a 100% Java application Jmeter runs on OS X, Windows and Linux.   Having created the Cassandra Jmeter jar, copy it to directory lib/ext on your laptop.  From the Jmeter home directory run bin/jmeter.  This will bring up the initial screen

 
[[/images/jmeter_cass_zero.jpg]]

# Setup

The first step is to add a Thread Group.  This will determine how much load is applied to Cassandra.  Load is adjusted by increasing or decreasing the number of threads in the thread group.

After creating the thread group you can confirm that the Cassandra JMeter plugin has been loaded correctly.  Select the Thread Group, right click and a pull down menu will appear. Select Add, then Sampler.  The 7 Cassandra Samplers should be included in the list.  See the screenshot below.

[[/images/jmeter_thread.jpg]]

The fist step in a Cassandra JMeter experiment is selecting the CassandraProperties.  This defines how Jmeter will communicate with the Cassandra cluster.  Again right click the Thread Group -> Add -> Config Element -> CassandraProperties.  Lets walk through the example screenshot

Important note - when changing the values in these fields click the downarrow button on the left and select Edit.  You can then enter the required value.  You cannot enter the value directly.


* **cassandraServers** defines the Cassandra server names JMeter will communicate with, these can be IP addresses or fully qualified names.  You need to also include the rpc_port (as defined in cassandra.yaml) on which Cassandra is listening for Thrift clients - in this example 7102.  Format is <server_name>:<port>.  You do not have to list all the servers in the cluster, one is the minimum requirement.  THis list is essentially the co-ordinators that will be used.

* **clientType** defines the communication protocol, this can be Astyanax or Thrift.  For Astyanax as in the example below enter com.netflix.jmeter.connections.AstyanaxConnection.  For Thrift use com.netflix.jmeter.connections.thrift.ThriftConnection. 

* **clusterName** is the cluster name as defined by field cluster_name in the cassandra.yaml file

* **keyspace** is the keyspace in the cluster to send all requests.  Note this means that each thread group can only send load to a single keyspace.  It can, however, send load to different Column Families within a keyspace.

* **maxConnsPerHost** - for each server listed in the cassandraServers field JMeter will extablish this number of connections.  For example if there are 6 servers in the list and maxConnsPerHost is set to 10 then a maximum of 60 connections will be extablished.  You can test how many have actually been established using netstat -a

* **readConsistency / writeConsistency**  This determines what consistency level to use for reads abd writes to the cluster.  If Astyanax is selected in clientType then it must be one of:

    CL_ONE Get confirmation from a single node (fastest) 
    CL_TWO Get confirmation from 2 nodes
    CL_THREE Get confirmation from 3 nodes
    CL_QUORUM Get confirmation from the majority of nodes (don't use in multiregion) 
    CL_EACH_QUORUM In multiregional get confirmation from quarum in each region 
    CL_LOCAL_QUORUM In multiregional get confirmation from quarum in current region only
    CL_ALL Get confirmation from all replicas

If Thrift is selected the equivalent options are ONE, TWO, THREE, QUORUM, EACH_QUORUM, LOCAL_QUORUM, ALL

[[/images/cass_properties.jpg]]

Once the CassandraProperties have been setup we are ready to start reading and writing the Cassandra cluster.  Let's start with PUTs, there are 3 options here, PUT, COMPOSITE_PIT and BATCH_PUT

# User defined data

Often we want to load specific data into or get a specific row from cluster.  This is achieved using a CSV file.  As usual right click on Thread Group -> Add -> Config Element -> CSV Data Set Config.  

See the screenshot below where first we specify the file to take the data from and the layout of this file.  By default fields are seperated by a comma but this can be <tab>, <space> etc.  Here we are saying each line of the file wiki_example.csv contains a rowid and the value to place in this row.   

The file wiki_example.csv must exist in the JMeter home directory.  Its format would be something like

    1,my_data_aaa
    2,my_data_bbb
    3,my_data_ccc
    ...


Each time the CSV Data Set is encountered in the experiment by a thread s single line will be read and two variables called ${rowid} and ${value} will be loaded.  Each thread gets its own copy of these variables.  


The sharing mode determines how the file is shared.  Recycle on EOF and Stop thread on EOF determine what to do when the file is exhausted.

[[/images/cass_csv.jpg]]

# Put

Again right click on Thread Group -> Add -> Sampler -> Cassandra Put

Looking at the screen shot below the following fields are required

* ColumnFamily specifies which column family to send the request to

* ROW KEY specifies the row key to use.  This can be a random variable as specified here, constant text or a JMeter variable either generated by a bean shell or read from a csv file.  In the example below we have used a variable ${rowid} read from the csv example above.

* COLUMN NAME the name of the column to insert again random, constant or JMeter variable.  In the example below we have chosen a Random value

* COLUMN VALUE the value to store for this column, random, constant or JMeter variable.  In the example below we have chosen a JMeter variable ${value} read from a csv file.

*Serializers - each field needs to define the Java serializer to use when communicating with Cassandra.  Selecting the serializer is very important for correct operation.   This can be one of **AsciiSerializer, BooleanSerializer, DateSerializer, BytesSerializer, CharSerializer, StringSerializer, FloatSerializer, UUIDSerializer, IntegerSerializer, DoubleSerializer, ShortSerializer, LongSerializer, BigIntegerSerializer.**

[[/images/cass_put.jpg]]

# Viewing Results

The best way to determine if your Cassandra PUT has succeeded is to add a View Results Tree listener.   As always right click Thread Group -> Add -> Listener -> View Results Tree

The View Results tree shows if each transaction suceeded or had an Error.  The result of running our Cassandra Put for a csv file with 25 entries is shown below.   On the left I have highlighted the success and in the sampler result I have highlighted the Row key used for the mutate, its column name and value.  Also highlighted is the latency in miliseconds for the transaction.

The results can also be dumped to a file for post processing if necessary

[[/images/cass_put_view.jpg]]

We can check whether the rows were inserted on the Cassandra cluster using cassandra-cli

    [default@unknown] use MemberKeySp;
    Authenticated to keyspace: MemberKeySp
    [default@MemberKeySp] list Customer;
    Using default limit of 100
    -------------------
    RowKey: 3
    => (column=266, value=746573745f646174615f646464, timestamp=1330034215605000)
    -------------------
    RowKey: 6
    => (column=59, value=746573745f646174615f676767, timestamp=1330034216403000)
    -------------------
    RowKey: 5
    => (column=610, value=746573745f646174615f666666, timestamp=1330034216138000)
    -------------------
    RowKey: 19
    => (column=924, value=746573745f646174615f747474, timestamp=1330034217553000)


# Batch Put

If we want to put multiple colums in a single row we use the Batch Put Option.  Right click Thread Group -> Add -> Sampler -> Cassandra Batch Put.  A sample screenhot is shown below

This is very similar to Put but you can specify multiple columns for the row.  The format for each column is `<column name>:<value>`

[[/images/cass_batch_put.jpg]]

View Results Tree now shows us each transaction was a Batch Put and teh Sampler result has all the column names and values

[[/images/cass_batch_put_view.jpg]]

Again cassandra-cli shows us our data was inserted correctly


    [default@unknown] use MemberKeySp;
    Authenticated to keyspace: MemberKeySp
    [default@MemberKeySp] list Customer;
    Using default limit of 100
    -------------------
    RowKey: 3
    => (column=580, value=746573745f646174615f646464, timestamp=1330036037925001)
    => (column=constant, value=746573745f646174615f646464, timestamp=1330036037925000)
    -------------------
    RowKey: 6
    => (column=628, value=746573745f646174615f676767, timestamp=1330036038190001)
    => (column=constant, value=746573745f646174615f676767, timestamp=1330036038190000)


