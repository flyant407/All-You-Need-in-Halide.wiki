## 发展
- opencv中国团队负责人于仕琪（全球5名理事之一），2019年成立，深圳市人工智能于机器人研究院支持运营的非盈利的开发、维护和推广工作
- 2000-2008 opencv 1.x在intel内部，用c开发的常用图像处理算法的高性能实现；
- 2008-2016 opencv 2.x-3.x使用c++，使用mat类；支持ios和android；支持gpu&simd,shang github,从intel独立出来chengli itseez
- 2016-2020 4.x被intel收购，支持deep learning 和 graph api
- 2021- 5.x 主要关注ai（注重在推理的部署，以及结合前后处理），3d&robitics；重点支持NPU、RISC-V、ARM，3d vision
![工业界应用](images/opencv-dnn.jpeg)
- 开发团队主要集中在美国和俄罗斯，中国团队刚成立
- 社区认为CI是个很关键的工程功能
- 学习：learnopencv.com
- 4.5 以前使用bsd，解决不了专利的问题，比如用户上传了一个申请了专利的算法，有其他公司使用了，则可能会造成侵权；现在使用Apache2.0，则解决了专利问题；
- model zoo 模型都是经过验证的，模型是真实可以下载的，微信的扫码已经贡献了；
- benchmark：在不同的硬件上都有数据，可以帮助用户决定使用哪个硬件
- 这个思路在halide上也可以做，而且是有机会做的，后端可以对接到npu\gpu\cpu，所以是可在做到按需分配的，可以分步骤来，第一阶段，给出适合哪个硬件来做；第二阶段，预先编译好各个版本的可执行文件，在运行时动态决定在哪个硬件上执行；第三个阶段，采用jit模式动态的决定和编译在哪个硬件上执行；jit的可行性可以参考java的jit，技术上理论是可以满足需求的；
- reference
[全新的OpenCV 5.0](https://www.bilibili.com/video/BV1iL411G7KV)