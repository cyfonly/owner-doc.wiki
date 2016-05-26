  

###　　　　　　　　　　作者：Yunfeng Cheng  
　　　owner 中文文档谨由本人维护，欢迎提出建议。（邮箱：869827095@qq.com）  
  
  

#概述
owner 是个超轻量 java 库（jar包）， 旨在摒弃 properties 文件的样板代码，助你轻松管理项目配置： 
* 简便：无需加载多余代码，转换并管理 properties 配置文件，通过最简单的方式使用你的 properties
* 强大：基于注解，自动类型转换，变量扩展，加载策略，热加载，事件通知，等等
* 灵活：选择你需要的功能，屏蔽你不需要的；容易上手，具有丰富的文档 

#目录
- [owner 是什么](https://github.com/cyfonly/owner/wiki/overview)
- [安装](https://github.com/cyfonly/owner/wiki/install)
	+ <a href="#maven">maven</a>
	+ <a href="#java8">java 8</a>
- [基本用法](https://github.com/cyfonly/owner/wiki/basic_usage)
	+ <a href="#mapping">映射机制</a>
	+ <a href="#useconfig">使用 Config 对象</a>
	+ <a href="#useano">使用 @DefaultValue 和 @Key 注解</a>
	+ <a href="#notdefi">未定义属性</a>
- [功能特性](https://github.com/cyfonly/owner/wiki/features)
	+ <a href="#loadstra">加载策略</a>
	+ <a href="#import">引用属性</a>
	+ <a href="#param">参数化属性</a>
	+ <a href="#typeconvert">类型转换</a>
	+ <a href="#variextend">变量扩展</a>
	+ <a href="#reload">加载和热加载</a>
	+ <a href="#access">可访问性和可变性</a>
	+ <a href="#debug">程序调试</a>
	+ <a href="#forbit">禁用功能</a>
	+ <a href="#factory">配置工厂</a>
	+ <a href="#xml">XML支持</a>
	+ <a href="#event">事件支持</a>
	+ <a href="#singleton">单例</a>
