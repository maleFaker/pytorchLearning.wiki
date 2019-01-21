### 第一，准备文件：
在ubuntu 系统下安装好anaconda3（2）任意一个版本
1
### 第二，确认conda 或者 pip 是最新版本（或者直接更新它们）
更新pip:    pip install updata pip 
更新conda:  conda update conda 
1更新pip:    pip install update pip 
2更新conda:  conda update conda 
### 第三，安装多版本，切换（退出）多版本
**基于 python3.5 创建一个名为py3 的环境：**
打开终端terminal 输入    conda create --name pytorchpy3 python=3.5
**基于 python2.7 创建一个名为py2 的环境：**
或者是                  conda create --name pytorchpy2 python=2.7

然后激活     conda activate pytorchpy2或者是pytorchpy3

### 删除虚拟环境  这个东西很重要，最好知道
conda remove -n pytorchpy2 --all



