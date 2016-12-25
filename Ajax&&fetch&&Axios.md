# JQ中自定义 Ajax 封装
>1.利用jQ封装

>  var param=JSON.stringfy{

>          向后台传送的值

> }；

 >  function myAjax(param, api_url) {

 >  var obj_return;

  >  var token = getUrlParam("token");

  >  if(token==null||token==""){

   > 	token=sessionStorage.getItem("token");

  >  }

   > console.log(Server_Ip + api_url);

   > $.ajax({

    >   url: Server_Ip + api_url,

    >    type: "POST",

    >     async: false,

    >     dataType: "json",

    >     contentType: "application/json",

    >     data: param,

    >     headers: {

     >        "token": token

     >    },

      >   timeout: 10000, //超时时间设置为10秒；

     >    success: function(data) {

      >       obj_return = data;

      >   },

     >    error: function(xhr, type, errorThrown) {

      >       alert(errorThrown);

    >     }

   >  });

  >   return obj_return;

>}

# 原生Ajax封装

