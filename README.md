# 群消息发送工具

一个基于纯前端技术的群消息发送工具，支持Markdown格式消息发送，可以轻松部署到GitHub Pages。

## 功能特点

- 🎯 **群组选择**: 支持选择目标群组（当前为测试群组）
- ✍️ **Markdown编辑**: 支持完整的Markdown语法编辑
- 👀 **实时预览**: 实时预览Markdown渲染效果
- 📱 **响应式设计**: 完美适配桌面和移动设备
- 🚀 **纯前端**: 无需后端服务器，可直接部署到GitHub Pages
- 🎨 **现代UI**: 美观的渐变设计和流畅的交互动画

## 支持的Markdown语法

- **粗体文本**: `**粗体**`
- *斜体文本*: `*斜体*`
- `代码块`: `` `代码` ``
- [链接](url): `[链接文本](URL)`
- 标题: `# 一级标题`, `## 二级标题`, `### 三级标题`
- 引用: `> 引用内容`
- 列表: `- 无序列表` 或 `1. 有序列表`

## 使用方法

1. **选择群组**: 在首页点击选择目标群组
2. **编辑消息**: 
   - 输入消息标题
   - 在文本框中输入支持Markdown格式的消息内容
   - 可选择性输入自定义消息ID
3. **预览消息**: 在预览区域查看渲染后的效果
4. **发送消息**: 点击发送按钮即可发送到指定群组

## 部署到GitHub Pages

### 方法一：直接上传文件

1. 在GitHub上创建新仓库
2. 将 `index.html` 文件上传到仓库根目录
3. 在仓库设置中启用GitHub Pages
4. 选择源为 `main` 分支的根目录
5. 访问生成的GitHub Pages URL

### 方法二：使用Git命令

```bash
# 克隆或创建仓库
git clone https://github.com/你的用户名/你的仓库名.git
cd 你的仓库名

# 添加文件
cp index.html ./
git add index.html README.md

# 提交并推送
git commit -m "添加群消息发送工具"
git push origin main

# 在GitHub仓库设置中启用Pages
```

### 启用GitHub Pages步骤

1. 进入GitHub仓库页面
2. 点击 `Settings` 选项卡
3. 滚动到 `Pages` 部分
4. 在 `Source` 下选择 `Deploy from a branch`
5. 选择 `main` 分支和 `/ (root)` 文件夹
6. 点击 `Save`
7. 等待几分钟后访问提供的URL

## 配置说明

如果需要修改API配置，请编辑 `index.html` 文件中的配置部分：

```javascript
const CONFIG = {
    APP_KEY: "你的APP_KEY",
    APP_SECRET: "你的APP_SECRET", 
    HOST: "https://yach-oapi.zhiyinlou.com",
    FROM_USER_ID: "你的用户ID"
};
```

## 添加更多群组

要添加更多群组，请在HTML中的群组选择部分添加新的群组卡片：

```html
<div class="group-card" onclick="selectGroup('群组ID', '群组名称')">
    <div class="group-name">群组名称</div>
    <div class="group-id">群ID: 群组ID</div>
</div>
```

## 技术栈

- **HTML5**: 页面结构
- **CSS3**: 样式和动画（包括渐变、过渡效果）
- **JavaScript (ES6+)**: 交互逻辑和API调用
- **Fetch API**: HTTP请求处理
- **响应式设计**: 适配各种设备尺寸

## 浏览器兼容性

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## 注意事项

1. **CORS问题**: 由于浏览器的同源策略，可能需要API服务器支持CORS
2. **HTTPS要求**: GitHub Pages使用HTTPS，确保API端点也支持HTTPS
3. **API密钥安全**: 在生产环境中，建议使用环境变量或其他安全方式管理API密钥

## 故障排除

### 常见问题

1. **消息发送失败**
   - 检查网络连接
   - 确认API密钥是否正确
   - 查看浏览器控制台的错误信息

2. **页面无法加载**
   - 确认GitHub Pages已正确配置
   - 检查文件路径是否正确

3. **样式显示异常**
   - 清除浏览器缓存
   - 确认CSS文件完整

## 许可证

MIT License

## 贡献

欢迎提交Issue和Pull Request来改进这个项目！

## 更新日志

### v1.0.0
- 初始版本发布
- 支持群组选择和Markdown消息发送
- 实时预览功能
- 响应式设计 