# 无人机空域可视化前端

基于 Vue 3、Vite 和 Cesium，提供空域网格、航线规划、航图要素、建筑模型及属性查询界面。

## 本地开发

需要 Node.js ^20.19.0 或 >=22.12.0。在项目根目录执行：

```bash
npm ci
npm run dev
```

开发服务端口为 5173，/api 默认代理至 http://127.0.0.1:9997，目标在 vite.config.js 中配置。天地图 key 可通过 VITE_TDT_KEY 环境变量覆盖。

## 构建与验证

```bash
node --test test/*.test.js
npm run build
```

构建产物位于 dist/。开发启动和构建前都会扫描本地模型目录，生成 public/lod13-datasets.json。public 数据不随生产构建复制，部署时须独立托管。

## 部署与接口资料

- [模型目录与清单](docs/deployment/model-directories.md)
- [静态资源用途](docs/deployment/public-assets.md)
- [离线更新](docs/deployment/offline-update-no-osgb.md)
- [冲突检测接口](docs/冲突检测前端接入说明.md)
- [航图 Feature 接入](docs/航图静态Feature前端接入方案.md)
- [锥形面板建筑模型接入](docs/锥形面板加载建筑按钮-渲染与同效果接入.md)

实验约束见 [AGENTS.md](AGENTS.md)，回滚记录及快照按其中约定保存在后端项目。
