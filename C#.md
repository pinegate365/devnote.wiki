# 使用Settings读取和保存参数
在visual studio中，选择菜单项“项目/xxx属性”，在出现的左侧边栏中选择“设置”。
在打开的数据表格中，可以对设置条目进行添加，删除和编辑。
在设置完成后,在解决方案管理器下的Properties里会有Settings.Settings，里面自动化记录和初始化了所有参数。
然后在应用程序就可以直接使用：
* 读取参数：  
使用Properties.Settings.Default.参数名 读取参数值  
textBox1.Text = Properties.Settings.Default.b;
* 保存参数：  
使用Properties.Settings.Default[“参数名”] =参数值保存参数，最后save()  
Properties.Settings.Default["b"] = textBox1.Text;
