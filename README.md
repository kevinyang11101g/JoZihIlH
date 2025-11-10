# 前言

基于SSM的家政预约管理系统旨在为用户提供一个便捷、高效的家政服务预约平台。本项目采用Java语言，结合Spring、SpringMVC和MyBatis框架，以及前端技术JS、Vue和CSS3，实现了用户、家政服务员和管理员之间的互动与协作。

# 内容介绍

本项目主要包括以下模块：用户模块、家政服务员模块、预约模块、支付模块、评价模块和管理员模块。用户可以在线预约家政服务员，查看预约状态，完成支付和评价。家政服务员可以管理自己的工作时间和可提供服务类型，接受或拒绝预约请求。管理员负责审核家政服务员资料，监控平台运营状态，处理用户反馈。

# 技术介绍

- 语言：Java
- 使用框架：Spring、SpringMVC、MyBatis
- 前端技术：JS、Vue、CSS3
- 开发工具：IDEA/Eclipse
- 数据库：MySQL 5.7/8.0
- 数据库管理工具：phpstudy/Navicat
- JDK版本：jdk1.8
- Maven：apache-maven 3.8.1-bin
- 前端环境：Node.Js 12\14\16

# 核心代码

以下是项目中的一个核心代码片段，展示了如何使用MyBatis实现家政服务员的查询功能：

```java
// HomeServiceMapper.xml
<select id="listHomeServices" resultType="com.example.entity.HomeService">
    SELECT * FROM home_service
    WHERE status = #{status}
</select>

// HomeServiceMapper.java
public interface HomeServiceMapper {
    List<HomeService> listHomeServices(@Param("status") int status);
}

// HomeServiceService.java
@Service
public class HomeServiceService {
    @Autowired
    private HomeServiceMapper homeServiceMapper;

    public List<HomeService> listHomeServices(int status) {
        return homeServiceMapper.listHomeServices(status);
    }
}
```

# 免费源码获取

```
5000套系统成品在线演示视频，复制到流浪器： 
```
```
https://www.yuque.com/yuqueyonghux32e1j/kxdc9g/ad8oz3bamkxmay0e#Cxun
```
![下载](https://img12.360buyimg.com/ddimg/jfs/t1/339687/11/1349/28408/68ad865fF412d7877/adaa650483a100f2.jpg)

# 项目截图

![封面图片](https://img13.360buyimg.com/ddimg/jfs/t1/349604/8/2159/122302/68c2c488F5a3f9811/d9b19f769160ba89.jpg)

![介绍图片](https://img14.360buyimg.com/ddimg/jfs/t1/337597/37/9643/70699/68c2c460Fd3098b68/7d3e64b166aa3e13.jpg)

![介绍图片](https://img11.360buyimg.com/ddimg/jfs/t1/323383/24/19046/37078/68c2c460F5d799d90/17a64145e03eb989.jpg)

![介绍图片](https://img14.360buyimg.com/ddimg/jfs/t1/332596/39/12131/25223/68c2c461F32a1503f/e1afabeb626d8829.jpg)

![介绍图片](https://img14.360buyimg.com/ddimg/jfs/t1/328766/5/18828/83016/68c2c461F4738cac0/a8b842a5cafdff15.jpg)

![介绍图片](https://img14.360buyimg.com/ddimg/jfs/t1/326512/28/18933/7487/68c2c461Fb47ee840/15b03ae3fc258aac.jpg)

![介绍图片](https://img11.360buyimg.com/ddimg/jfs/t1/339022/6/9526/41320/68c2c461F6802c26f/5dda2e10b3d378c8.jpg)

![介绍图片](https://img13.360buyimg.com/ddimg/jfs/t1/334433/23/12111/25768/68c2c462Fb72eca62/465e30b69e0102bf.jpg)

![介绍图片](https://img11.360buyimg.com/ddimg/jfs/t1/324850/16/18946/66064/68c2c462Fd44fc06c/c1d8a02d8be26664.jpg)

![介绍图片](https://img10.360buyimg.com/ddimg/jfs/t1/328618/8/18720/44870/68c2c463F4fc62bb3/6ca1d2bd3cd07f0c.jpg)

