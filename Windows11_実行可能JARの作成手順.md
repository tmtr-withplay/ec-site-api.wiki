## 実行可能JARの作成手順
### ①実行可能JARの設定  
pom.xml に maven-jar-plugin の設定を記述し、マニフェストファイルのメインクラス指定を自動化
```
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-jar-plugin</artifactId>
				<version>3.5.0</version>
				<configuration>
					<archive>
						<manifest>
							<addClasspath>true</addClasspath>
							<mainClass>com.example.ecapp.EcappApplication</mainClass>
						</manifest>
					</archive>
				</configuration>
			</plugin>
```
### ②IntelliJ IDEAにて利用するMavenを設定  
「ファイル」⇒「設定」⇒「ビルド、実行、デプロイ」⇒「ビルドツール」⇒「Maven」⇒「Maven ホームパス(H):」を以下のように設定
```
Maven ホームパス(H):  D:\maven
```
※ このとき、インストールしているMavenのバージョンが「バージョン: 3.9.16」のように表示されることを確認すること

### ③IntelliJ IDEAにてJARファイルをビルド
画面右上部から「Maven」⇒「Maven ゴールの実行」⇒「mvn package」を選択して実行すると、以下のようにJARファイルが生成
```
target/ecapp-0.0.1-SNAPSHOT.jar
```

### ④ターミナルからのJARファイル実行
③のJARファイルの格納先ディレクトリをカレントディレクトリに変更したうえで、以下のようにコマンドを実行
```
PS C:\Users\thech> cd C:\Users\thech\OneDrive\デスクトップ\Study\Git\ec-site-api\ecapp\ecapp\target
PS C:\Users\thech> java -jar ecapp-0.0.1-SNAPSHOT.jar
```