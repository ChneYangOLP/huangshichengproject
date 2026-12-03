# 皇史宬时空图谱系统 (HSC Spatial Atlas System)

本项目为皇史宬大殿提供从宏观建筑 3D 展示到微观金匮 2D 档案查阅的全栈解决方案，并配备基于 C++ 的底层高性能计算引擎。

网页已接入原版 C++ A* 的 WebAssembly 适配器；推送到 `main` 后，GitHub Actions 会自动编译算法、测试并发布到 GitHub Pages。见 [GitHub Pages + WebAssembly 教程](GITHUB_PAGES_WASM.md)。此方案无需本机安装 Docker 或 Ubuntu；Java/JNI 服务端实现保留供独立使用。

## 目录结构
- `/frontend` : 基于 Vue 3 + Vite + Tailwind CSS 的前端可视化工程（包含 3D 与 2D 联动逻辑）。
- `/src/main/java/...` : Spring Boot 后端工程代码。
- `/path_engine` : C++ 高性能算法引擎（用于 JNI 调用的 A* 寻路模块）。

---

## 模块说明：C++ 寻路引擎与 JNI 桥接

为了实现在复杂的室内环境中进行毫秒级的像素网格路径规划（比如避开 152 座金匮进行导航），我们通过 **JNI (Java Native Interface)** 将底层 A* (A-Star) 算法以 C++ 实现，并在 Spring Boot 端调用。

### 1. JNI 头文件生成 (Mac 适配)

如果你修改了 Java 侧的 `NativePathProvider.java`，需要重新生成 JNI C++ 头文件。

请打开终端，并在项目根目录下执行以下命令：
```bash
# 进入 Java 源码根目录
cd src/main/java

# 编译生成 JNI 头文件 (将自动在当前目录下生成 com_huangshicheng_algorithm_NativePathProvider.h)
javac -h . com/huangshicheng/algorithm/NativePathProvider.java
```
*注：你可以将生成的 `.h` 文件拷贝到 `path_engine` 目录下供开发参考，但目前 `NativePathProvider.cpp` 已根据签名直接实现了对应的方法。*

### 2. C++ 编译与自动部署 (CMake)

我们在 `path_engine` 中配置了跨平台的 CMake 构建脚本。无论你是在 Mac 还是将来的 Windows 上，都可以使用标准流程编译。

```bash
# 进入 C++ 工程目录
cd path_engine

# 创建并进入构建目录
mkdir build && cd build

# 运行 CMake 配置 (会自动寻找你系统中的 JDK 和 JNI 头文件)
cmake ..

# 开始编译
make
```

**自动化特性：**
当你执行 `make` (或在 Win 下使用 MSVC 构建) 完成后，CMakeLists 中配置的 `POST_BUILD` 脚本会自动将生成的动态链接库（Mac 下为 `libPathEngine.dylib`，Win 下为 `PathEngine.dll`）拷贝到 Spring Boot 的 `src/main/resources/lib` 目录下。
Java 层的 `NativePathProvider` 中配置了静态代码块 `System.loadLibrary("PathEngine")`，只需确保在运行 Java 程序时，指明 Library 路径即可加载成功。

### 3. 数据通信协议
C++ 引擎与 Java 之间通过基本类型和数组进行高速交互：
- **传入：** 一维降维处理后的 Java `int[][]` 数组，以及起终点坐标，通过 JNI `GetIntArrayElements` 获取指针。
- **返回：** C++ 端寻路完成后，组装成一维 `jintArray` 格式 `[x1, y1, x2, y2...]` 交回给 Java，避免复杂对象的序列化开销，确保百毫秒内响应。

---

## 项目使用教程 (快速启动)

### 启动网页和 WebAssembly 寻路

