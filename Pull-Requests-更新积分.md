# Pull Requests 更新积分

本文将指导开发者进行 Pull Requests 操作更新贡献积分。

第一步：登陆自己的github账号后，进入ModelArts-Lab的github主页，找到merit_rank文件夹中的积分排名文件`all_ranking.md`，点击右上角的编辑，如图：
![](./img/all_ranking.png)

显示编辑页面，可添加个人的积分情况，或更新个人贡献积分及排名。**请严格按照积分排行榜标准格式进行添加。**

下图为示例更新内容，**新增"hexaemeron"用户，更新1个积分，并列出积分贡献点——完成案例：第一期，并附上链接**。

**注意，积分排行榜中名称为华为云账号**

之后在下方提出 propose ：
![](./img/edit.png)

**注意，请同时在排行榜文本中和propose中提交更新内容，否则无法提交PR。**

更新后点击下方`Propose file change`，可以看到更新前后的文本比较，如图绿色区域为新增部分，若有红色区域为删除部分。确认无误后点击`Create pull request`
![](./img/compare_change.png)

再次确认更新信息，并确认PR是由个人的`xxx/ModelArts-Lab`指向`huaweicloud/ModelArts-Lab`，如下图所示。确认无误后点击`Create pull request`
![](./img/open_PR.png)

提交PR结束，经过github自动对比后，如下图显示`This branch has no conflicts with the base branch`，即表示无冲突提交PR成功，等待社区committers核实后，合并PR，积分正式生效。若产生冲突可联系管理员解决。
![](./img/finish_PR.png)

可查看Pull Requests的基本信息，点击`Commits`
![](./img/commits.png)

可查看文件更改详情，点击`Files changed`
![](./img/files_changed.png)

## 注：请勿任意更改积分排名