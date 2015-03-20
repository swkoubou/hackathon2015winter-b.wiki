# Socket.IO Reference
ルームはロビーとゲーム毎に存在する。  
複数のルームに入ることはできず、ルームを移動した場合は元いたルームから自動的に抜ける。  
切断時は自動的にルームから抜ける。  

## emit (Client -> Server)
必ず以下の何れかのコールバックが帰ってくる

~~~
成功時:
{
  status: "success",
  messege: "message"
  ...
}
~~~

~~~
ユーザのリクエストパラメータや状態がInvalid:
{
  status: "error",
  messege: "message"
  ...
}
~~~

~~~
サーバエラー:
{
  status: "server error",
  messege: "message"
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
  game: Game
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
  game: Game,
  roomId: "550c450ab965015c1ded0cca",
  roomType: "game"
}
~~~

### emit#start-game
ゲームを始める。  
ゲームルームに入っており、ルーム内にユーザが2人居る必要がある。

~~~
request: {}

response: 
{
  status: "success",
  message: "game start!",
  game: Game
}
~~~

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

### Game

~~~
{
  _id: "550c450ab965015c1ded0cca",
  blockLineTypeNum: 3,
  createdAt: "2015-03-20T16:04:26.559Z",
  ojamaMaxNum: 10,
  stageHeight: 10,
  stageWidth: 10,
  status: "pending",
  users: [User]
}
~~~

## User
{

}