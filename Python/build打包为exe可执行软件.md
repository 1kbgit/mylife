## 1. 安装打包工具 PyInstaller

激活你的虚拟环境后执行：pip install pyinstaller
## 3. 执行打包命令

打开 PowerShell / CMD，进入项目目录： 
pyinstaller -F  --hidden-import=pandas  --hidden-import=openpyxl  --hidden-import=numpy  main.py