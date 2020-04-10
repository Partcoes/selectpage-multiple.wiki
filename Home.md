* step 1 git clone https://github.com/Partcoes/selectpage-multiple.git
* step 2将该js插件放入js相关的存放文件夹
* step 3
`require.config({    
        paths: {    
          'multilevel': './backend/multilevel_linkage',//此处配置该插件的目录为止
}`
* step 4
将js文件重新打包编译（每次更改require.config的核心js文件请重新打包）
step 5
* 使用：
`define(['jquery','multilevel','bootstrap-selectpage'],function($,Mutilevel){
            //参数1：绑定的input元素id 注：此处应从加上后缀 -0 ，因为input节点从这里开始插入            
            //参数2：请求的数据地址 同selectpage的url            
            //参数3和4：同selectpage 的keyField和showField            
            //参数5：最大级别联动，目前没有测试该功能，只用到了4级            
            //参数6 ：不稳定的pid,不推荐使用pid,可能出现插件异常            
          Multilevel.params = {element:"#c-household_registration-0",url:"area/index"};            
          Multilevel.init();
})`