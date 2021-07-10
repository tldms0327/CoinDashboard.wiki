# Producer

저희는 앞서 말한 Binance에서 제공하는 Websocket Market streams 중에서 Kline/Candlestick Stream을 이용해 1분 마다 배치 형식으로 코인의 가격을 kinesis DataStream에 보내는 프로듀서를 만들었습니다

binance api에 접근해서 데이터를 kinesis로 보내는 코드는 [여기](https://github.com/tldms0327/CoinDashboard/blob/main/binance_producer/producer.py)에서 확인하실 수 있습니다.

해당 프로듀서는 aws ECS에서 도커라이즈되어 작동하였습니다. 프로듀서를 도커라이즈 한 이유는 여러 코인들의 실시간 정보를 동시에 프로듀서를 통해 받기 위함이었습니다. Binance API에서 제공하는 코드의 개수는 331개였습니다. 331개에 해당하는 코인 전체의 실시간 시세를 1개의 프로듀서가 모두 감당하기에는 너무 많다는 판단이 들어 5개의 프로듀서를 이용해 각 프로듀서 당 20개의 코인씩 담당하도록 하였습니다. 한 프로듀서는 각각 20개의 소켓을 열어 Binance api로 부터 코인의 정보를 받습니다. 

이를 위해서 저희는 프로듀서를 도커라이즈하여 컨테이너 이미지화 하였고 도커 이미지를 AWS ECS에서 AWS Fargate를 활용해 프로듀서 클러스터를 구성하였습니다. 

<img width="827" alt="스크린샷 2021-07-10 오후 9 51 26" src="https://user-images.githubusercontent.com/61309514/125163629-03998180-e1c9-11eb-923b-66c122b07214.png">

이렇게 프로듀서를 AWS Fargate 클러스터 위에서 운용하여 추후에 더 많은 코인에 대한 정보를 불러올 수 있도록 Scale up(프로듀서 당 소켓 수 증가) Scale out(컨테이너 개수 증가)이 용이한 형태로 구성하였습니다.

AWS Fargate 구성을 위한 ECS task definition은 [해당 링크](https://github.com/tldms0327/CoinDashboard/blob/main/binance_producer/ecs_task_definition.json)를 클릭 하시면 확인 하실 수 있습니다.

프로듀서와 requirements를 가지고 있는 컨테이너를 도커라이즈할 때 사용한 Dockerfile은 [해당 링크](https://github.com/tldms0327/CoinDashboard/blob/main/binance_producer/Dockerfile)에서 확인 할 수 있습니다.

Dockerfile에서 환경변수에서 Index를 다르게 함으로 다른 코인 리스트를 인자로 producer가 작동할 수 있도록 구성하였습니다. 

<br>

[참고 Github](https://github.com/tldms0327/CoinDashboard/tree/main/binance_producer) 