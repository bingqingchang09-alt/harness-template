# Harness 项目模板

快速在新项目中集成 Harness 第一道门禁。

## 使用方法

### 1. 复制文件
把 `scripts/` 复制到新项目根目录。

### 2. 修改 package.json
把 `package.json.template` 里的 `scripts` 和 `devDependencies` 合并到你的 `package.json`。

### 3. 修改 tsconfig.json
确保 `strict: true` 和 `noImplicitAny: true` 已开启。

### 4. 安装依赖
```bash
npm install
npx simple-git-hooks