# DataX v202209_xugu 适配手册

github源码地址 https://github.com/Roger0917/DataX/tree/datax_v202209_xugu

## 1. data-all模块修改

### 1.1 package.xml 添加xugureader和xuguwriter的打包配置

```xml
<fileSet>
    <directory>xugureader/target/datax/</directory>
    <includes>
        <include>**/*.*</include>
    </includes>
    <outputDirectory>datax</outputDirectory>
</fileSet>
```

### 1.2 根pom.xml 添加模块
```xml
 <module>xugureader</module>
 <module>xuguwriter</module>
```

## 2. plugin-rdbms-util模块修改

### 2.1 修改DataBaseType.java

添加虚谷数据库类型
```java
Xugu("xugu","com.xugu.cloudjdbc.Driver");
```
appendJDBCSuffixForReader方法添加虚谷数据库jdbc串逻辑
```java
case Xugu:
     break;
```
appendJDBCSuffixForWriter方法添加虚谷数据库jdbc串逻辑
```java
case Xugu:
     break;
```
formatPK方法添加虚谷数据库逻辑

```java
 case Xugu:
    if (splitPk.length() >= 2 && splitPk.startsWith("`") && splitPk.endsWith("`")) {
        result = splitPk.substring(1, splitPk.length() - 1).toLowerCase();
    }
    break;
```
quoteColumnName方法添加虚谷数据库逻辑

```java
case Xugu:
     break;
```
添加虚谷jdbc串正则表达式
```java
private static Pattern xuguPattern = Pattern.compile("jdbc:xugu://(.+):\\d+/.+");
```
parseIpFromJdbcUrl方法添加虚谷的处理
```java
Matcher xugu = xuguPattern.matcher(jdbcUrl);
    if (xugu.matches()) {
        return xugu.group(1);
    }
```
## 3. 添加xugureader插件

## 3.1 添加源码
Constant.java

```java
public class Constant {

    public static final int DEFAULT_FETCH_SIZE = 1024;

}
```
XuguReader.java
```java
public class XuguReader extends Reader {

	private static final DataBaseType DATABASE_TYPE = DataBaseType.Xugu;

	public static class Job extends Reader.Job {
		private static final Logger LOG = LoggerFactory
				.getLogger(Job.class);

		private Configuration originalConfig = null;
		private CommonRdbmsReader.Job commonRdbmsReaderJob;

		@Override
		public void init() {
			this.originalConfig = super.getPluginJobConf();

			dealFetchSize(this.originalConfig);

			this.commonRdbmsReaderJob = new CommonRdbmsReader.Job(
					DATABASE_TYPE);
			this.commonRdbmsReaderJob.init(this.originalConfig);
		}

        @Override
        public void preCheck(){
            init();
            this.commonRdbmsReaderJob.preCheck(this.originalConfig,DATABASE_TYPE);
        }

		@Override
		public List<Configuration> split(int adviceNumber) {
			return this.commonRdbmsReaderJob.split(this.originalConfig,
					adviceNumber);
		}

		@Override
		public void post() {
			this.commonRdbmsReaderJob.post(this.originalConfig);
		}

		@Override
		public void destroy() {
			this.commonRdbmsReaderJob.destroy(this.originalConfig);
		}

		private void dealFetchSize(Configuration originalConfig) {
			int fetchSize = originalConfig.getInt(
					com.alibaba.datax.plugin.rdbms.reader.Constant.FETCH_SIZE,
					Constant.DEFAULT_FETCH_SIZE);
			if (fetchSize < 1) {
				throw DataXException
						.asDataXException(DBUtilErrorCode.REQUIRED_VALUE,
								String.format("您配置的 fetchSize 有误，fetchSize:[%d] 值不能小于 1.",
										fetchSize));
			}
			originalConfig.set(
					com.alibaba.datax.plugin.rdbms.reader.Constant.FETCH_SIZE,
					fetchSize);
		}
	}

	public static class Task extends Reader.Task {

		private Configuration readerSliceConfig;
		private CommonRdbmsReader.Task commonRdbmsReaderTask;

		@Override
		public void init() {
			this.readerSliceConfig = super.getPluginJobConf();
			this.commonRdbmsReaderTask = new CommonRdbmsReader.Task(
					DATABASE_TYPE ,super.getTaskGroupId(), super.getTaskId());
			this.commonRdbmsReaderTask.init(this.readerSliceConfig);
		}

		@Override
		public void startRead(RecordSender recordSender) {
			int fetchSize = this.readerSliceConfig
					.getInt(com.alibaba.datax.plugin.rdbms.reader.Constant.FETCH_SIZE);

			this.commonRdbmsReaderTask.startRead(this.readerSliceConfig,
					recordSender, super.getTaskPluginCollector(), fetchSize);
		}

		@Override
		public void post() {
			this.commonRdbmsReaderTask.post(this.readerSliceConfig);
		}

		@Override
		public void destroy() {
			this.commonRdbmsReaderTask.destroy(this.readerSliceConfig);
		}

	}

}
```
XuguReaderErrorCode.java
```java
public enum XuguReaderErrorCode implements ErrorCode {
    ;
    private final String code;
    private final String description;

    private XuguReaderErrorCode(String code, String description) {
        this.code = code;
        this.description = description;
    }

    @Override
    public String getCode() {
        return this.code;
    }

    @Override
    public String getDescription() {
        return this.description;
    }

    @Override
    public String toString() {
        return String.format("Code:[%s], Description:[%s]. ", this.code,
                this.description);
    }
}
```
## 3.2 xugureader模块 pom.xml添加驱动
```xml
 <dependency>
    <groupId>com.xugu</groupId>
    <artifactId>xugu-jdbc</artifactId>
    <version>12.0.0</version>
    <scope>system</scope>
    <systemPath>${basedir}/src/main/libs/xugu-jdbc-12.0.0.jar</systemPath>
 </dependency>
```
## 4. 添加xuguwriter插件

