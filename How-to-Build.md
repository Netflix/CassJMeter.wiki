1) Checkout the code from Git
   build: mvn install dependency:copy-dependencies
2) Download Apache JMeter from apache website.
2) Once the build is complete Copy the Generated Jar into ext folder
    target/CassJMeter-0.1-SNAPSHOT.jar to ~/jakarta-jmeter-2.5.1/lib/ext/cassandraJMeter.jar
3) Copy the deps found in target/dependency/ into ~/jakarta-jmeter-2.5.1/lib/