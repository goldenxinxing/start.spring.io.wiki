本地部署说明：

首先，将initializr项目下载到本地并进行本地打包部署

git clone https://xx/initializr.git
cd initializr
./mvnw clean install -Dmaven.test.skip=true
然后，将start.io项目下载到本地并打包，启动该web项目

git clone https://xxx/baseframework.start.io.git
cd baseframework.start.io
./mvnw clean install -Dmaven.test.skip=true
cd start-site
$ ../mvnw spring-boot:run