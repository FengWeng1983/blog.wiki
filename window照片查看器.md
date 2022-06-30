https://support.microsoft.com/zh-cn/help/4027135/windows-10-photo-viewer

   在win10下查看图片,win10默认的照片应用真心不给力，还是win7/8下的window照片查看器靠谱，其实“Windows照片查看器”还在Win10中的，不过被隐藏了罢了。如果你是从Win7升级上来的，那么这个应用还在。如果你买的电脑本来就是Win10系统，这个应用是看不到的。其实这个windows图片和传真查看器不是以程序的方式存在，而是动态链接库的形式存在于explorer.exe程序中。名称是C:/windows/system32/shimgvw.dll。
shimgvw.dll做为一个线程插入到EXPLORER.EXE主程序中。
动态链接库（DLL）的好处之一就是减少系统资源产用，不必为它再创建一个单独程序，而是插入其他程序以运行一些功能。

   打开注册表编辑器，依次打开HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft目录。
在Microsoft目录下，找到Windows Photo Viewer\Capabilities\FileAssociations目录项，直到看到该子目录下的一系列关键文件。在FileAssociations目录下，右键，选择“新建-字符串值”菜单，
如果想要打开.jpg后缀的文件，那么数值名称要写为.jpg，数值数据写为“PhotoViewer.FileAssoc.Tiff”。
接下来，如果还想要使用Windows照片查看器查看.png后缀的文件，那么数值名称写为.png，数值数据还是为PhotoViewer.FileAssoc.Tiff。换句话说，只要你想更改任何格式的图片文件打开方式，那么数值名称就是.格式名称，数值数据一直为PhotoViewer.FileAssoc.Tiff。

下面是写好的记事本.reg文件，导入到注册表即可：

Windows Registry Editor Version 5.00

 ; Change Extension's File Type

 [HKEY_CURRENT_USER\Software\Classes\.jpg]

 @="PhotoViewer.FileAssoc.Tiff"

 ; Change Extension's File Type

 [HKEY_CURRENT_USER\Software\Classes\.jpeg]

 @="PhotoViewer.FileAssoc.Tiff"

 ; Change Extension's File Type

 [HKEY_CURRENT_USER\Software\Classes\.gif]

 @="PhotoViewer.FileAssoc.Tiff"

 ; Change Extension's File Type

 [HKEY_CURRENT_USER\Software\Classes\.png]

 @="PhotoViewer.FileAssoc.Tiff"

 ; Change Extension's File Type

 [HKEY_CURRENT_USER\Software\Classes\.bmp]

 @="PhotoViewer.FileAssoc.Tiff"

 ; Change Extension's File Type

 [HKEY_CURRENT_USER\Software\Classes\.tiff]

 @="PhotoViewer.FileAssoc.Tiff"

 ; Change Extension's File Type

 [HKEY_CURRENT_USER\Software\Classes\.ico]

 @="PhotoViewer.FileAssoc.Tiff"

   到这里，我们就成功修改了图片文件的打开方式，右击要打开的图片格式的文件，选择“打开方式”，就可以看到打开程序列表中有“Windows照片查看器”。
分享：
