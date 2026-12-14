# Tokyo One — Japanese Cuisine

A complete static restaurant website prepared for GitHub Pages. No framework, build step, server, API key, or paid service is needed.

## Publish with GitHub Pages

1. Unzip `Tokyo-One-GitHub-Pages.zip`.
2. Create a GitHub repository (for example, `tokyo-one`).
3. Upload **the extracted files and folders** directly to the repository root; do not upload the ZIP itself or put the files inside an additional folder. Keep `index.html`, `menu.html`, `assets/`, and `menu.json` at the root.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**. Select **main** and **/(root)**, then Save.
6. After GitHub Pages publishes, open the URL shown in Settings → Pages.

GitHub Pages generally serves the website at `https://USERNAME.github.io/REPOSITORY/`. All internal links use relative paths so this works for a project site as well as a custom domain.

## Content maintenance

- `index.html`: home page including family story, dining culture, business hours, contact and navigation.
- `menu.html`: online menu layout, category navigation and image / list view.
- `menu.json`: menu data, prices, descriptions, raw/spicy indicators and image paths.
- `menu.js`: menu search, filtering and view switching.
- `style.css`: shared responsive visual design.
- `assets/`: brand artwork, existing menu photographs and AI illustrations.
- `tokyo-one-menu.pdf`: 24-page V4 menu, corrected Sunday hours.
- `.nojekyll`: disables Jekyll transformation for the static files.

The site uses telephone links for orders. It does not collect payments, accept online orders, or submit reservations.

The illustrated photos are based on menu descriptions, not verified actual kitchen plating. Replace these with restaurant photographs when available. Review the menu, prices, contact details and images before public release.

## 中文发布说明

1. 解压 ZIP 文件。
2. 登录 GitHub，创建一个仓库，例如 `tokyo-one`。
3. 将解压出来的全部文件与文件夹上传到仓库根目录，不要只上传 ZIP，也不要额外套一层文件夹。保留 `assets/` 目录结构。
4. 打开仓库的 **Settings → Pages**。
5. 在 **Build and deployment** 下选择 **Deploy from a branch**，选择 **main** 和 **/(root)**，点击 Save。
6. 等待发布完成，使用 Pages 页面显示的网址即可访问。

如果将来要更新价格或菜名，编辑 `menu.json`；更新营业时间、餐厅介绍或联系方式，编辑 `index.html`；更换图片，将图片放入 `assets/dishes/` 并更新对应的 photo 路径。GitHub Pages 会在提交后自动更新网站。

本网站不需要任何服务器或数据库，当前仅通过电话订餐，没有在线付款及自动接单功能。
