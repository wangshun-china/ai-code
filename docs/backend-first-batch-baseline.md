# Backend First Batch Baseline

## 回归清单

- 用户注册、登录、退出登录
- `code-craft-user` 与 `code-craft-app` 的 Session 共享
- 创建应用、更新应用、删除应用
- AI 生成代码与 SSE 流式返回
- 代码下载、静态预览、部署访问
- 线上构建、截图生成、部署后访问
- 精选应用列表分页与缓存刷新
- `/actuator/health`、`/actuator/prometheus`

## 本地启动

- 后端聚合验证: `mvn -pl code-craft-microservice -am test`
- App 服务: `cd code-craft-microservice/code-craft-app && mvn spring-boot:run`
- User 服务: `cd code-craft-microservice/code-craft-user && mvn spring-boot:run`
- Screenshot 服务: `cd code-craft-microservice/code-craft-screenshot && mvn spring-boot:run`

## 部署基线

- `code.output-root-dir`、`code.deploy-root-dir`、`code.node-builder-url` 默认值保持现有链路兼容。
- Flyway 使用 `baseline-on-migrate=true` 接管现有库，当前启动建表逻辑仍保留，可通过 `APP_DATABASE_INIT_ENABLED` 关闭。
- 精选应用缓存命名为 `good_app_page`，应用增删改和部署后统一失效。

## 关键环境变量

- `DB_HOST` `DB_PORT` `DB_NAME` `DB_USER` `DB_PASSWORD`
- `REDIS_HOST` `REDIS_PORT` `REDIS_PASSWORD`
- `NACOS_HOST` `NACOS_PORT`
- `DEPLOY_HOST` `NODE_BUILDER_URL` `BUILD_MODE`
- `CODE_OUTPUT_DIR` `CODE_DEPLOY_DIR`
- `FLYWAY_ENABLED` `APP_DATABASE_INIT_ENABLED`
