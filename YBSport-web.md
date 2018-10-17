# YBSport-web

前面说过，很早前就接触了 vert.x ，但是当初只有 ssh 的经验，并且也是照着教程做的，感觉自己提升还是不高。在接触到这个框架的时候，查阅资料是十分困难的，
在国内的环境下感觉学起来很吃力，后来翻墙找了更多的资料学习，不过其实都没有视频学得容易。自己不断尝试，不断地改变思想，让自己去适应异步的氛围，每一步学习都是自己查的资料。
不得不说这样学起来很累，但是真的，提升真的很大。不论是从问题查找，代码风格还是思维方面，都提升了很多。他的性能与支持也没有让我失望，但是自己还是初步入门，
并没有真正领悟到他的核心，还需要不断地努力。

## 异步处理

### 多 Verticle 部署

项目开始的时候，深受**横向切割**的思想影响，所以将他分为了两个 Verticle ，一个作为路由发送 eventBus ，一个接受并处理数据。但是实在自己思想局限，将所有的请求的处理都放在了一个 Verticle 里面，所有的数据处理都放在了一个 Verticle 里，所以造成的结果就是一个 class 十分冗长，甚至一个方法十分冗长。按照**横向切割**的思想，应该包如下：
```text
loginService
  |—— LaginVerticle
  |—— LoginDbVerticle
infoService
  |—— InfoVerticle
  |—— InfoDbVerticle

...
```
我觉得我的理解实在不够深刻，一直没有想通有多个Verticle时候如何一起部署。。。而且当时的自己过于急躁，如今看下来结构实在不忍直视。。。而异步中如何处理两个 Verticle 呢？我当初找到的办法是在确认一个部署成功后，再依次部署第二个，如下：

```
Future<String> dbVerticleDeployment = Future.future();
        vertx.deployVerticle(new ConvertDbVerticle(), dbVerticleDeployment.completer());
        dbVerticleDeployment.compose(id -> {
            Future<String> convertRestVerticleDeployment = Future.future();
            vertx.deployVerticle(
                    ConvertRestVerticle.class.getName(),
                    new DeploymentOptions().setInstances(1),
                    convertRestVerticleDeployment.completer());
            return convertRestVerticleDeployment;
        }).setHandler(ar -> {
            if (ar.succeeded()) {
                startFuture.complete();
            } else {
                startFuture.fail(ar.cause());
            }
        });
```
而在 Application 中直接部署 Application 即可。但是不够优雅，这是 vertx 的一个官网示例，但是却还是不明白多个 Verticle 如何处理。。。希望大神解答。


### 配置读取
学习此框架的核心，无非就是 **事件驱动** 和 **异步处理(非阻塞)**。我一开始写的时候遇到的一个问题就是思想的转变，使用 vert.x conf 模块进行读取 json 配置文件，
但是由于是异步的，本着学习的思想，不用 jdk 自带的读取配置文件。所以遇到的一个问题就是异步处理不关心他的结果便向下执行，我因此在 stackoverflow 上
[提问](https://stackoverflow.com/questions/51999544/in-vert-x-why-do-static-methods-run-before-static-code-blocks)，
当然并没有很好地解决问题，遇到错误的概率还是很大，不过我还是采纳了他，因为的确给了我一定的思想。后来我依旧没有办法将他读取的方法独立为一个静态方法，所以只有将它放于代码中执行。
```text
ConfigFactory.retriever.getConfig(res -> {
    if (res.succeeded()) {
        JsonObject httpConfig = res.result().getJsonObject("http");
        server.requestHandler(router::accept)
                .listen(httpConfig.getInteger("port"), httpConfig.getString("host"),
                        listenResult -> {
                            if (listenResult.failed()) {
                                LOGGER.error("Http Server failed!" + listenResult.cause());
                            } else {
                                LOGGER.info("Http Server started on " + httpConfig.getString("host") + ":" + httpConfig.getInteger("port") + "!");
                            }
                        });
    } else {
        LOGGER.error("Config get error! Something went wring during getting the config!" + res.cause());
        throw new RuntimeException("Config get error! Something went wring during getting the config");
    }
});
```
保证执行成功后才执行后面的代码，这是一开始处理异步的方式。