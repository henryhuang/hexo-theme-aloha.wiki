## 概述

**Aloha** 是一个HEXO主题，它使用[Semantic UI](http://semantic-ui.com/).

## 用法

1. clone 

	``` 
	$ cd $YOUR_BLOG_ROOT_DIR

	$ git clone https://github.com/henryhuang/hexo-theme-aloha.git themes/aloha
	```

2. 配置

	修改你的站点配置文件**_config.yml**，将**theme**的值设置为**aloha**.
	
## 站点配置

**Aloha** 使用下面这些站点配置文件中的属性

- algolia

	``` yml
	algolia:
	  applicationID: 'YOUR APPLICATION ID'
	  apiKey: 'YOUR API KEY'
	  indexName: 'YOUR INDEX NAME'
	```
	Algolia 是是一个可以提供站内搜索的搜索引擎，想知道怎么生成这上面三个值的话可以读[Hexo集成Algolia搜索插件](http://blog.naaln.com/2016/07/hexo-with-algolia/) 。
	
	如果你配好这三个值，**Aloha**将开启站内搜索的功能。
	
- sidebar

	``` yml
	sidebar:
	  bio: Programer / LOLer / Arsenaler
	  avatar: /images/avatar.jpg
	  subtitle: 程序员
	  location: Shanghai
	  social:
	    github: https://github.com/henryhuang
	    weibo: http://weibo.com/626242034
	    twitter: 
	```
	
	This section configure some attribute values about sidebar.
	
	You could see all of the presentations on the demo website. 

## Theme config

> all the configuration content see [HERE](https://github.com/henryhuang/hexo-theme-aloha/blob/master/_config.yml), 

- language

	Site language supported list, about more you could see HEXO's official doc  [internationalization](https://hexo.io/docs/internationalization.html).

- theme

	Choose Aloha's theme, it is **simple** by default.
	
	> I will provide a new theme for Aloha in the future.

- menu

	Set the site's menu.
	
	a menu item contains three element, for example:
	
	``` yml
	 Home:
      name: homePage
      value: /index.html
      icon: home
	```
	
	- name: the **key** of attribute in language configuration file, if config file does not provide the value for this key, Aloha will show the key.
	- value: menu item's link.
	- icon: the icon class name, icon class name see [Here](http://semantic-ui.com/elements/icon.html).

## Suggest
	
If you have any suggests or issues, please add issues [there](https://github.com/henryhuang/hexo-theme-aloha/issues) .

In addition, I need your help to improve Aloha, so I welcome your pull request!
	
## TODO

- Multiple language support.
- support different theme, current theme named **Simple**.