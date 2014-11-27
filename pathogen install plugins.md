###Prerequisites
Installing Pathogen, if didn't install, please refer to [Pathogen's Installing](https://github.com/tpope/vim-pathogen)

##1.安装插件
###安装插件的命令   
    git submodule add 插件的Git仓库地址 bundle/插件名字  
  
###Eg: Installing cocoa.vim    
    git submodule add https://github.com/vim-scripts/cocoa.vim.git bundle/cocoa

##2.升级插件

###单独升级插件，只要先进入插件目录，然后执行:     
    git checkout master   
    git pull   
###通过git submodule foreach来可以一次性升级全部插件:     
    git submodule foreach 'git checkout master && git pull'

##3.删除插件
###删除一个插件稍微繁琐了一点（相比较添加和升级），需要两条命令:   
    rm -rf bundle/插件名   
    git rm -r bundle/插件名

    
***
From: [pathogen+git install plugin](http://lostjs.com/2012/02/04/use-pathogen-and-git-to-manage-vimfiles/)