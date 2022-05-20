# chatting_server
채팅용 Webflux server 입니다.

<br><br>
## Websocket Document


### Socket 연결 
URI : 
<code><b>/chatting/rs</b></code> 

<br><br>
 ### Chatting방 채팅 전송

> Request
<pre>
{
  "type" : "CHAT_MESSAGE",
  "payload" : {
      "roomId":"비트코인",
      "user" : {
          "username":"222"
          "userId": 4,
          "avatar":"//ssl.gstatic.com/accounts/ui/avatar_2x.png"
      },
    "message":"zxcv"
  }
}

</pre>
<br><br>
> Responses
<pre>
{
    "type": "CHAT_MESSAGE",
    "payload": {
        "roomId": "비트코인",
        "user": {
            "username": "222",
            "userId": 4,
            "avatar": "//ssl.gstatic.com/accounts/ui/avatar_2x.png"
        },
        "message": "zxcv"
    },
    "id": 5,
    "timestamp": 1652746642008
}</code></pre>
<br><br>

<br><br>


