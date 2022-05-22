# 使用“配置文件”保存应用程序的配置
在visual studio中，选择菜单项“项目/添加新项”，在弹出的对话框中选择“配置文件”。
在打开的数据表格中，可以对配置条目进行添加，删除和编辑。
然后在应用程序就可以直接使用：
* 读取配置：
textBox1.Text = MyApp.Default.b;
* 保存配置：
MyApp.Default.b = textBox1.Text;