安装 Node.js，并按 [教程第 7 步](GITHUB_PAGES_WASM.md#7-以后如何本地预览更新) 取回云端生成的两个 WASM 文件后，执行：

```bash
cd frontend
npm install
npm run dev
```

打开终端输出的地址（通常为 `http://127.0.0.1:5173/`）。平面图点击“寻路”后点金匮，或在金匮档案面板点击“寻路”；首次从入口出发，之后从上一次成功到达的金匮旁继续寻路，也可在通道选择自定起点。寻路保持当前画面比例，“回到入口”重置位置。

当前调用链：网页 → WebAssembly → 原版 `path_engine/AStar.cpp`。加载失败时提示重试，不会改用 JavaScript 算法。下方 Java/JNI 步骤是保留的服务端方案，当前网页无需启动该服务。

### 1. 启动后端 (Spring Boot)
后端包含了业务逻辑和对 C++ 寻路引擎的 JNI 调用：
1. 确保已通过上方 CMake 指南或 `sh path_engine/build-native.sh` 编译生成了 C++ 动态链接库。
2. 使用 IntelliJ IDEA 打开项目根目录。
3. 使用 `navigation` 配置运行 `DemoApplication.java`，或在根目录执行 `./mvnw spring-boot:run -Dspring-boot.run.profiles=navigation`。该配置不依赖 MySQL，接口监听 `127.0.0.1:18080`。
动态库可通过 `java.library.path` 加载，也会自动从 `resources/lib` 提取并加载，无需额外 VM 参数。Windows 请使用 CMake 生成当前平台的库。

### 2. 启动前端 (Vue 3)
前端包含了 3D 宏观建筑、2D 殿内微观漫游以及文创扫码系统：
```bash
# 进入前端工程目录
cd frontend

# 安装项目依赖包 (首次运行需执行)
npm install

# 启动本地开发服务器
npm run dev
```
启动成功后，控制台会输出一个本地访问地址（如 `http://localhost:5173`），在浏览器中打开即可体验系统。

### 3. 前端打包部署 (生产环境)
如果你需要将网页部署到服务器上供他人访问：
```bash
cd frontend
npm run build
```
执行完毕后，`frontend` 目录下会生成一个 `dist` 文件夹。构建前需要将配套的 `astar.mjs` 和 `astar.wasm` 放在 `frontend/public/wasm`，或使用 GitHub Actions 自动完成编译与发布；静态托管时无需运行 Spring Boot。

### 4. 核心功能体验指南
*   **空间漫游**：初始界面为 3D 宏观外景，点击相应入口即可进入大殿内部的 2D 金匮平面图。
*   **档案检索与导览**：使用顶部搜索框查找档案（如“大明实录”），系统会自动定位到该档案所在的金匮并展示高亮的最佳寻路路线。点击金匮可在右侧专家面板查阅详细卷宗。
*   **时间轴穿越**：拖动底部的年份时间轴，体验不同年代档案的动态存续变化。
*   **文创扫码互动**：点击右上角的“数字文创”按钮，进入文创空间。点击“扫一扫”可调用真实的物理摄像头（需在 `localhost` 或 `https` 环境下访问）扫描文创产品的防伪二维码，实时获取区块链溯源信息。

## 参考文献

编号沿用项目论文。

- **[23]** 国家档案局办公室. 关于推进人工智能在档案行业应用的意见[EB/OL]. (2026-04-08)[2026-12-03]. 导读设计参考其中对档案数据可追溯和人工智能应用结果审核确认的要求。 [国家档案局原文](https://www.saac.gov.cn/daj/tzgg/202604/12aa9fabc60c4dbeab5444f03e78bdb9.shtml)
- **[28]** 中华典藏. 清实录[EB/OL]. [2026-12-03]. 这是项目档案目录为《满洲实录》条目著录的网页来源。 [《清实录》书单](https://www.diancang.xyz/shudan/qingshilu/)
- **[29]** HART P E, NILSSON N J, RAPHAEL B. A formal basis for the heuristic determination of minimum cost paths[J]. IEEE Transactions on Systems Science and Cybernetics, 1968, 4(2): 100-107. 这是展厅寻路所用 A* 算法的方法出处。 [IEEE 论文](https://doi.org/10.1109/TSSC.1968.300136)
