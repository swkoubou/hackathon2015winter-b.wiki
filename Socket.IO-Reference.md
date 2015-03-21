# Socket.IO Reference
ルームはロビーとゲーム毎に存在する。  
複数のルームに入ることはできず、ルームを移動した場合は元いたルームから自動的に抜ける。  
切断時は自動的にルームから抜ける。

[emit (Client -> Server)](#emit-client---server)
- [emit#join-lobby](#emitjoin-lobby)
- [emit#call-game](#emitcall-game)
- [emit#join-game](#emitjoin-game)
- [emit#start-game](#emitstart-game)
- [emit#swap-blocks](#emitswap-blocks)
- [emit#block-wrap-erase](#emitblock-wrap-erase)

[on (Server -> Client)](#on-server---client)
- [on#join-room](#onjoin-room)
- [on#leave-room](#onleave-room)
- [on#called-game](#oncalled-game)
- [on#start-game](#onstart-game)
- [on#swap-blocks](#onswap-blocks)
- [on#block-wrap-erase](#onblock-wrap-erase)

[Object](#object)
- [Game](#game)
- [User](#user)
- [Block](#block)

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

### emit#join-lobby
ロビーに入る。

~~~
request: {}

response: 
{
  status: "success",
  message: "joined lobby",
  users: [User],
  roomId: "0000",
  roomType: "lobby"
}
~~~

### emit#call-game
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
  users: [User],
  roomId: "550c450ab965015c1ded0cca",
  lobbyType: "game",
  game: [Game](#Game)
}
~~~

### emit#join-game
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
  users: [User],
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

### emit#swap-blocks
ブロックを入れ替える。

~~~
request:
{
  blockQuery1: { x: 1, y: 3 },
  blockQuery2, { x: 2, y: 3 }
}

response:
{
  status: "success",
  message: "blocks swapped",
  game: Game
}
~~~

### emit#block-wrap-erase
ブロックを囲んで消す。  
囲めない場合はユーザエラーを返す。

~~~
request:
{
  blockQueries: [
    { x: 0, y: 0, lineTypeIndex: 0 },
    { x: 0, y: 1, lineTypeIndex: 1 },
    { x: 1, y: 1, lineTypeIndex: 0 },
    { x: 1, y: 0, lineTypeIndex: 1 }
  ]
}

response:
{
  status: "success",
  message: "completed block wrap erased",
  game: Game
}
~~~

|name|default|description|
|:---|:------:|:----------|
|blockQueries.lineTypeIndex|-|ラインの種類 (0: ／, 1: ＼)|

## on (Server -> Client)

### on#join-room
自分の居るルームに誰かがjoinしたら発生する。

~~~
response:
{
  username: "JohnNakazawa",
  roomId: "0000",
  roomType: "lobby"
}
~~~

### on#leave-room
自分の居るルームから誰かがleaveしたら発生する。

~~~
response:
{
  username: "JohnNakazawa",
  roomId: "0000",
  roomType: "lobby"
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

### on#swap-blocks
ゲーム中に自分か相手のブロックがswapされたら発生する。

~~~
response:
{
  game: game,
  username: username,
  blockQuery1: { x: 1, y: 2 },
  blockQuery2: { x: 2, y: 2 }
}
~~~

### on#block-wrap-erase
ゲーム中に自分か相手のブロックが囲まれて消えたら発生する。

~~~
response:
{
  game: Game,
  username: 'JohnNakazawa',
  blockQueries: [
    { x: 0, y: 0, lineTypeIndex: 0 },
    { x: 0, y: 1, lineTypeIndex: 1 },
    { x: 1, y: 1, lineTypeIndex: 0 },
    { x: 1, y: 0, lineTypeIndex: 1 }
  ],
  createBlocks: [Block],
  erasedBlocks: [Block],
  erasedOjamaNum: 0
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
  lineTypes: [1, 2],
  type: "normal"
}
~~~
