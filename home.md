这是一个配置了typescript,vue-router,vue,以及sass的模板。

你可以直接克隆这个项目到你的目录下面。

``` shell
git clone git@github.com:Nbsaw/vue-typescript-starter.git 你的项目名
```

清空项目信息。因为初始化的话里面有我的commit。(@[fimars](https://github.com/fimars)赞美大佬)

``` shell
rm -rf .git
git init
git remote add $giturl
```

然后改一下README.md和package.json里面的项目名就好了

之后选择一个你喜欢的包管理器安装就好了。

安装完后。运行。

``` shell
npm run dev
```

成功的话就可以看到初始页面了。

PS：如果想在vsCode的.vue 文件里面看到提示的话，要下这个[插件](https://marketplace.visualstudio.com/items?itemName=prograhammer.tslint-vue)。有点蠢这个插件...