这是一个配置了typescript,vue-router,vue,以及sass的模板。

你可以直接克隆这个项目到你的目录下面。

``` shell
git clone git@github.com:Nbsaw/vue-typescript-starter.git 你的项目名
```

清空项目信息。因为直接克隆不清空的话里面有我的commit。(感谢@[fimars](https://github.com/fimars)大佬提醒)

``` shell
rm -rf .git
git init
git remote add origin $giturl #添加你的仓库地址
```

然后改一下`README.md`和`package.json`里面的项目名就好了

之后选择一个你喜欢的包管理器安装就好了。

安装完后。运行。

``` shell
npm run dev
```

成功的话就可以看到初始页面了。

![preview](images/preview.png)

PS：如果想在vsCode的.vue 文件里面看到提示的话，要下这个[插件](https://marketplace.visualstudio.com/items?itemName=prograhammer.tslint-vue)。有点蠢这个插件...