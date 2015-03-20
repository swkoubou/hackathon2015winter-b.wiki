# Socket.IO Reference
ルームはロビーとゲーム毎に存在する。  
複数のルームに入ることはできず、ルームを移動した場合は元いたルームから自動的に抜ける。  
切断時は自動的にルームから抜ける。

[emit (Client -> Server)](#emit (Client -> Server))
- [emit#join-robby](#emit#join-robby)
- [Emit#call-game](#Emit#call-game)
- [Emit#join-game](#Emit#join-game)
- [emit#start-game](#emit#start-game)

[on (Server -> Client)](#on (Server -> Client))
- [on#join-room](#on#join-room)
- [on#leave-room](#on#leave-room)
- [on#called-game](#on#called-game)
- [on#start-game](#on#start-game)

[Object](#Object)
- [Game](#Game)
- [User](#User)
- [Block](#Block)

## emit (Client -> Server)
必ず以下の何れかのコールバックが帰ってくる

~~~
成功時:
{
  status: "success",
  messege: "message",
  ...
}
~~~

~~~
ユーザのリクエストパラメータや状態がInvalid:
{
  status: "error",
  messege: "message",
  ...
}
~~~

~~~
サーバエラー:
{
  status: "server error",
  messege: "message",
  ...
}
~~~

### emit#join-robby
ロビーに入る。

~~~
request: {}

response: 
{
  status: "success",
  message: "joined robby",
  roomId: "0000",
  roomType: "robby"
}
~~~

### Emit#call-game
ゲームルームを作成し、対戦相手を招待する。  
ゲームスタートしないとゲームオブジェクトにユーザは追加されず、ゲームの初期化もされない。

~~~
request:
{
  targetUsername: "swk_infolecture"
}

response:
{
  status: "success",
  message: "joined game room",
  roomId: "550c450ab965015c1ded0cca",
  robbyType: "game",
  game: [Game](#Game)
}
~~~

### Emit#join-game
ゲームルームに参加する。

~~~
request:
{
  gameId: "550c450ab965015c1ded0cca"
}

response:
{
  status: "success",
  message: "joined game room",
  roomId: "550c450ab965015c1ded0cca",
  roomType: "game",
  game: Game
}
~~~

### emit#start-game
ゲームを始める。  
ゲームルームに入っており、ルーム内にユーザが2人居る必要がある。

~~~
request:
{
  gameLimitSeconds: 5000,
  delaySeconds: 20
}

response: 
{
  status: "success",
  message: "game start!",
  game: Game
}
~~~

|name|default|description|
|:---|------:|:----------|
|gameLimitSeconds|5000|ゲームの制限時間(秒)|
|delaySeconds|20|現在時刻からゲーム開始までのディレイ時間(秒)|


## on (Server -> Client)

### on#join-room
自分の居るルームに誰かがjoinしたら発生する。

~~~
response:
{
  username: "JohnNakazawa",
  roomId: "0000",
  roomType: "robby"
}
~~~

### on#leave-room
自分の居るルームから誰かがleaveしたら発生する。

~~~
response:
{
  username: "JohnNakazawa",
  roomId: "0000",
  roomType: "robby"
}
~~~

### on#called-game
ゲームの招待されたら発生する。

~~~
response:
{
  gameId: "550c450ab965015c1ded0cca",
  callerUsername: "JohnNakazawa"
}
~~~

### on#start-game
今居るゲームルームのゲームがスタートしたら発生する。

~~~
response:
{
  game: Game
}
~~~

## Object
詳しくは `lib/model/` を参照。

### Game

~~~
{
  _id: "550c450ab965015c1ded0cca",
  blockLineTypeNum: 3,
  ojamaMaxNum: 10,
  stageHeight: 10,
  stageWidth: 10,
  status: "pending",
  users: [{
    user: User,
    score: 0,
    blocks: [Block]
  }],
  startTime: "2015-03-20T16:24:26.559Z",
  endTime: "2015-03-20T21:24:26.559Z",
  createdAt: "2015-03-20T16:04:26.559Z"
}
~~~

### User

~~~
{
  _id: "550bde8bbbf8aa9c1bcb327f",
  name: "JohnNakazawa",
  status: "playing",
  game: "550c450ab965015c1ded0cca",
  createdAt: "2015-03-20T08:47:07.070Z"
}
~~~

### Block

~~~
{
  _id: "550c46b0b965015c1ded0d2f",
  lineType1: 1,
  lineType2: 2,
  type: "normal"
}
~~~