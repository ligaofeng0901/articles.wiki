```xml
<plugin>
	<groupId>com.github.wvengen</groupId>
	<artifactId>proguard-maven-plugin</artifactId>
	<configuration>
		<attach>true</attach>
		<obfuscate>true</obfuscate>
		<attachArtifactClassifier>RELEASE</attachArtifactClassifier>
		<options>
			<option>-target 1.8</option>
			<option>-dontoptimize</option>
			<option>-dontshrink</option>
			<option>-keepattributes Exceptions,InnerClasses,Signature,Deprecated,SourceFile,LocalVariable*Table,*Annotation*,Synthetic,EnclosingMethod</option>
			<option>-keep @com.baidu.dugis.common.proguard.KeepAllNotProguard class * { *; }</option>
			<option>-keep @com.baidu.dugis.common.proguard.KeepNotProguard class *</option>
			<option>-keepclassmembers class * { @com.baidu.dugis.common.proguard.KeepNotProguard &lt;fields&gt;; }</option>
			<option>-keepclassmembers class * { @com.baidu.dugis.common.proguard.KeepNotProguard &lt;methods&gt;; }</option>
			<option>-keepdirectories</option>
			<option>-applymapping ../other-module/target/proguard_map.txt</option>
		</options>
		<outjar>${project.build.finalName}-pg.jar</outjar>
		<libs>
                        <lib>${java.home}/lib/rt.jar</lib>
                </libs>
                <outputDirectory>${project.build.directory}</outputDirectory>
	</configuration>
</plugin>
```
## 配置说明
### applymapping
   使用name mapping文件，如果当前模块依赖其他模块，可配置该项，以此保证多个项目打出的jar包中名称替换的一致性。