## 4.1 添加源码
XuguWriter.java
```java
public class XuguWriter extends Writer {
	private static final DataBaseType DATABASE_TYPE = DataBaseType.Xugu;

	public static class Job extends Writer.Job {
		private Configuration originalConfig = null;
		private CommonRdbmsWriter.Job commonRdbmsWriterJob;

        public void preCheck() {
            this.init();
            this.commonRdbmsWriterJob.writerPreCheck(this.originalConfig, DATABASE_TYPE);
        }

        @Override
		public void init() {
			this.originalConfig = super.getPluginJobConf();
			this.commonRdbmsWriterJob = new CommonRdbmsWriter.Job(
					DATABASE_TYPE);
			this.commonRdbmsWriterJob.init(this.originalConfig);
		}

		@Override
		public void prepare() {
			this.commonRdbmsWriterJob.prepare(this.originalConfig);
		}

		@Override
		public List<Configuration> split(int mandatoryNumber) {
			return this.commonRdbmsWriterJob.split(this.originalConfig,
					mandatoryNumber);
		}

		@Override
		public void post() {
			this.commonRdbmsWriterJob.post(this.originalConfig);
		}

		@Override
		public void destroy() {
			this.commonRdbmsWriterJob.destroy(this.originalConfig);
		}

	}

	public static class Task extends Writer.Task {
		private Configuration writerSliceConfig;
		private CommonRdbmsWriter.Task commonRdbmsWriterTask;

		@Override
		public void init() {
			this.writerSliceConfig = super.getPluginJobConf();
			this.commonRdbmsWriterTask = new CommonRdbmsWriter.Task(DATABASE_TYPE);
			this.commonRdbmsWriterTask.init(this.writerSliceConfig);
		}

		@Override
		public void prepare() {
			this.commonRdbmsWriterTask.prepare(this.writerSliceConfig);
		}

		public void startWrite(RecordReceiver recordReceiver) {
			this.commonRdbmsWriterTask.startWrite(recordReceiver,
					this.writerSliceConfig, super.getTaskPluginCollector());
		}

		@Override
		public void post() {
			this.commonRdbmsWriterTask.post(this.writerSliceConfig);
		}

		@Override
		public void destroy() {
			this.commonRdbmsWriterTask.destroy(this.writerSliceConfig);
		}

		@Override
		public boolean supportFailOver(){
			String writeMode = writerSliceConfig.getString(Key.WRITE_MODE);
			return "replace".equalsIgnoreCase(writeMode);
		}

	}

}
```

XuguWriterErrorCode.java

```java
public enum XuguWriterErrorCode implements ErrorCode {
	;

	private final String code;
	private final String describe;

	private XuguWriterErrorCode(String code, String describe) {
		this.code = code;
		this.describe = describe;
	}

	@Override
	public String getCode() {
		return this.code;
	}

	@Override
	public String getDescription() {
		return this.describe;
	}

	@Override
	public String toString() {
		return String.format("Code:[%s], Describe:[%s]. ", this.code,
				this.describe);
	}
}
```

## 4.2 xuguwriter模块 pom.xml添加驱动
```xml
 <dependency>
    <groupId>com.xugu</groupId>
    <artifactId>xugu-jdbc</artifactId>
    <version>12.0.0</version>
    <scope>system</scope>
    <systemPath>${basedir}/src/main/libs/xugu-jdbc-12.0.0.jar</systemPath>
 </dependency>
```
## 5. 添加xugureader和xuguwriter插件使用说明

详细使用文档参考github上项目源码里 xugureader/doc/xugureader.md和xuguwriter/doc/md和xuguwriter.md
