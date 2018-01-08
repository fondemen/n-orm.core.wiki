# Requirements #

You need to have installed:
  * [Java](http://java.sun.com) JDK v.1.8
  * [git](https://www.git-scm.org) in case you want sources
  * [maven 3](http://maven.apache.org/) for building the project and work with it
  * [the AspectJ compiler](http://www.eclipse.org/aspectj) in case you don't want to work with maven

# Sample Project #

A standalone configured project [is available](https://github.com/fondemen/n-orm.sample).
Check different branches for the different possible data stores (mongo, hbase-1, redis).

Once you have it, cd into the main folder and run `mvn test` to see it at work. The first time, it may take a while as many different libraries are to be downloaded.

Otherwise, you can open it as an [Eclipse](http://www.eclipse.org/) project with the [m2eclipse](http://m2eclipse.sonatype.org/) and [AspectJ](http://www.eclipse.org/ajdt/) plugins enabled. In case you miss those plugins, you may find them in the Eclipse market: use menu Help / Eclipse marketplace ; you can search for "maven integration for eclipse" to get m2eclipse installed, and "AspectJ" to get the AJDT installed. Now, checkout the [sample project](https://github.com/fondemen/n-orm.sample) from the desired branch. For obscure reasons, once imported, you may need to clean the project by invoking menu Project/clean. Once the project is OK, you can run the tests in src/test/java by right-clicking on the latter folder, and invoking menu Run as / JUnit test.

# Compiling from sources #

This part is optional.

Once git is installed, you can get the sources by executing the following command:

```
git clone https://github.com/fondemen/n-orm.core/ n-orm
git clone https://github.com/fondemen/n-orm.hbase/ n-orm.hbase # in case you want hbase support
git clone https://github.com/fondemen/n-orm.mongo/ n-orm.mongo # in case you want mongo support
git clone https://github.com/fondemen/n-orm.redis/ n-orm.redis # in case you want redis support
```

Before compiling, you need to run all database you want to compile n-orm for: hbase, mongo and redis.

Once you have downloaded the sources, the project can be compiled using maven:

```
cd n-orm.core ; mvn clean install
cd n-orm.hbase ; mvn clean install # in case you want hbase support
cd n-orm.mongo ; mvn clean install # in case you want mongo support
cd n-orm.redis ; mvn clean install # in case you want redis support
```

This operation may take a long time the first time as numerous libraries need to be downloaded from maven central.

If the compilation process is OK and if tests pass, n-orm will be available in your local maven repository. Jars are available in the `storage/target` folders of n-orm.core and norm.XXX.

## Updating project ##

Sources for new releases of the project may be obtained by merely invoking `git pull` in the different n-orm.XXX folders.

Once updated, you need to compile again.

# Using n-orm #

Usage of maven is highly recommended (see next chapter). If you prefer to use [ant](http://ant.apache.org/), give a try to [ivy](http://ant.apache.org/ivy/), and edit this page to share your experience ;-). However, if you don't want to use maven, here is some more information you need to be aware of.

n-orm makes use of [aspect-oriented programming](http://en.wikipedia.org/wiki/Aspect-oriented_programming), and more specifically of [AspectJ](http://www.eclipse.org/aspectj), which requires your project to obey some particular rules.

Aspect-oriented programming is a mean to integrate new behavior into existing code. One may see it as some (very special) kind of patch mechanism that works according to the semantics of the language (Java in our case) instead of depending on line numbers (even though this view is very raw and restrictive).

In order to work as expected, your data model, made of annotated Java classes, needs to be "exposed" to the n-orm aspects. To do so, the easier is to use the [ajc tool](http://www.eclipse.org/aspectj/doc/released/devguide/ajc-ref.html) instead of the javac tool to compile your data classes. Most javac options are available in the ajc tool so that you do not need to change the way you work too much. Just set the `-aspectpath` option to the [n-orm jar](https://oss.sonatype.org/content/groups/public/com/googlecode/n_orm/storage/0.0.1-SNAPSHOT/) (e.g. `-aspectpath lib/storage-0.0.1-20110930.163102-87.jar`) not forgetting dependencies (see [storage](https://github.com/fondemen/n-orm.sample/blob/master/pom.xml) and [parent-aspect](https://github.com/fondemen/n-orm.core/blob/master/parent-aspect/pom.xml) POMs for all dependencies). Note that the n-orm jars also have all to to be in your classpath both at compile-time and runtime, together with dependencies.

To simplify jar management a bit, you can create a jar with full n-orm capabilities and including its dependencies by compiling it using the following command:

```
cd n-orm.hbase #(or n-orm.mongo or n-orm.redis)
mvn assembly:single
```

Jar is then available under `hbase/target/hbase-hbase-//HBASE-version//-n-orm-//N-ORM-version//-jar-with-dependencies.jar`. This jar can be used for compiling (using the aspectpath option) and running (as part of the classpath) time.

# Using n-orm with maven #

No project archetype is developed so far. The easiest is to inspire yourself from the different POMs for the sample project: for [HBase](https://github.com/fondemen/n-orm.sample/blob/hbase-1/pom.xml), [Mongo](https://github.com/fondemen/n-orm.sample/blob/mongo/pom.xml), and [Redis](https://github.com/fondemen/n-orm.sample/blob/redis/pom.xml).

To use n-orm in your maven project, just add the following lines in your pom.xml file:

```
       <dependencies>
                <dependency>
                        <groupId>com.googlecode.n_orm</groupId>
                        <artifactId>storage</artifactId>
                        <version>${n-orm.version}</version>
                        <type>jar</type>
                        <scope>compile</scope>
                </dependency>
        </dependencies>
        <repositories>
                <repository>
                        <id>org.sonatype.oss.public</id>
                        <name>OSS public</name>
                        <url>http://oss.sonatype.org/content/groups/public</url>
                </repository>
        </repositories>
```

Latest n-orm version is visible in [the parent pom](https://github.com/fondemen/n-orm.core/blob/master/pom.xml). Either add a property to your POM, or replace `${n-orm.version}` by the version you want. An example is `0.0.1-SNAPSHOT`.

The `repository` part makes you avoid downloading sources and compiling.

In addition, you need [AspectJ](http://www.eclipse.org/aspectj) to be enabled in the project where resides the data model. You thus need to use the [AspectJ plugin for maven](http://mojo.codehaus.org/aspectj-maven-plugin/) and weave your project with the aspects defined in the [storage](https://github.com/fondemen/n-orm.core/blob/master/storage/) project. Again, improve your pom.xml by adding:

```
	<build>
		<plugins>
			<plugin>
				<groupId>org.codehaus.mojo</groupId>
				<artifactId>aspectj-maven-plugin</artifactId>
				<version>1.8</version>
				<configuration>
					<source>1.6</source>
					<target>1.6</target>
					<complianceLevel>1.6</complianceLevel>
					<aspectLibraries>
						<aspectLibrary>
							<groupId>com.googlecode.n_orm</groupId>
							<artifactId>storage</artifactId>
						</aspectLibrary>
					</aspectLibraries>
				</configuration>
				<executions>
					<execution>
						<goals>
							<goal>compile</goal>      <!-- use this goal to weave all your main classes -->
							<goal>test-compile</goal>  <!-- use this goal to weave all your test classes -->
						</goals>
					</execution>
				</executions>
			</plugin>
		</plugins>
	</build>
```

To [[ n-orm/hbase | work with HBase ]], you need to add one more dependency:

```
                <dependency>
                        <groupId>com.googlecode.n_orm</groupId>
                        <artifactId>hbase</artifactId>
                        <version>hbase-${hbase.version}-n_orm-${n-orm.version}</version>
                        <type>jar</type>
                        <scope>compile</scope>
                </dependency>
```

# First data model #

The easiest way to learn how to write a data model is to read the tests:
* A data model is given in [BookStore](https://github.com/fondemen/n-orm.sample/blob/master/src/main/java/com/googlecode/n_orm/sample/businessmodel/BookStore.java), [Book](https://github.com/fondemen/n-orm.sample/blob/master/src/main/java/com/googlecode/n_orm/sample/businessmodel/Book.java) and [Novel](https://github.com/fondemen/n-orm.sample/blob/master/src/main/java/com/googlecode/n_orm/sample/businessmodel/Novel.java).
* Sample usages given in the [BasicTest](https://github.com/fondemen/n-orm.sample/blob/master/src/test/java/com/googlecode/n_orm/sample/businessmodel/BasicTest.java) test

The [[DataModel]] article may also be helpful.

# Selecting a store #

Once your data model is created, you need to state in which [store](https://fondemen.github.io/n-orm/storage/apidocs/com/googlecode/n_orm/storeapi/Store.html) your persisting elements are to be stored and retrieved from. This is merely done by placing a `store.properties` file in the CLASSPATH. Stores are defined at package level, and should be placed in the package of your data model. For instance, the store for class `com.mycompany.myproject.mycomponent.MyClass` will be searched in `com/mycompany/myproject/mycomponent/store.properties` anywhere in the CLASSPATH. If this resource is not found, it will the be searched in:
1. `com/mycompany/myproject/store.properties`,
2. `com/mycompany/store.properties`,
3. `com/store.properties` and
4. `store.properties`

Available stores are the following:<br>
<table><tr><td>Store</td><td>Description</td><td><code>store.properties</code></td></tr>
<tr><td><a href='https://fondemen.github.io/n-orm.core/storage/apidocs/com/googlecode/n_orm/memory/Memory.html'>Memory</a></td><td>Simple in-memory store ; nice for testing. Not serialized, i.e. looses all its data as soon as the JVM stops.</td><td><pre><code>class=com.googlecode.n_orm.memory.Memory
singleton=INSTANCE</code></pre>
</td></tr>
<tr><td><a href='https://fondemen.github.io/n-orm.hbase/hbase/apidocs/com/googlecode/n_orm/hbase/Store.html'>HBase</a> - <a href='https://fondemen.github.io/n-orm.hbase/hbase/apidocs/com/googlecode/n_orm/hbase/HBase.html'>alternative</a> - see <a href='https://github.com/fondemen/n-orm.hbase'>HBase driver</a></td><td>HBase store. Versions available are to be found from the in the <a href='https://oss.sonatype.org/content/groups/public/com/googlecode/n_orm/hbase/'>maven repository</a>, e.g. 1.0.1.1 (binary-compatible with any 1.0 version). If you need another client version, change property `hbase.version` in <a href='https://github.com/fondemen/n-orm.hbase/blob/master/hbase-test-deps/pom.xml'>hbase-test-deps</a> and <a href='https://github.com/fondemen/n-orm.hbase/blob/master/hbase/pom.xml'>hbase </a> POMs, and compile as described above. In some case, that work is already done in a branch of the <a href='https://github.com/fondemen/n-orm.hbase'>HBase driver project</a>.</td><td><pre><code>class=<a href='https://fondemen.github.io/n-orm.hbase/hbase/apidocs/com/googlecode/n_orm/hbase/Store.html'>com.googlecode.n_orm.hbase.Store</a></code><i> or </i><code><a href='https://fondemen.github.io/n-orm.hbase/hbase/apidocs/com/googlecode/n_orm/hbase/HBase.html'>com.googlecode.n_orm.hbase.HBase</a>
static-accessor=getStore
1=</code><i>comma-separated HBase and Hadoop locations (e.g. <code>/usr/lib/hbase,/usr/lib/hadoop</code>)</i><code>
compression=</code><i>none, gz, lzo, or snappy (if installed on you cluster) ; if omitted, it is assumed 'none' ; see <a href='http://hbase.apache.org/book/perf.configurations.html#perf.compression'>HBase documentation</a></i><code>
forceCompression=</code><i>true or false ; makes it possible for existing tables to be changed their compressor in case it's not that one defined by the compression parameter</i><code>
scanCaching=</code><i>the number of elements downloaded from the base while searching ; default value is 1 ; see <a href='http://hbase.apache.org/book/perf.reading.html#perf.hbase.client.caching'>HBase documentation</a></i></pre>
Check the <a href='https://fondemen.github.io/n-orm.hbase/hbase/apidocs/com/googlecode/n_orm/hbase/Store.html'>javadoc</a> for more options (see setter methods ; same options hold for the com.googlecode.n_orm.hbase.HBase driver)</td></tr>
<tr><td><a href='https://fondemen.github.io/n-orm.mongo/mongoDB/apidocs/com/googlecode/n_orm/mongo/MongoStore.html'>Mongo</a> - see <a href='https://github.com/fondemen/n-orm.mongo'>Mongo driver</a></td><td>Driver for Mongo.</td><td><pre><code>class=com.googlecode.n_orm.mongo.MongoStore
host=</code><i>server host (e.g. localhost)</i><code>
port=</code><i>server port (e.g.  27017)</i><code>
db=</code><i>database name</i></pre></td></tr><tr><td><a href='https://fondemen.github.io/n-orm.redis/redis/apidocs/index.html?com/googlecode/n_orm/redis/RedisStore.html'>Redis</a> - see <a href='https://github.com/fondemen/n-orm.redis'>Redis driver</a></td><td>Based upon <a href='https://github.com/xetorthio/jedis'>Jedis</a> 2. Only tested for Redis standalone.</td><td><pre><code>class=com.googlecode.n_orm.redis.RedisStore
static-accessor=getStore
1=</code><i>server host (e.g. localhost)</i><code>
2=</code><i>server port (e.g.  6379)</i></pre></td></tr></table>

# How many stores ? #

Of course, different [persisting](https://fondemen.github.io/n-orm.core/storage/apidocs/index.html?com/googlecode/n_orm/Persisting.html) classes can have a given store. You can put them all together in the same package, or in different sub-packages of the same package, or in completely different packages. This means that you might need to set more than one `store.properties` files. Anyway, the targeted store will be the same provided you supply the same values in all those files (e.g. `1` or `host`).

To help you manage stores, another mean is to reference a `store.properties` within a `store.properties` using the `as-for-package` property. As an example, if you want classes of package `a.c` to have the same store as for classes of package `a.b`, just state the following in `a/c/store.properties`:
```
as-for-package=a.b
```
Any other property within such file will be merely ignored.