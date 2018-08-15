服务需要支持以html方式访问其他静态资源（/home/test/20180809/aaaa.pdf），比如访问 http://127.0.0.1:8888/pdf/aaaa.pdf
/home/test/20180809/***.pdf  =>>>  http://127.0.0.1:8888/****pdf/***.pdf**

1、springboot 对静态资源访问提供了很好的支持，默认将/**所有访问都映射到以下目录
```
classpath:/static
classpath:/public
classpath:/resources
classpath:/META-INF/resources
```
Spring Boot 默认会挨个从 public resources static 里面找是否存在相应的资源，如果有则直接返回。

2如果访问的静态资源不再jar包内，可以自定义静态资源映射
需要继承WebMvcConfigurationAdapter
```
    private String originaPath=/home/test/;
    @Override
    public void addResourceHandlers(ResourceHandlerRegistry registry) {
         
        /**
         */home/test/20180809/***.pdf  
         *  http://127.0.0.1:8888/pdf/***.pdf 
         */
        registry.addResourceHandler("/pdf/**").addResourceLocations("file:"+originaPath);

        super.addResourceHandlers(registry);
    }
```


