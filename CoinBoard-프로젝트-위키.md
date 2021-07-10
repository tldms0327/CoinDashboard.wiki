# Binance API

우선 저희 프로젝트의 데이터 소스인 Binance API에 대해 설명하겠습니다.

Binance는 세계 최대 코인 거래소로 Binance API를 통해 실시간 코인에 대한 정보를 제공합니다.
저희는 Binance에서 제공하는 Websocket Market Streams API 중 하나인 Kline/Candlestick Stream을 데이터 소스로 선택했습니다.

실시간 데이터를 얻기 위해 Restful API를 사용하기 보다는 Websocket 방식의 네트워크 통신 방법으로 데이터를 제공하는 API를 사용했습니다.

해당 API는 요청을 받으면 json 형식으로 데이터를 보내줍니다.
payload 형식은 다음과 같습니다.
<img width="487" alt="스크린샷 2021-07-10 오후 7 24 04" src="https://user-images.githubusercontent.com/61309514/125159768-6a607000-e1b4-11eb-8703-fb8679ba6333.png">

자세한 Binance API 세부 사항은 아래 Binance API 링크에서 확인 할 수 있습니다.

[Binance API Kline/Candlestick stream 링크](https://binance-docs.github.io/apidocs/spot/en/#kline-candlestick-streams)
