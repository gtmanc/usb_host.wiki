# Analysis MTK kernel config scheme
## A good article for understanding kernel configuration and build
https://www.itread01.com/articles/1476675079.html
## FAQ08686] 怎樣添加或者修改一個kconfig ?
使用make menuconfig ，來配置kernel的選項
* 首先通過下面的方式進入menuconfig, 在project 下輸入：       
        cd kernel  
        TARGET_PRODUCT=altek72_we_jb3 make menuconfig  
        在彈出的窗口後，enter  < / > 進入查找窗口，輸入要查找的kernel feature名稱
        查到該feature後，選擇開啟或者關閉該feature， 保存，退出menuconfig
* 完成上述配置後，將.config複製到mediatek/config/$project/autoconfig/kconfig/目錄下並重命名為project      
        然後進行編譯kernel

## Some excellent reference
### GNU makefile
This is a very good article so far I see: 
https://blog.xuite.net/jack_sb/2312/16268132-Makefile 