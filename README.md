# Tomato-Diseases-check
基于深度学习的【番茄病害识别】系统实现~2026原创+计算机毕设

## 一、介绍
该番茄叶片病害识别系统以“快速识别、过程可追溯、结果可管理”为核心目标，构建了完整的农业病害智能诊断流程。用户在前端完成注册登录后，可上传田间采集的叶片图像，系统自动调用后端识别接口，完成图像保存、模型推理与结果返回。后端对每次识别记录进行持久化，包含图片地址、预测类别、最高置信度以及全类别概率分布，便于后续复盘、统计与管理。系统在功能上同时提供用户管理、密码修改、公告发布等通用业务模块，形成“识别服务 + 管理服务”一体化平台。整体架构采用 Vue3 + Element Plus、Flask、TensorFlow + ResNet50 技术栈，兼顾开发效率与工程可维护性。通过将深度学习模型以接口化方式接入业务系统，项目实现了从算法到应用的落地闭环，可为番茄病害的早期预警与科学防治提供技术支持。

![图片](https://oa-project-storage.oss-cn-hangzhou.aliyuncs.com/14cc4d4fa3144c8995c16b502c484301.png)

![图片](https://oa-project-storage.oss-cn-hangzhou.aliyuncs.com/e9d548ff2ccb4d8a8c0aa0cea1cb5f68.png)

![图片](https://oa-project-storage.oss-cn-hangzhou.aliyuncs.com/a4c7589796e14214924204083ecc658f.png)

## 演示视频 and 完整代码 and 安装
地址：https://www.yuque.com/ziwu/qkqzd2/cx0zp9tfueuvneb7
