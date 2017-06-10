# operating system: ubuntu 16.04,64bit

sudo apt-get install libc6:i386

sudo dpkg-reconfigure -plow dash

//select "no"

./xilinx-2011.09-50-arm-xilinx-linux-gnueabi.bin

//select enter or next till finish,then configure the environment as below:

gedit /etc/environment

//modify the environment as 
/*
PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/root/CodeSourcery/Sourcery_CodeBench_Lite_for_Xilinx_GNU_Linux"
*/

