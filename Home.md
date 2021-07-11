# CoinDashBoard 프로젝트 위키

팀원: 김성하, 노연수, 안범진, 이동주, 이시은, 안지훈, 주우진

프로젝트 기간: 6/20 ~ 6/26

## 프로젝트 개요
바야흐로 대 코인시대! 정보가 난무하는 코인 시장에서 당신의 성투(성공적인 투자)를 위한 코인 정보 대시보드입니다.

저희는 Binance API로부터 코인 가격 데이터를 가져와 실시간 가격 정보 뿐만 아니라 볼린저 밴드, 1시간/1분 변동률, CCI지표, Stochastic지표, RSI지표,단순이동평균을 한눈에 보여주는 대시보드를 제작하였습니다.

이 과정에서 AWS 클라우드 컴퓨팅 서비스, Python, ElasticSearch,Spark를 활용하였습니다. 


## 프로젝트 기술 스택

- AWS
	* AWS ECS, AWS Fargate
	* AWS kinesis Data Stream,Firehose
	* AWS Glue
	* AWS EMR
	* AWS S3
	* AWS Lambda
	* AWS ElasticSearch
- Python
	* Python 3.8
	* PySpark
- ElasticSearch
	* ElasticSeach
	* Kibana
- Spark
	* Spark SQL
	* Spark Streaming
	* Spark UI
	* Zepplin
	* JupyterHub
- Slack,Notion
- Binance API
	* WebSocket Market Stream
  

## 프로젝트 아키텍쳐

<img width="874" alt="스크린샷 2021-07-10 오후 11 14 09" src="https://user-images.githubusercontent.com/61309514/125166031-a60b3200-e1d4-11eb-82e5-bda2c7931c84.png">

프로젝트 아키텍쳐는 Binance API,Producer,AWS Kinesis & Glue, Spark on AWS EMR & S3, Lamda, ElasticSearch & Kibana 섹션으로 총 6개의 섹션으로 나뉘어져 있습니다. 각 섹션은 위키 페이지에서 확인 하실 수 있습니다.

### 섹션별 위키 링크
[Binance API](https://github.com/tldms0327/CoinDashboard/wiki/1.-Binance-API)

[Producer](https://github.com/tldms0327/CoinDashboard/wiki/2.-Producer)

[AWS Kinesis & Glue](https://github.com/tldms0327/CoinDashboard/wiki/3.-AWS-Kinesis-&-Glue)

[Spark on AWS EMR & S3](https://github.com/tldms0327/CoinDashboard/wiki/4.-Spark-on-AWS-EMR-&-S3)

[Lambda](https://github.com/tldms0327/CoinDashboard/wiki/4.-Spark-on-AWS-EMR-&-S3)

[https://github.com/tldms0327/CoinDashboard/wiki/6.-ElasticSearch-&-Kibana](https://github.com/tldms0327/CoinDashboard/wiki/6.-ElasticSearch-&-Kibana)

## 프로젝트 최종 시각화
<img width="1920" alt="스크린샷 2021-06-26 오후 8 13 53" src="https://user-images.githubusercontent.com/61309514/125186139-8cfd9200-e263-11eb-930c-4cf2a06eda4c.png">

![키바나 대시보드 사진](https://user-images.githubusercontent.com/61309514/125187559-211f2780-e26b-11eb-8b59-ace924d934df.png)

![그림2](https://user-images.githubusercontent.com/61309514/125187639-8d9a2680-e26b-11eb-8d10-c6828650a12d.png)

## 프로젝트 발표 자료
발표 자료 PDF 링크 : https://drive.google.com/file/d/14YkgRYJirfiCuKU5kBZFuMeOvTPZCVxP/view?usp=sharing

발표 영상 유튜브 링크 : https://www.youtube.com/watch?v=Cy7RHdDHDjM