## Overview

Aloha is a HEXO theme, it use [Semantic UI](http://semantic-ui.com/).

## Usage

1. clone 

	``` 
	$ cd $YOUR_BLOG_ROOT_DIR

	$ git clone https://github.com/henryhuang/hexo-theme-aloha.git themes/aloha
	```

2. configuration

	modify your site's configuration file **_config.yml**, set the **theme**'s value to **aloha**.

## Site config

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

## TODO

- Multiple language support.
- support different theme, current theme named **Simple**.