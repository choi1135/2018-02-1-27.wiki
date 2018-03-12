<build>
		<finalName>netcare-lite-web</finalName>
		<resources>
			<resource>
				<directory>src/main/resources</directory>
				<filtering>true</filtering>
			</resource>
		</resources>
		<plugins>
			<plugin>
				<groupId>org.apache.tomcat.maven</groupId>
				<artifactId>tomcat7-maven-plugin</artifactId>
				<version>${plugin.tomcat7.maven.plugin.version}</version>
				<configuration>
					<port>8078</port>
					<uriEncoding>UTF-8</uriEncoding>
				</configuration>
				<dependencies>
					<dependency>
						<groupId>com.huawei.netcare</groupId>
						<artifactId>netcare-lite-config</artifactId>
						<version>${netcare.version}</version>
					</dependency>
					<dependency>
						<groupId>javax.servlet</groupId>
						<artifactId>javax.servlet-api</artifactId>
						<version>${javax.servlet-api.version}</version>
					</dependency>
					<dependency>
						<groupId>javax.servlet.jsp</groupId>
						<artifactId>jsp-api</artifactId>
						<version>${jsp.api.version}</version>
					</dependency>


				</dependencies>
			</plugin>

			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-war-plugin</artifactId>
				<version>${plugin.maven.war.plugin.version}</version>
				<configuration>
					<warSourceExcludes>**/*.js,**/*.css</warSourceExcludes>
					<webResources>
						<resource>
							<directory>src/main/webapp</directory>
							<includes>
								<include>**/*.min.js</include>
								<include>**/*.min.css</include>
								<include>**/*-min.js</include>
								<include>**/*-min.css</include>
								<include>**/p5_WDM_Name.js</include>
								<include>**/networkRiskWdmTrail.js</include>
								<include>**/fuzzycomplete.js</include>
							</includes>
						</resource>
					</webResources>
					<overlays>
						<overlay>
							<groupId>com.huawei.netcare</groupId>
							<artifactId>netcare-res</artifactId>
							<includes>
								<include>static/**</include>
							</includes>
						</overlay>
					</overlays>
				</configuration>
			</plugin>

			<plugin>
				<groupId>net.alchim31.maven</groupId>
				<artifactId>yuicompressor-maven-plugin</artifactId>
				<version>1.3.0</version>
				<executions>
					<execution>
						<phase>prepare-package</phase>
						<goals>
							<goal>compress</goal>
						</goals>
					</execution>
				</executions>
				<configuration>
					<!-- 是否跳过压缩 -->
					<skip>false</skip>
					<!-- 读取js,css文件采用UTF-8编码 -->
					<encoding>UTF-8</encoding>
					<!-- 不显示js可能的错误 -->
					<jswarn>false</jswarn>
					<!-- 若存在已压缩的文件，会先对比源文件是否有改动。有改动便压缩，无改动就不压缩 -->
					<force>false</force>
					<!-- 在指定的列号后插入新行 -->
					<linebreakpos>-1</linebreakpos>
					<!-- 压缩之前先执行聚合文件操作 -->
					<preProcessAggregates>true</preProcessAggregates>
					<!-- 压缩后保存文件后缀 -->
					<nosuffix>true</nosuffix>
					<suffix>.min</suffix>
					<!-- 压缩js和css文件 -->
					<includes>
						<include>**/*.js</include>
						<include>**/*.css</include>
					</includes>
					<!-- 以下目录和文件不会被压缩 -->
					<excludes>
						<exclude>static/**/*.*</exclude>
						<exclude>**/*.min.js</exclude>
						<exclude>**/*.min.css</exclude>
						<exclude>**/*-min.js</exclude>
						<exclude>**/*-min.css</exclude>
						<exclude>**/p5_WDM_Name.js</exclude>
						<exclude>**/networkRiskWdmTrail.js</exclude>
						<exclude>**/fuzzycomplete.js</exclude>
					</excludes>

				</configuration>
			</plugin>

		</plugins>
	</build>