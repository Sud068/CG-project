miniRTRender-v2为miniRTRender-CGFinalProject.exe升级版本，包括：

 1.支持命令行指定场景配置文件
 
 格式为：miniRTRender-v2.exe  SceneConfig-v2.xml (xml文件名可指定，不含中文和空格及特殊字符)
 控制台直接输入上述命令行，或者创建包含命令行的bat文件(实例见miniRTRender-v2-Test.bat)，windows管理器中点击bat文件执行。
 
 2. 提升非递归版本折射光线计算
 
 折射光线计算时github项目采用递归函数，实测处理大型obj文件由于浮点精度有限，递归函数调用存在堆栈溢出现象；
 v2修正finalprojedct第一个版本折射光线计算bug；
 v2和原来版本都可正确计算全反射光线，修正github原始版本指定为缺省向量。
 
 3. 新增配置文件<RayOffsetMethod> 
 
 透明物体反射和折射光线计算由于浮点精度有限，光线起始点位置需要增加偏移量防止出现求交错误。 存在多种光线起始点偏移（offsetting）策略，并无完美解决方案。
 github原项目中采用法向偏移方法，v2新增沿反射和折射反向偏移策略。可根据不同模型选择策略（修改<RayOffsetMethod>）控最终画面效果。
  