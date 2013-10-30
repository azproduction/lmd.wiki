 - Property/Flag: `bundles`

Sometimes you need to separate your application into few big parts to optimize application startup performance. 

For example your application has the main screen and the options screen. And you know that most of visitors see only main screen and only few visitors open the options screen. Thats is why you want to split your applications into main part and options screen. 

Assume that your options screen consists of `optionsTemplate`, `optionsView`, `addressFormatter` and so on. It also depends on some modules, which located in the "main part" of your build. In this case worse way to lazy load these modules is to use `require.async()`. Because +3 http requests are bad.

But you can join modules of options screen into one bundle and load bunch of modules with only http request.

To be continued...